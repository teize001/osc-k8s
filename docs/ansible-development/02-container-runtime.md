# 02. Container Runtime

## 1. 개요

Kubernetes 노드에 컨테이너 런타임인 containerd를 설치하고 kubelet과 연동하기 위한 실행 환경을 구성합니다. `containerd` Role은 패키지 설치, 설정 파일 배포, 서비스 관리 및 변경된 설정 적용을 담당합니다.

Management 노드는 설치 대상에서 제외하며 모든 Ansible 명령은 Management 노드의 프로젝트 `ansible/` 디렉터리에서 실행합니다.

```mermaid
flowchart TD
    K["kubelet"] <-->|CRI / gRPC| C["containerd"]
    C --> S["containerd-shim"]
    S --> R["runc"]
    R --> L["Linux Kernel"]
```

- **containerd**: 컨테이너 이미지, 스냅샷 및 컨테이너 생명주기 관리
- **CRI (Container Runtime Interface)**: kubelet과 컨테이너 런타임 간 표준 인터페이스
- **runc**: OCI 규격에 따라 Linux 컨테이너 생성 및 실행

## 2. Role 구성

```text
roles/containerd/
├── defaults/
│   └── main.yaml
├── tasks/
│   ├── main.yaml
│   ├── install.yaml
│   ├── configure.yaml
│   └── service.yaml
├── templates/
│   └── config.toml.j2
├── handlers/
│   └── main.yaml
└── tests/
    └── test.yaml
```

`roles/containerd/tasks/main.yaml`:

```yaml
---
- name: Install container runtime
  ansible.builtin.import_tasks: install.yaml

- name: Configure container runtime
  ansible.builtin.import_tasks: configure.yaml

- name: Manage container runtime service
  ansible.builtin.import_tasks: service.yaml

- name: Apply pending handlers
  ansible.builtin.meta: flush_handlers
```

설치, 설정, 서비스 관리 순서로 Task를 실행합니다. 마지막 `flush_handlers`는 예약된 Handler를 처리하여 다음 구축 단계로 넘어가기 전에 변경된 설정이 적용되도록 합니다.

## 3. containerd 설치

별도의 Docker APT 저장소를 추가하지 않고 Ubuntu의 기본 APT 저장소에서 `containerd` 패키지를 설치합니다. 본 문서는 containerd 2.x 환경을 기준으로 작성합니다.

`roles/containerd/defaults/main.yaml`:

```yaml
---
containerd_package_name: containerd
```

`roles/containerd/tasks/install.yaml`:

```yaml
---
- name: Install containerd
  ansible.builtin.apt:
    name: "{{ containerd_package_name }}"
    state: present
    update_cache: true
    cache_valid_time: 3600
```

| 옵션 | 목적 |
| --- | --- |
| `state: present` | 패키지가 설치된 상태를 보장 |
| `update_cache: true` | APT 패키지 목록 갱신 |
| `cache_valid_time: 3600` | 최근 1시간 이내에 갱신한 캐시는 재사용 |

`state: latest`를 사용하지 않으므로 반복 실행 시 설치된 패키지를 의도적으로 최신 버전으로 업그레이드하지 않습니다. 단, 정확한 패키지 버전은 고정하지 않았으므로 신규 설치 시점에 따라 버전이 달라질 수 있습니다.

패키지 설치 후 다음 명령으로 세 노드의 버전을 확인합니다.

```bash
ansible k8s_cluster -m ansible.builtin.command -a 'containerd --version'
```

containerd 2.x인지 확인합니다. 1.x가 설치된 환경에서는 아래 설정 파일을 그대로 적용하지 않고 해당 버전에 맞게 수정해야 합니다.

## 4. containerd 설정

### 4.1. Cgroup Driver

Cgroup은 Linux 커널에서 프로세스 그룹의 CPU, 메모리 등의 자원을 제한하고 관리하는 기능이다. Cgroup Driver는 kubelet과 런타임이 이러한 자원을 관리하는 방식에 해당합니다.

Ubuntu는 systemd를 사용하므로 kubelet과 containerd의 Cgroup Driver를 `systemd` 방식으로 통일합니다. kubeadm으로 Kubernetes를 구성할 때 kubelet의 설정도 동일한지 확인합니다.

| 구분 | containerd 1.x | containerd 2.x (본 프로젝트) |
| --- | --- | --- |
| 설정 형식 | `version = 2` | `version = 3` |
| CRI Runtime 설정 경로 | `io.containerd.grpc.v1.cri` | `io.containerd.cri.v1.runtime` |
| 설정 파일 | `/etc/containerd/config.toml` | `/etc/containerd/config.toml` |

### 4.2. 설정 템플릿

`roles/containerd/templates/config.toml.j2`:

```toml
version = 3

[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc]
  runtime_type = "io.containerd.runc.v2"

  [plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
    SystemdCgroup = true
```

신규 구축 환경을 대상으로 필요한 설정만 명시하며 나머지는 containerd의 기본값을 사용합니다. CRI 플러그인을 비활성화하는 `disabled_plugins` 설정은 포함하지 않습니다.

현재 템플릿에 변수 치환은 없지만 이후 레지스트리 또는 런타임 설정을 확장할 수 있도록 Jinja2 템플릿으로 관리합니다. 기존 운영 서버에 적용하는 경우에는 기존 레지스트리 및 런타임 설정이 대체될 수 있으므로 별도 검토가 필요합니다.

### 4.3. 설정 파일 배포

`roles/containerd/tasks/configure.yaml`:

```yaml
---
- name: Ensure containerd configuration directory exists
  ansible.builtin.file:
    path: /etc/containerd
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Configure containerd
  ansible.builtin.template:
    src: config.toml.j2
    dest: /etc/containerd/config.toml
    owner: root
    group: root
    mode: "0644"
    backup: true
  notify: Restart containerd
```

`template` 모듈은 대상 파일의 상위 디렉터리를 자동으로 생성하지 않습니다. 패키지 설치 시 `/etc/containerd`가 생성되지 않을 수 있으므로 `file` 모듈로 디렉터리를 먼저 관리합니다.

템플릿 배포 결과가 `changed`일 경우에만 `notify`를 통해 Handler를 예약합니다. 기존 파일을 변경하는 경우에는 `backup: true`로 원본을 백업합니다.

## 5. 서비스 관리 및 Handler

### 5.1. 서비스 실행 및 자동 시작

`roles/containerd/tasks/service.yaml`:

```yaml
---
- name: Ensure containerd service is enabled and running
  ansible.builtin.systemd_service:
    name: containerd
    state: started
    enabled: true
```

`state: started`는 서비스가 실행 중인 상태를 보장하며 이미 실행 중인 서비스는 재시작하지 않습니다. `enabled: true`는 시스템 부팅 시 서비스가 자동 실행되도록 설정합니다.

### 5.2. 설정 변경 시 재시작

`roles/containerd/handlers/main.yaml`:

```yaml
---
- name: Restart containerd
  ansible.builtin.systemd_service:
    name: containerd
    state: restarted
```

Handler는 일반 Task와 달리 변경 이벤트가 발생했을 때 실행됩니다. 동일한 실행 구간에서 여러 Task가 같은 Handler를 예약해도 호스트별로 한 번만 처리합니다.

기본 Handler 실행 시점은 Role별이 아닌 Play 단위로 정해져 있습니다.

```text
Play
├── pre_tasks
├── Flush Handlers
├── roles
├── tasks
├── Flush Handlers
├── post_tasks
└── Flush Handlers
```

같은 Play에 `containerd`와 `kubernetes` Role이 함께 있으면 기본 동작만으로는 두 Role 사이의 Handler 실행이 보장되지 않습니다. 이를 방지하기 위해 `containerd/tasks/main.yaml` 마지막에 `ansible.builtin.meta: flush_handlers`를 배치합니다.

```mermaid
flowchart TD
    A["Install containerd"] --> B["Deploy config.toml"]
    B -->|changed| C["Notify Restart containerd"]
    B -->|ok| D["Ensure service is running"]
    C --> D
    D --> E["flush_handlers"]
    E -->|Handler 예약 있음| F["Restart containerd"]
    E -->|Handler 예약 없음| G["Next role"]
    F --> G
```

`flush_handlers`는 containerd를 무조건 재시작하는 명령이 아니라 현재 Play에서 예약된 모든 Handler를 즉시 처리하는 명령이다. 다른 Role에서 예약된 Handler도 처리 대상에 포함됩니다. 정상적으로 실행이 완료된 경우 다음 Task로 진행합니다.

Play를 별도로 분리하여 첫 번째 Play에서 containerd 설정을 완료한 후 다음 Play에서 Kubernetes를 설치하는 방식도 가능합니다. 본 프로젝트에서는 Role 내부에서 설정 적용을 완료하기 위해 `flush_handlers` 방식을 사용합니다.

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
    - containerd
```

```bash
ansible-playbook playbooks/site.yaml --syntax-check
ansible-playbook playbooks/site.yaml -K
```

최초 실행 시 패키지 설치, 디렉터리 생성, 설정 파일 변경 및 서비스 시작 여부에 따라 `changed`가 발생할 수 있습니다. 세 노드 모두 `failed=0`, `unreachable=0`인지 확인합니다.

## 7. 검증 및 완료 기준

### 7.1. Role 검증 Playbook

기존 Inventory의 실제 Kubernetes 노드에서 설정 상태를 확인합니다. 설치 Role을 다시 호출하지 않으며 조회 및 `assert`만 수행합니다. containerd 소켓에 접근하는 Task에만 root 권한을 사용합니다.

`roles/containerd/tests/test.yaml`:

```yaml
---
- name: Verify containerd role
  hosts: k8s_cluster
  become: false
  gather_facts: false

  tasks:
    - name: Check containerd version
      ansible.builtin.command: containerd --version
      register: containerd_version
      changed_when: false

    - name: Display containerd version
      ansible.builtin.debug:
        msg: "{{ containerd_version.stdout }}"

    - name: Check containerd configuration file
      ansible.builtin.stat:
        path: /etc/containerd/config.toml
      register: containerd_config

    - name: Verify configuration file exists
      ansible.builtin.assert:
        that:
          - containerd_config.stat.exists
          - containerd_config.stat.isreg | default(false)
        success_msg: "Containerd configuration file exists"
        fail_msg: "Containerd configuration file is missing or invalid"

    - name: Read containerd configuration
      ansible.builtin.command: containerd config dump
      register: containerd_config_dump
      changed_when: false

    - name: Verify systemd cgroup configuration
      ansible.builtin.assert:
        that:
          - "'SystemdCgroup = true' in (containerd_config_dump.stdout_lines | map('trim') | list)"
        success_msg: "SystemdCgroup is enabled"
        fail_msg: "SystemdCgroup is not enabled"

    - name: Gather service facts
      ansible.builtin.service_facts:

    - name: Verify containerd service
      ansible.builtin.assert:
        that:
          - "'containerd.service' in ansible_facts.services"
          - ansible_facts.services['containerd.service'].state == 'running'
          - ansible_facts.services['containerd.service'].status == 'enabled'
        success_msg: "Containerd service is running and enabled"
        fail_msg: "Containerd service is missing, not running or not enabled"

    - name: Check containerd plugins
      ansible.builtin.command: ctr plugins ls
      become: true
      register: containerd_plugins
      changed_when: false

    - name: Verify CRI plugin
      vars:
        loaded_plugins: "{{ containerd_plugins.stdout_lines | map('split') | map('join', ' ') | list }}"
      ansible.builtin.assert:
        that:
          - loaded_plugins | select('match', '^io[.]containerd[.]grpc[.]v1 cri .* ok$') | list | length > 0
        success_msg: "CRI plugin is initialized"
        fail_msg: "CRI plugin is missing or unhealthy"
```

```bash
ansible-playbook roles/containerd/tests/test.yaml --syntax-check
ansible-playbook roles/containerd/tests/test.yaml -K
```

### 7.2. 검증 항목

| 항목 | 검증 방법 | 기대 결과 |
| --- | --- | --- |
| 패키지 설치 및 버전 | `containerd --version` | 정상 출력 및 2.x 확인 |
| 설정 파일 | `stat` | 일반 파일로 존재 |
| 설정 파싱 | `containerd config dump` | 정상 실행 |
| Cgroup Driver | 설정 출력 검사 | `SystemdCgroup = true` |
| 서비스 상태 | `service_facts` | `running` |
| 자동 시작 | `service_facts` | `enabled` |
| CRI 플러그인 | `ctr plugins ls` | `io.containerd.grpc.v1 cri` 상태 `ok` |

`stat`은 파일 정보를, `service_facts`는 서비스 정보를 구조화된 데이터로 반환합니다. `assert`는 기대 조건을 만족하지 않으면 실패를 반환하며 시스템 설정을 수정하지 않습니다.

`containerd config dump`는 설정 파일의 내용을 확인하는 명령으로, 실행 중인 데몬에 해당 설정이 적용됐다는 사실을 독립적으로 증명하지는 않습니다. 위 Cgroup 검증은 runc만 사용하는 현재 구성에 대한 검사이다. `ctr plugins ls` 역시 플러그인 초기화 상태를 확인하는 것이므로 실제 CRI API 응답은 Kubernetes 패키지 설치 후 `crictl info`로 별도 검증합니다. CNI 설치 전에는 Pod 네트워크 준비 상태까지 요구하지 않습니다.

### 7.3. 멱등성 검증

```bash
ansible-playbook playbooks/site.yaml -K
```

설정에 변경이 없다면 `Restart containerd` Handler가 실행되지 않아야 합니다. 모든 노드에서 `failed=0`, `unreachable=0`을 확인합니다. 즉시 재실행하고 APT 캐시 갱신 등 별도 변경 사항이 없다면 `changed=0`을 기대합니다.

필요한 경우 다음 명령으로 직접 상태와 로그를 조회합니다.

```bash
ansible k8s_cluster -m ansible.builtin.command -a 'systemctl is-active containerd'
ansible k8s_cluster -m ansible.builtin.command -a 'systemctl is-enabled containerd'
ansible k8s_cluster -m ansible.builtin.command -a 'ctr plugins ls' -b -K
ansible k8s_cluster -m ansible.builtin.command -a 'journalctl -u containerd -n 50 --no-pager' -b -K
```

### 7.4. 적용 기록

설정 파일 배포 과정에서 세 노드 모두 다음 오류가 발생한 이력이 있습니다.

```text
Destination directory /etc/containerd does not exist
```

이를 해결하기 위해 설정 파일 배포 전에 `ansible.builtin.file`로 `/etc/containerd`를 생성하는 Task를 추가하도록 구성하였습니다.

## References

- [Kubernetes Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Container Runtime Interface (CRI)](https://kubernetes.io/docs/concepts/containers/cri/)
- [containerd Plugins](https://github.com/containerd/containerd/blob/main/docs/PLUGINS.md)
- [Ansible Handlers](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html)
