# 05. Kubernetes Cluster

## 1. 개요

Kubernetes 패키지를 설치하고 `kubeadm`을 이용해 단일 Control Plane과 두 Worker로 구성된 클러스터를 초기화합니다. 이 단계에서는 노드 등록 및 API Server 동작까지 검증하며, Pod 네트워크 구성은 [CNI Setup](06-cni-setup.md)에서 수행합니다.

모든 Ansible 명령은 Management 노드의 프로젝트 `ansible/` 디렉터리에서 실행합니다.

```mermaid
flowchart TD
    A[common] --> B[containerd]
    B --> C[kubernetes: 패키지 설치]
    C --> D[control_plane: kubeadm init]
    D --> E[worker: kubeadm join]
    E --> F[CNI 설치 - 다음 단계]
```

| 구성 요소 | 역할 |
| --- | --- |
| kubeadm | 클러스터 초기화 및 노드 등록 |
| kubelet | 노드의 Pod 실행 상태 관리 |
| kubectl | Kubernetes API Server와 통신 |
| cri-tools | CRI 런타임 진단 도구 제공 (`crictl`) |

## 2. Role 구성 및 공통 변수

```text
roles/
├── kubernetes/
│   ├── defaults/main.yaml
│   ├── tasks/
│   │   ├── main.yaml
│   │   ├── repository.yaml
│   │   └── install.yaml
│   └── tests/test.yaml
├── control_plane/
│   ├── defaults/main.yaml
│   ├── tasks/
│   │   ├── main.yaml
│   │   └── init.yaml
│   ├── templates/kubeadm-config.yaml.j2
│   └── tests/test.yaml
└── worker/
    ├── defaults/main.yaml
    ├── tasks/
    │   ├── main.yaml
    │   └── join.yaml
    └── tests/test.yaml
```

여러 Role에서 참조하는 Kubernetes 버전과 네트워크 설정은 Inventory 그룹 변수에서 관리합니다.

`inventory/lab/group_vars/all.yaml`:

```yaml
---
ansible_user: ubuntu
ansible_become_method: sudo

kubernetes_version: "1.37.3"
kubernetes_minor_version: "1.37"
```

`inventory/lab/group_vars/k8s_cluster.yaml`:

```yaml
---
kubernetes_pod_subnet: "10.244.0.0/16"
kubernetes_service_subnet: "10.96.0.0/12"

kubernetes_cri_socket: "unix:///run/containerd/containerd.sock"
```

| 네트워크 | CIDR | 용도 |
| --- | --- | --- |
| Node Network | `192.168.64.0/24` | UTM 가상 머신 간 통신 |
| Pod Network | `10.244.0.0/16` | Pod IP 할당 |
| Service Network | `10.96.0.0/12` | Service의 가상 IP |

세 네트워크 대역이 겹치지 않도록 구성합니다. Calico의 일반적인 기본 대역인 `192.168.0.0/16`은 UTM 네트워크와 겹치므로 사용하지 않습니다

## 3. Kubernetes 패키지 설치

### 3.1. 기본 변수

`roles/kubernetes/defaults/main.yaml`:

```yaml
---
kubernetes_repository_url: "https://pkgs.k8s.io/core:/stable:/v{{ kubernetes_minor_version }}/deb/"

kubernetes_packages:
  - kubelet
  - kubeadm
  - kubectl
```

Kubernetes 공식 패키지 저장소는 Minor 버전별로 제공됩니다. 공통 버전 변수는 앞서 정의한 `group_vars/all.yaml`에서 참조합니다.


### 3.2. APT 저장소 등록

`roles/kubernetes/tasks/repository.yaml`:

```yaml
---
- name: Install repository prerequisites
  ansible.builtin.apt:
    name:
      - ca-certificates
      - python3-debian
    state: present

- name: Add Kubernetes APT repository
  ansible.builtin.deb822_repository:
    name: kubernetes
    types: deb
    uris: "{{ kubernetes_repository_url }}"
    suites: "/"
    signed_by: "{{ kubernetes_repository_url }}Release.key"
    state: present
    enabled: true
  register: kubernetes_repository

- name: Update APT cache
  ansible.builtin.apt:
    update_cache: true
  when: kubernetes_repository.changed
```

`deb822_repository`는 APT 저장소와 서명 검증에 필요한 공개키를 관리합니다. 저장소 정보는 `/etc/apt/sources.list.d/kubernetes.sources`에 저장됩니다. 모듈 자체는 APT 캐시를 갱신하지 않으므로 저장소가 변경된 경우 별도로 갱신합니다.

### 3.3. 패키지 설치 및 버전 유지

`roles/kubernetes/tasks/install.yaml`:

```yaml
---
- name: Install Kubernetes packages
  ansible.builtin.apt:
    name:
      - "kubelet={{ kubernetes_version }}-*"
      - "kubeadm={{ kubernetes_version }}-*"
      - "kubectl={{ kubernetes_version }}-*"
      - cri-tools
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Hold Kubernetes package versions
  ansible.builtin.dpkg_selections:
    name: "{{ item }}"
    selection: hold
  loop: "{{ kubernetes_packages }}"

- name: Enable kubelet service
  ansible.builtin.systemd_service:
    name: kubelet
    enabled: true
```

Kubernetes 패치 버전을 지정하고 APT의 hold 설정으로 의도하지 않은 업그레이드를 방지합니다. Debian 패키지 리비전 및 `cri-tools` 버전까지 완전히 고정한 것은 아닙니다. 향후 업그레이드는 별도의 절차로 수행합니다.

`roles/kubernetes/tasks/main.yaml`:

```yaml
---
- name: Configure Kubernetes repository
  ansible.builtin.import_tasks: repository.yaml

- name: Install Kubernetes packages
  ansible.builtin.import_tasks: install.yaml
```

## 4. Control Plane 초기화

### 4.1. 기본 변수 및 kubeadm 설정

`roles/control_plane/defaults/main.yaml`:

```yaml
---
kubernetes_api_port: 6443
```

`roles/control_plane/templates/kubeadm-config.yaml.j2`:

```yaml
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration

localAPIEndpoint:
  advertiseAddress: "{{ ansible_host }}"
  bindPort: {{ kubernetes_api_port }}

nodeRegistration:
  name: "{{ inventory_hostname }}"
  criSocket: "{{ kubernetes_cri_socket }}"

---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration

kubernetesVersion: "v{{ kubernetes_version }}"

networking:
  podSubnet: "{{ kubernetes_pod_subnet }}"
  serviceSubnet: "{{ kubernetes_service_subnet }}"

---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

cgroupDriver: systemd
```

| 설정 | 역할 |
| --- | --- |
| InitConfiguration | 초기화 대상 노드, API 주소 및 CRI 소켓 |
| ClusterConfiguration | 클러스터 버전 및 네트워크 대역 |
| KubeletConfiguration | kubelet 동작 설정 |

containerd의 `SystemdCgroup = true`와 동일한 Cgroup Driver를 사용합니다. API Server 주소는 Inventory의 실제 노드 IP인 `ansible_host`를 사용합니다.

### 4.2. 초기화 Task

`roles/control_plane/tasks/init.yaml`:

```yaml
---
- name: Ensure Kubernetes configuration directory exists
  ansible.builtin.file:
    path: /etc/kubernetes
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Generate kubeadm configuration
  ansible.builtin.template:
    src: kubeadm-config.yaml.j2
    dest: /etc/kubernetes/kubeadm-config.yaml
    owner: root
    group: root
    mode: "0600"

- name: Initialize Kubernetes control plane
  ansible.builtin.command:
    cmd: kubeadm init --config /etc/kubernetes/kubeadm-config.yaml --skip-token-print
    creates: /etc/kubernetes/admin.conf
```

`roles/control_plane/tasks/main.yaml`:

```yaml
---
- name: Initialize control plane
  ansible.builtin.import_tasks: init.yaml
```

`kubeadm init`은 인증서와 kubeconfig를 생성하고 API Server, etcd, Scheduler, Controller Manager 등 Control Plane 구성 요소를 준비합니다. `creates`는 `admin.conf`가 존재하는 경우 초기화 명령을 생략하기 위한 보호 조건입니다.

파일 존재만으로 초기화 성공을 보장하지 않으므로 API Server의 `/readyz`를 별도로 검증합니다. 설정 템플릿이 변경되더라도 이미 구축된 클러스터의 설정이 자동으로 갱신되는 것은 아닙니다. 부분 초기화 실패 시 원인을 확인한 뒤 복구 절차를 결정하며 무조건 `kubeadm reset`을 수행하지 않습니다.

## 5. Worker Node 연결

### 5.1. Join Token

`roles/worker/defaults/main.yaml`:

```yaml
---
kubernetes_join_token_ttl: "15m"
```

Worker는 Bootstrap Token과 CA 공개키 Hash를 이용하여 Control Plane을 확인하고 클러스터에 등록합니다. Token의 유효기간을 15분으로 설정합니다.

```mermaid
sequenceDiagram
    participant M as Management / Ansible
    participant C as Control Plane
    participant W as Worker
    M->>W: kubelet.conf 존재 여부 조회
    M->>C: kubeadm token create (delegate_to)
    C-->>M: Join 명령 반환
    M->>W: kubeadm join
    W->>C: 인증 및 노드 등록
```

### 5.2. Join Task

`roles/worker/tasks/join.yaml`:

```yaml
---
- name: Check if worker is already joined
  ansible.builtin.stat:
    path: /etc/kubernetes/kubelet.conf
  register: worker_kubelet_config

- name: Generate worker join command
  ansible.builtin.command:
    cmd: >-
      kubeadm token create
      --ttl {{ kubernetes_join_token_ttl }}
      --print-join-command
  delegate_to: "{{ groups['control_plane'][0] }}"
  register: worker_join_command
  no_log: true
  when: not worker_kubelet_config.stat.exists

- name: Join worker to Kubernetes cluster
  ansible.builtin.command:
    argv: "{{ worker_join_command.stdout.split() +
      ['--cri-socket', kubernetes_cri_socket,
       '--node-name', inventory_hostname] }}"
    creates: /etc/kubernetes/kubelet.conf
  no_log: true
  when: not worker_kubelet_config.stat.exists
```

`roles/worker/tasks/main.yaml`:

```yaml
---
- name: Join Kubernetes worker nodes
  ansible.builtin.import_tasks: join.yaml
```

- `delegate_to`: Worker Play에서 Token 생성 작업만 Control Plane으로 위임합니다. `register`의 결과는 원래 대상 Worker별로 관리합니다.
- `argv`: 명령어와 인자를 배열로 전달합니다.
- `no_log`: Join Token이 Ansible 실행 결과에 노출되지 않도록 합니다. 실제 토큰과 인증정보는 Git에 저장하지 않습니다.
- `stat` 및 `creates`: 이미 연결된 Worker의 중복 등록과 불필요한 Token 생성을 방지합니다.

신규 Worker마다 Join Token을 발급하며, 클러스터 등록 여부와 노드 상태는 kubectl get nodes를 통해 확인합니다.

## 6. Playbook 적용

`playbooks/site.yaml` (CNI 설치 전 구성):

```yaml
---
- name: Prepare Kubernetes nodes
  hosts: k8s_cluster
  become: true
  gather_facts: true

  roles:
    - common
    - containerd
    - kubernetes

- name: Initialize Kubernetes control plane
  hosts: control_plane
  become: true
  gather_facts: false

  roles:
    - control_plane

- name: Join Kubernetes worker nodes
  hosts: workers
  become: true
  gather_facts: false

  roles:
    - worker
```

Play를 분리하여 초기화와 Join의 실행 대상 및 순서를 명확하게 관리합니다. Management 노드는 클러스터 설치 대상에 포함되지 않습니다.

```bash
ansible-playbook playbooks/site.yaml --syntax-check
ansible-playbook playbooks/site.yaml -K
```

## 7. 검증 및 완료 기준

### 7.1. Kubernetes 패키지 검증

`roles/kubernetes/tests/test.yaml`:

```yaml
---
- name: Verify Kubernetes role
  hosts: k8s_cluster
  become: false
  gather_facts: false

  tasks:
    - name: Check Kubernetes component versions
      ansible.builtin.command: "{{ item }}"
      register: kubernetes_versions
      changed_when: false
      loop:
        - kubeadm version -o short
        - kubelet --version
        - kubectl version --client
        - crictl --version

    - name: Display component versions
      ansible.builtin.debug:
        msg: "{{ item.stdout }}"
      loop: "{{ kubernetes_versions.results }}"
      loop_control:
        label: "{{ item.item }}"

    - name: Check held packages
      ansible.builtin.command: apt-mark showhold
      register: held_packages
      changed_when: false

    - name: Verify Kubernetes packages are held
      ansible.builtin.assert:
        that:
          - item in held_packages.stdout_lines
        success_msg: "{{ item }} is held"
      loop:
        - kubelet
        - kubeadm
        - kubectl

    - name: Gather service facts
      ansible.builtin.service_facts:

    - name: Verify kubelet service is enabled
      ansible.builtin.assert:
        that:
          - "'kubelet.service' in ansible_facts.services"
          - ansible_facts.services['kubelet.service'].status == 'enabled'
```

```bash
ansible-playbook roles/kubernetes/tests/test.yaml
```

버전 조회는 설치 여부를 확인하지만 설정값과의 정확한 일치 여부를 assert하는 것은 아닙니다. 출력된 버전을 확인합니다. `kubeadm init/join` 이전의 kubelet은 필요한 설정이 없어 재시작을 반복할 수 있으므로 이 테스트에서는 실행 상태가 아닌 자동 시작 설정을 검증합니다.

### 7.2. Control Plane 검증

`roles/control_plane/tests/test.yaml`:

```yaml
---
- name: Verify Kubernetes control plane
  hosts: control_plane
  become: true
  gather_facts: false

  tasks:
    - name: Check Kubernetes admin configuration
      ansible.builtin.stat:
        path: /etc/kubernetes/admin.conf
      register: admin_config

    - name: Verify admin configuration exists
      ansible.builtin.assert:
        that:
          - admin_config.stat.exists
        success_msg: "Kubernetes admin configuration exists"

    - name: Check API server readiness
      ansible.builtin.command:
        cmd: kubectl --kubeconfig=/etc/kubernetes/admin.conf get --raw=/readyz
      register: api_server_status
      changed_when: false

    - name: Verify API server is ready
      ansible.builtin.assert:
        that:
          - api_server_status.stdout == 'ok'
        success_msg: "Kubernetes API server is ready"

    - name: Check registered nodes
      ansible.builtin.command:
        cmd: kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes
      register: kubernetes_nodes
      changed_when: false

    - name: Display registered nodes
      ansible.builtin.debug:
        var: kubernetes_nodes.stdout_lines
```

```bash
ansible-playbook roles/control_plane/tests/test.yaml -K
```

### 7.3. Worker 검증

`roles/worker/tests/test.yaml`:

```yaml
---
- name: Verify Kubernetes worker nodes
  hosts: workers
  become: true
  gather_facts: false

  tasks:
    - name: Check worker kubelet configuration
      ansible.builtin.stat:
        path: /etc/kubernetes/kubelet.conf
      register: worker_kubelet_config

    - name: Verify worker kubelet configuration exists
      ansible.builtin.assert:
        that:
          - worker_kubelet_config.stat.exists
        success_msg: "Worker kubelet configuration exists"
        fail_msg: "Worker kubelet configuration is missing"

    - name: Check worker registration
      ansible.builtin.command:
        cmd: >-
          kubectl --kubeconfig=/etc/kubernetes/admin.conf
          get node {{ inventory_hostname }} -o name
      delegate_to: "{{ groups['control_plane'][0] }}"
      register: worker_registration
      changed_when: false

    - name: Verify worker is registered
      ansible.builtin.assert:
        that:
          - worker_registration.stdout == 'node/' + inventory_hostname
        success_msg: "{{ inventory_hostname }} is registered"
        fail_msg: "{{ inventory_hostname }} is not registered"
```

```bash
ansible-playbook roles/worker/tests/test.yaml -K
```

### 7.4. 최종 노드 조회

Management에서 다음 명령을 실행합니다.

```bash
ssh -t controlplane 'sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide'
```

CNI 설치 전 기대 상태(예시):

```text
NAME           STATUS     ROLES
controlplane   NotReady   control-plane
worker1        NotReady   <none>
worker2        NotReady   <none>
```

CNI가 없으면 노드가 `NotReady`일 수 있고 CoreDNS가 정상 실행되지 않을 수 있습니다. 이 단계의 완료 기준은 노드 등록 및 API Server 정상 응답이며, `Ready` 여부는 다음 단계에서 확인합니다.

추가 CRI API 진단(아직 실행 결과 미기록):

```bash
ansible k8s_cluster -b -K -m command -a \
  'crictl --runtime-endpoint unix:///run/containerd/containerd.sock info'
```

CNI 설치 전에는 CRI의 NetworkReady가 false일 수 있습니다.

## References

- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [kubeadm Configuration v1beta4](https://kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/)
- [kubeadm join](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/)
- [Ansible deb822_repository](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/deb822_repository_module.html)
