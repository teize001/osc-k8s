# 02. Ansible Setup

## 1. 개요

Management 노드에서 Ansible 실행 환경을 구성하고 Kubernetes 대상 노드에 대한 SSH 연결 및 권한 상승을 검증합니다.

이 문서의 명령은 Management 노드의 `ansible/` 디렉터리에서 실행합니다.

## 2. Ansible 설치

### 2.1. Python 가상환경 구성

Ubuntu의 시스템 패키지와 프로젝트의 Python 의존성을 분리하기 위해 `venv`를 사용합니다.

```bash
sudo apt update
sudo apt install -y python3-venv git
```

저장소 루트의 `ansible/` 디렉터리에서 다음 명령을 실행합니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2.2. Python 패키지 설치

`ansible/requirements.txt`:

```text
ansible-core==2.22.1
```

```bash
python -m pip install -r requirements.txt
ansible --version
command -v ansible
```

Ansible Core 버전이 `2.22.1`이며 실행 경로가 프로젝트의 `.venv/bin/ansible`인지 확인합니다.

> **Ansible 실행 환경 변경**
>
> Ubuntu 기본 패키지로 설치한 ansible-core 2.20.1 환경에서
> sudo 권한 상승 프롬프트 대기 시간 초과가 발생하였습니다.
> Python 가상환경에 설치한 2.20.11에서 연결 및 권한 상승
> 테스트가 정상적으로 수행되었으며, 이후 프로젝트의
> 기준 버전을 2.22.1로 지정하였습니다.
>
> - [Ansible Sudo Compatibility](../troubleshooting/ansible-sudo-compatibility.md)

### 2.3. Ansible Collection 설치

Python 패키지와 Ansible Collection은 별도의 파일로 관리합니다.

`ansible/requirements.yaml`:

```yaml
---
collections:
  - name: community.general
    version: "14.0.1"
  - name: ansible.posix
    version: "2.2.0"
```

```bash
ansible-galaxy collection install -r requirements.yaml
ansible-galaxy collection list
```

| Collection | 사용 목적 |
| --- | --- |
| `community.general` | 커널 모듈 관리 (`modprobe`) |
| `ansible.posix` | 커널 파라미터 관리 (`sysctl`) |

## 3. 프로젝트 구조

```text
ansible/
├── ansible.cfg
├── requirements.txt
├── requirements.yaml
├── inventory/
│   └── lab/
│       ├── hosts.yaml
│       └── group_vars/
│           ├── all.yaml
│           └── k8s_cluster.yaml
├── playbooks/
│   └── site.yaml
└── roles/
    ├── common/
    ├── cni/
    ├── containerd/
    ├── control_plane/
    ├── kubernetes/
    ├── management/
    └── worker/
```

## 4. Ansible 설정

`ansible/ansible.cfg`:

```ini
[defaults]
inventory = inventory/lab/hosts.yaml
roles_path = roles
interpreter_python = /usr/bin/python3
host_key_checking = True
retry_files_enabled = False
forks = 10

[ssh_connection]
pipelining = True
```

| 항목 | 설명 |
| --- | --- |
| `inventory` | 기본 Inventory 경로 |
| `roles_path` | Role 탐색 경로 |
| `interpreter_python` | 대상 노드에서 사용하는 Python 경로 |
| `host_key_checking` | SSH 서버의 Host Key 검증 활성화 |
| `retry_files_enabled` | 재시도 대상 파일 생성 비활성화 |
| `forks` | 병렬 실행 프로세스의 최대 수 |
| `pipelining` | 모듈 실행 시 SSH 작업 효율 개선 |

## 5. Inventory 구성

`ansible/inventory/lab/hosts.yaml`:

```yaml
all:
  children:
    k8s_cluster:
      children:
        control_plane:
          hosts:
            controlplane:
              ansible_host: <controlplane_ip>

        workers:
          hosts:
            worker1:
              ansible_host: <worker1_ip>
            worker2:
              ansible_host: <worker2_ip>

    management:
      hosts:
        mgt:
          ansible_connection: local
```

### 5.1. 그룹 변수

`ansible/inventory/lab/group_vars/all.yaml`:

```yaml
---
ansible_user: ubuntu
ansible_become_method: sudo

kubernetes_version: "1.37.3"
kubernetes_minor_version: "1.37"
```

`ansible/inventory/lab/group_vars/k8s_cluster.yaml`:

```yaml
---
kubernetes_pod_subnet: "10.244.0.0/16"
kubernetes_service_subnet: "10.96.0.0/12"

kubernetes_cri_socket: "unix:///run/containerd/containerd.sock"
```

### 5.2. 연결 및 권한 검증

```bash
ansible-inventory --graph
ansible k8s_cluster -m ansible.builtin.ping
ansible k8s_cluster -m ansible.builtin.command -a 'whoami'
ansible k8s_cluster -m ansible.builtin.command -a 'whoami' -b -K
```

| 검증 | 기대 결과 |
| --- | --- |
| Inventory | controlplane, worker1, worker2가 k8s_cluster에 포함 |
| ping | 모든 노드에서 `SUCCESS`, `pong` |
| 일반 사용자 실행 | `ubuntu` |
| 권한 상승 실행 | `root` |

## References

- [Ansible Inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)
- [Ansible Configuration Settings](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html)
- [Ansible Roles](https://docs.ansible.com/projects/ansible/latest/user_guide/playbooks_reuse_roles.html)
