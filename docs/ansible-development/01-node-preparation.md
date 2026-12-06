# 01. Node Preparation

## 1. 개요

Kubernetes 및 containerd를 설치하기 전에 대상 노드의 OS 공통 설정을 구성합니다. Management 노드는 대상에서 제외하며, `controlplane`, `worker1`, `worker2`에 동일한 `common` Role을 적용합니다.

모든 Ansible 명령은 Management 노드의 `ansible/` 디렉터리에서 실행합니다.

## 2. Role 구성

```text
roles/common/
└── tasks/
    ├── main.yaml
    ├── swap.yaml
    ├── kernel.yaml
    └── sysctl.yaml
```

`roles/common/tasks/main.yaml`:

```yaml
---
- name: Configure swap
  ansible.builtin.import_tasks: swap.yaml

- name: Configure kernel modules
  ansible.builtin.import_tasks: kernel.yaml

- name: Configure kernel parameters
  ansible.builtin.import_tasks: sysctl.yaml
```

`import_tasks`로 기능별 Task 파일을 순서대로 실행합니다. `br_netfilter`를 로딩한 후 관련 sysctl 파라미터를 설정해야 하므로 커널 모듈 설정을 먼저 수행합니다.

## 3. Swap 비활성화

기본 kubelet 설정에서는 Swap이 활성화된 노드에서 kubelet 실행이 제한됩니다. Kubernetes는 별도의 Swap 지원 설정을 제공하지만 본 프로젝트는 일반적인 kubeadm 구축 방식을 적용하여 Swap을 비활성화합니다.

`roles/common/tasks/swap.yaml`:

```yaml
---
- name: Check active swap
  ansible.builtin.command: swapon --show=NAME --noheadings
  register: active_swap
  changed_when: false
  check_mode: false

- name: Disable active swap
  ansible.builtin.command: swapoff -a
  when: active_swap.stdout | length > 0

- name: Disable swap permanently
  ansible.builtin.replace:
    path: /etc/fstab
    regexp: '^([ \t]*[^# \t\n]\S*[ \t]+\S+[ \t]+swap[ \t]+.*)$'
    replace: '# \1'
    backup: true
```

첫 번째 Task는 활성 Swap을 조회하고 두 번째 Task는 활성 Swap이 있을 때만 비활성화합니다. 세 번째 Task는 `/etc/fstab`의 Swap 항목을 주석 처리하여 재부팅 후에도 비활성화 상태를 유지합니다. 이미 주석 처리된 항목은 다시 수정하지 않습니다.

`changed_when: false`는 조회 결과를 변경으로 보고하지 않도록 설정합니다. `check_mode: false`는 `--check` 모드에서도 읽기 전용 조회를 실행하도록 지정합니다. 이 구현은 `/etc/fstab` 기반 Swap을 대상으로 하며 별도의 zram 또는 사용자 정의 swap unit은 범위에 포함하지 않습니다.

## 4. 커널 모듈 설정

| 모듈 | 목적 |
| --- | --- |
| `overlay` | containerd의 OverlayFS 기반 스냅샷 지원 |
| `br_netfilter` | Linux Bridge를 경유하는 패킷에 Netfilter 처리 적용 |

`roles/common/tasks/kernel.yaml`:

```yaml
---
- name: Load required kernel modules
  community.general.modprobe:
    name: "{{ item }}"
    state: present
    persistent: present
  loop:
    - overlay
    - br_netfilter
```

`community.general.modprobe` 모듈로 현재 모듈 로딩 상태와 재부팅 이후의 영구 설정을 관리합니다. `persistent: present`는 부팅 시 모듈을 로딩하도록 `/etc/modules-load.d/` 등에 설정을 유지합니다.

전용 모듈이 현재 상태와 목표 상태의 차이를 처리하므로 별도의 `lsmod` 조회와 `when` 조건을 구현할 필요가 없습니다.

## 5. 커널 네트워크 파라미터 설정

| 파라미터 | 값 | 목적 |
| --- | --- | --- |
| `net.ipv4.ip_forward` | `1` | 인터페이스 간 IPv4 패킷 전달 허용 |
| `net.bridge.bridge-nf-call-iptables` | `1` | Bridge를 통과하는 IPv4 패킷에 iptables 처리 적용 |
| `net.bridge.bridge-nf-call-ip6tables` | `1` | Bridge를 통과하는 IPv6 패킷에 ip6tables 처리 적용 |

이 프로젝트는 일반적인 브리지 기반 네트워크 환경에 대비하여 위 값을 설정합니다. Bridge 관련 두 파라미터의 필요 여부는 실제 CNI 구현에 따라 달라질 수 있습니다.

`roles/common/tasks/sysctl.yaml`:

```yaml
---
- name: Configure Kubernetes network parameters
  ansible.posix.sysctl:
    name: "{{ item }}"
    value: "1"
    state: present
    sysctl_set: true
    sysctl_file: /etc/sysctl.d/99-kubernetes.conf
    reload: true
  loop:
    - net.ipv4.ip_forward
    - net.bridge.bridge-nf-call-iptables
    - net.bridge.bridge-nf-call-ip6tables
```

`sysctl_set: true`로 현재 실행 중인 커널 값도 관리하고, `sysctl_file`로 재부팅 이후의 영구 설정을 관리합니다. 기본 시스템 설정과 분리하기 위해 `/etc/sysctl.d/99-kubernetes.conf`를 사용합니다.

`community.general` 및 `ansible.posix` Collection은 `requirements.yaml`로 관리합니다. 아직 설치하지 않았다면 다음 명령을 실행합니다.

```bash
ansible-galaxy collection install -r requirements.yaml
```

## 6. Playbook 적용

`playbooks/site.yaml`:

```yaml
---
- name: Prepare Kubernetes nodes
  hosts: k8s_cluster
  become: true
  gather_facts: true

  roles:
    - common
```

```bash
ansible-playbook playbooks/site.yaml --syntax-check
ansible-playbook playbooks/site.yaml -K
```

최초 실행 시 현재 상태와 목표 상태의 차이에 따라 `changed`가 발생할 수 있습니다. 모든 노드에서 `failed=0`, `unreachable=0`인지 확인합니다.

## 7. 검증 및 완료 기준

### 7.1. Swap 상태

```bash
ansible k8s_cluster -m ansible.builtin.command \
  -a 'swapon --show=NAME --noheadings'
ansible k8s_cluster -m ansible.builtin.command \
  -a 'cat /etc/fstab'
```

활성 Swap 목록이 비어 있고 `/etc/fstab`의 Swap 항목이 없거나 주석 처리되어 있어야 합니다.

### 7.2. 커널 모듈 상태

```bash
ansible k8s_cluster -m ansible.builtin.command \
  -a 'ls -d /sys/module/overlay /sys/module/br_netfilter'
ansible k8s_cluster -m ansible.builtin.command \
  -a 'grep -R -E "^[[:space:]]*(overlay|br_netfilter)[[:space:]]*$" \
  /etc/modules-load.d/'
```

두 모듈의 경로 및 부팅 시 모듈 로딩 설정을 확인합니다. `lsmod`는 내장 모듈을 표시하지 않을 수 있으므로 `/sys/module`도 활용합니다.

### 7.3. 커널 네트워크 파라미터

```bash
ansible k8s_cluster -m ansible.builtin.command \
  -a 'sysctl \
    net.ipv4.ip_forward \
    net.bridge.bridge-nf-call-iptables \
    net.bridge.bridge-nf-call-ip6tables'
ansible k8s_cluster -m ansible.builtin.command \
  -a 'cat /etc/sysctl.d/99-kubernetes.conf'
```

세 노드의 기대 결과:

```text
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
```

### 7.4. 멱등성 및 영구 설정 검증

```bash
ansible-playbook playbooks/site.yaml -K
```

동일한 환경에서 두 번째 실행 시 모든 노드의 `changed=0`, `failed=0`, `unreachable=0`을 확인합니다. `skipped`는 이미 비활성화된 Swap에 대해 발생할 수 있는 정상 결과입니다.

검증용 ad-hoc `command`는 조회 명령이어도 `CHANGED`로 표시될 수 있으므로 멱등성 판단은 Playbook의 `PLAY RECAP`을 기준으로 합니다.

클러스터 설치 전 필요에 따라 VM을 재부팅한 후 7.1~7.3의 조회 명령을 다시 실행하여 설정이 유지되는지 확인합니다.

## References

- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [community.general.modprobe](https://docs.ansible.com/projects/ansible/latest/collections/community/general/modprobe_module.html)
- [ansible.posix.sysctl](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/sysctl_module.html)
