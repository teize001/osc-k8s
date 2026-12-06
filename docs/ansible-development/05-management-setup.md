# 05. Management Setup

## 1. 개요

Management 노드에서 Ansible을 통한 인프라 자동화, kubectl과 Helm을 이용한 Kubernetes 클러스터 관리 및 Docker를 이용한 애플리케이션 이미지 빌드를 수행할 수 있도록 구성합니다. `management` Role은 kubectl 설치 및 버전 고정, 관리자 kubeconfig 구성, Docker 및 Helm 설치를 담당합니다.

모든 Ansible 명령은 Management 노드의 프로젝트 `ansible/` 디렉터리에서 일반 사용자 `ubuntu`로 실행합니다.

```mermaid
flowchart TD
    MAC[Mac mini M1] -->|SSH| MGT[Management]
    MGT -->|Ansible / SSH| CP[Control Plane]
    MGT -->|Ansible / SSH| W1[Worker1]
    MGT -->|Ansible / SSH| W2[Worker2]
    MGT -->|kubectl / Helm / HTTPS 6443| API[Kubernetes API Server]
    MGT -->|Docker build / push| REG[Docker Hub]
    CP --- API
```

Management는 Kubernetes 클러스터에 참여하지 않으므로 kubeadm과 kubelet을 설치하지 않습니다. Docker Engine의 의존 패키지인 `containerd.io`는 이미지 빌드 및 로컬 컨테이너 실행을 위해 설치하며, Kubernetes 노드의 CRI 구성과는 별도로 관리합니다.

## 2. Role 구성

```text
roles/management/
├── tasks/
│   ├── main.yaml
│   ├── install.yaml
│   ├── helm.yaml
│   ├── docker.yaml
│   └── kubeconfig.yaml
└── tests/
    └── test.yaml
```

`roles/management/tasks/main.yaml`:

```yaml
---
- name: Install management tools
  ansible.builtin.import_tasks: install.yaml

- name: Configure Kubernetes access
  ansible.builtin.import_tasks: kubeconfig.yaml

- name: Install Docker
  ansible.builtin.import_tasks: docker.yaml
  become: true

- name: Install Helm
  ansible.builtin.import_tasks: helm.yaml
  become: true
```

## 3. 공통 변수 및 Inventory

Management에서도 Kubernetes 버전 정보를 사용하므로 기존 `k8s_cluster.yaml`의 버전 변수 두 개를 `all.yaml`로 이동합니다. 다른 기존 변수는 유지합니다.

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

Inventory의 `management` 그룹은 기존 설정을 그대로 사용합니다. 다음은 `hosts.yaml`의 해당 부분입니다.

```yaml
management:
  hosts:
    mgt:
      ansible_connection: local
```

`mgt`는 Inventory 별칭이며 실제 OS Hostname인 `management`와 달라도 됩니다. `ansible_connection: local`을 사용하므로 Ansible 실행 호스트에서 직접 Task를 수행합니다.

## 4. kubectl 설치

기존 `kubernetes` Role에서 정의한 APT Repository 설정을 재사용합니다. Control Plane과 동일한 Kubernetes 패치 버전의 kubectl을 설치합니다.

`roles/management/tasks/install.yaml`:

```yaml
---
- name: Configure Kubernetes repository
  ansible.builtin.import_role:
    name: kubernetes
    tasks_from: repository.yaml
  become: true

- name: Install kubectl
  ansible.builtin.apt:
    name: "kubectl={{ kubernetes_version }}-*"
    state: present
  become: true

- name: Hold kubectl package version
  ansible.builtin.dpkg_selections:
    name: kubectl
    selection: hold
  become: true
```

`import_role`의 `tasks_from`은 해당 Role의 특정 Task 파일을 불러옵니다. 따라서 APT Repository 설정만 실행하고 kubelet, kubeadm 설치 Task는 실행하지 않습니다. 기존 `roles/kubernetes/defaults/main.yaml`의 `kubernetes_repository_url` 정의는 유지합니다.

| 항목 | 목적 |
| --- | --- |
| `import_role` | 기존 Role 재사용 |
| `tasks_from` | 실행할 Task 파일 지정 |
| `state: present` | 필요한 패키지가 설치된 상태 보장 |
| `selection: hold` | 일반 APT 업그레이드 과정에서 의도하지 않은 버전 변경 방지 |
| `become: true` | 시스템 패키지 관리에 필요한 권한 상승 |

## 5. kubeconfig 구성

kubeconfig는 Kubernetes API Server의 주소, CA 인증서, 클라이언트 인증정보 및 Context를 포함합니다. Management 노드에서 Control Plane에 SSH로 접속하지 않고도 Kubernetes API Server에 접근할 수 있도록 `/etc/kubernetes/admin.conf`를 `~/.kube/config`로 복사합니다.

이 구성은 단일 클러스터를 관리하는 전용 실습 VM을 전제로 합니다. 기존 kubeconfig가 존재하는 환경에서는 덮어쓰기 전에 별도로 백업하거나 Context 병합 방식을 검토합니다.

`roles/management/tasks/kubeconfig.yaml`:

```yaml
---
- name: Ensure kubeconfig directory exists
  ansible.builtin.file:
    path: "{{ lookup('env', 'HOME') }}/.kube"
    state: directory
    mode: "0700"

- name: Read Kubernetes admin configuration
  ansible.builtin.slurp:
    src: /etc/kubernetes/admin.conf
  delegate_to: "{{ groups['control_plane'][0] }}"
  become: true
  register: management_admin_config
  no_log: true

- name: Configure management kubeconfig
  ansible.builtin.copy:
    content: "{{ management_admin_config.content | b64decode }}"
    dest: "{{ lookup('env', 'HOME') }}/.kube/config"
    mode: "0600"
  no_log: true
```

```mermaid
flowchart TD
    A["Control Plane: admin.conf"] -->|slurp / SSH| B[Base64 encoded content]
    B --> C[Registered Ansible variable]
    C -->|b64decode / copy| D["Management: ~/.kube/config"]
    D --> E[kubectl]
```

| 항목 | 의미 |
| --- | --- |
| `slurp` | 원격 파일의 내용을 Base64로 인코딩하여 반환 |
| `delegate_to` | 해당 Task만 Control Plane에서 실행 |
| `register` | 반환 결과를 변수에 저장 |
| `b64decode` | Base64 문자열을 원본 내용으로 복원 |
| `lookup('env', 'HOME')` | Ansible 실행 호스트의 HOME 환경변수 조회 |
| `no_log: true` | 민감한 인증정보의 Ansible 출력 억제 |

Base64는 암호화가 아닙니다. 전송은 SSH 연결을 사용하며, 인증정보가 출력되거나 외부로 공유되지 않도록 주의합니다.

### 5.1. 보안 및 권한 관리

- `~/.kube`는 `0700`, `~/.kube/config`는 `0600`으로 설정합니다.
- kubeconfig 생성 및 복사는 일반 사용자 권한으로 수행합니다. `sudo ansible-playbook`으로 실행하지 않습니다.
- `admin.conf`는 클러스터 관리 권한을 포함하므로 GitHub에 커밋하거나 문서에 내용을 출력하지 않습니다.
- 관리자 kubeconfig는 구축 및 운영 관리에만 사용합니다. 사전 과제의 제한된 사용자 권한 검증에는 별도 인증정보 및 RBAC을 사용합니다.
- 인증서 만료 또는 Control Plane의 API 접속 주소가 변경되면 kubeconfig도 점검합니다.

## 6. Docker 설치

Resume 및 Reviewer Terminal의 Docker 이미지를 Management 노드에서 빌드하고 Docker Hub에 업로드할 수 있도록 Docker Engine을 설치합니다.

`roles/management/tasks/docker.yaml`:

```yaml
---
- name: Install Docker repository prerequisites
  ansible.builtin.apt:
    name:
      - ca-certificates
      - python3-debian
    state: present

- name: Add Docker APT repository
  ansible.builtin.deb822_repository:
    name: docker
    types: deb
    uris: https://download.docker.com/linux/ubuntu
    suites: "{{ ansible_facts['distribution_release'] }}"
    components: stable
    signed_by: https://download.docker.com/linux/ubuntu/gpg
    state: present
    enabled: true
  register: docker_repository

- name: Install Docker packages
  ansible.builtin.apt:
    name:
      - docker-ce
      - docker-ce-cli
      - containerd.io
      - docker-buildx-plugin
      - docker-compose-plugin
    state: present
    update_cache: true

- name: Enable and start Docker service
  ansible.builtin.systemd_service:
    name: docker
    state: started
    enabled: true

- name: Add management user to Docker group
  ansible.builtin.user:
    name: "{{ ansible_user }}"
    groups: docker
    append: true
```

| 항목 | 역할 |
| --- | --- |
| `deb822_repository` | Docker 공식 APT Repository 등록 |
| `docker-ce`, `docker-ce-cli` | Docker Engine 및 CLI |
| `containerd.io` | Docker Engine의 컨테이너 런타임 |
| `docker-buildx-plugin` | Buildx 기반 이미지 빌드 |
| `docker-compose-plugin` | Docker Compose 지원 |

`ansible_facts['distribution_release']`를 사용하여 Ubuntu 배포판 코드명에 맞는 Repository를 구성합니다. 이를 위해 Management Play에서 Fact Gathering을 활성화합니다.

Docker 서비스는 부팅 시 자동으로 실행되도록 설정하고, `ubuntu` 사용자를 `docker` 그룹에 추가합니다. Docker 패키지는 현재 Task에서 별도의 버전을 지정하거나 hold하지 않습니다.

### 6.1. Docker 사용자 권한

그룹 변경 사항은 기존 로그인 세션에 즉시 반영되지 않을 수 있으므로 SSH에 다시 로그인하거나 다음 명령으로 새 Shell을 실행합니다.

```bash
newgrp docker
```

```bash
docker version
docker buildx version
docker compose version
```

`docker version`에서 Client와 Server 정보를 모두 확인합니다. Docker 그룹은 호스트의 root 수준 권한을 제공할 수 있으므로 관리 사용자에게만 부여합니다.

## 7. Helm 설치

Kubernetes 애플리케이션의 배포 및 Release 관리를 위해 Helm을 설치합니다. 공식 배포 Archive를 다운로드하고 SHA256 Checksum을 검증한 후 실행 파일을 `/usr/local/bin/helm`에 설치합니다.

### 7.1. Helm 변수

설치 Task는 다음 변수를 사용합니다. 기존 프로젝트에 정의된 값을 유지합니다.

| 변수 | 역할 |
| --- | --- |
| `helm_version` | 설치할 Helm 버전 |
| `helm_arch` | 실행 환경의 아키텍처 (`arm64`) |
| `helm_archive` | 다운로드할 Archive 파일명 |
| `helm_download_url` | 공식 Archive 다운로드 URL |

### 7.2. 설치 Task

`roles/management/tasks/helm.yaml`:

```yaml
---
- name: Create Helm cache directory
  ansible.builtin.file:
    path: "/var/cache/helm/{{ helm_version }}"
    state: directory
    mode: "0755"

- name: Download Helm archive
  ansible.builtin.get_url:
    url: "{{ helm_download_url }}"
    dest: "/var/cache/helm/{{ helm_version }}/{{ helm_archive }}"
    checksum: "sha256:{{ helm_download_url }}.sha256sum"
    mode: "0644"

- name: Extract Helm archive
  ansible.builtin.unarchive:
    src: "/var/cache/helm/{{ helm_version }}/{{ helm_archive }}"
    dest: "/var/cache/helm/{{ helm_version }}"
    remote_src: true
    creates: "/var/cache/helm/{{ helm_version }}/linux-{{ helm_arch }}/helm"

- name: Install Helm binary
  ansible.builtin.copy:
    src: "/var/cache/helm/{{ helm_version }}/linux-{{ helm_arch }}/helm"
    dest: /usr/local/bin/helm
    remote_src: true
    owner: root
    group: root
    mode: "0755"
```

| 항목 | 역할 |
| --- | --- |
| `get_url` | Archive 다운로드 및 SHA256 Checksum 검증 |
| `unarchive` | Archive 압축 해제 |
| `creates` | 이미 압축 해제된 경우 해당 작업 생략 |
| `copy` | Helm 실행 파일 설치 |

버전별 캐시 디렉터리를 사용하고, 동일한 Archive 및 실행 파일에 대한 불필요한 작업을 줄입니다. Helm은 Management의 kubeconfig를 사용하여 Kubernetes API Server에 접근합니다.

```bash
helm version
helm list -A
```

## 8. Playbook 적용

기존 `playbooks/site.yaml` 마지막에 다음 Play를 추가합니다.

```yaml
- name: Configure management node
  hosts: management
  become: false
  gather_facts: true

  roles:
    - management
```

전체 Play의 실행 순서는 다음과 같습니다.

| Play | 대상 | Role |
| --- | --- | --- |
| Prepare Kubernetes nodes | k8s_cluster | common, containerd, kubernetes |
| Initialize Kubernetes control plane | control_plane | control_plane |
| Join Kubernetes worker nodes | workers | worker |
| Configure Kubernetes network | control_plane | cni |
| Configure management node | management | management |

Management Play에서는 기본적으로 `become: false`를 사용하고 패키지 및 시스템 설정 작업, Control Plane의 관리자 설정 조회에만 권한 상승을 적용합니다. Docker 설치 Task에서 Ubuntu 배포판 정보를 참조하므로 `gather_facts: true`로 설정합니다.

### 8.1. 실행

```bash
cd ~/dev/osc-k8s/ansible
source .venv/bin/activate
ansible-playbook playbooks/site.yaml --syntax-check
ansible-playbook playbooks/site.yaml --limit management -K
```

`--limit management`는 Play 실행 대상을 Management 그룹으로 제한합니다. 단, `delegate_to`로 명시된 Task는 Inventory에 있는 Control Plane에서 실행될 수 있습니다. `-K`로 입력한 sudo 비밀번호는 권한 상승이 필요한 로컬 및 위임 Task에 사용됩니다.

## 9. 검증

### 9.1. Role 테스트

`roles/management/tests/test.yaml`:

```yaml
---
- name: Verify management node
  hosts: management
  become: false
  gather_facts: false

  tasks:
    - name: Check kubectl version
      ansible.builtin.command: kubectl version --client
      changed_when: false

    - name: Check kubeconfig file
      ansible.builtin.stat:
        path: "{{ lookup('env', 'HOME') }}/.kube/config"
      register: kubeconfig

    - name: Verify kubeconfig permissions
      ansible.builtin.assert:
        that:
          - kubeconfig.stat.exists
          - kubeconfig.stat.mode == '0600'
        success_msg: "Kubeconfig permissions are correct"

    - name: Check Kubernetes API server
      ansible.builtin.command: kubectl get --raw=/readyz
      register: api_server_status
      changed_when: false

    - name: Verify API server connectivity
      ansible.builtin.assert:
        that:
          - api_server_status.stdout == 'ok'
        success_msg: "Kubernetes API server is accessible"

    - name: Check registered nodes
      ansible.builtin.command: kubectl get nodes
      register: kubernetes_nodes
      changed_when: false

    - name: Display registered nodes
      ansible.builtin.debug:
        var: kubernetes_nodes.stdout_lines

    - name: Verify Docker engine
      ansible.builtin.command: docker info
      changed_when: false

    - name: Verify Docker Buildx
      ansible.builtin.command: docker buildx version
      changed_when: false

    - name: Verify Docker Compose
      ansible.builtin.command: docker compose version
      changed_when: false

    - name: Verify Helm installation
      ansible.builtin.command: helm version --short
      register: helm_version_result
      changed_when: false

    - name: Display Helm version
      ansible.builtin.debug:
        var: helm_version_result.stdout

    - name: Verify Helm cluster connectivity
      ansible.builtin.command: helm list --all-namespaces
      changed_when: false
```

```bash
ansible-playbook roles/management/tests/test.yaml
```

조회 및 검증 작업이므로 sudo 권한이 필요하지 않습니다. 기존 테스트는 kubectl 실행 가능 여부, kubeconfig 파일 권한 및 API 접근, Docker 및 Helm 설치 상태를 확인합니다.

### 9.2. 멱등성 검증

```bash
ansible-playbook playbooks/site.yaml --limit management -K
```

설정 및 인증정보가 동일하다면 패키지의 불필요한 재설치, kubeconfig 변경 및 Helm Archive의 재설치가 발생하지 않아야 합니다. `changed=0`, `failed=0`, `unreachable=0`을 목표로 확인합니다. Docker 설치 Task의 `update_cache: true`로 인한 APT 캐시 갱신은 실제 패키지 변경 없이도 `changed`로 보고될 수 있으므로 변경된 Task를 함께 확인합니다.

## References

- [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Organizing cluster access using kubeconfig files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Ansible import_role](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/import_role_module.html)
- [Ansible slurp](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/slurp_module.html)
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Installing Helm](https://helm.sh/docs/intro/install/)
- [Ansible setup](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/setup_module.html)
