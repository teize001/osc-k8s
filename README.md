# OSC Kubernetes Infrastructure

Ansible 기반의 Kubernetes 클러스터 구축 자동화 및 애플리케이션 배포 프로젝트입니다.

자체 보유한 하드웨어와 가상화 환경을 활용하여 Kubernetes 클러스터를 구축하고, Helm 기반의 애플리케이션 배포, 외부 서비스 접근 및 RBAC 기반의 접근 제어를 구성합니다.

## Infrastructure

| 항목 | 구성 |
| --- | --- |
| Host | Mac mini M1 (16 GB) |
| Host OS | Fedora Asahi Remix 45 |
| Virtualization | QEMU/KVM |
| VM Management | libvirt, Cockpit Machines |
| VM Network | libvirt NAT |
| Guest OS | Ubuntu Server 26.04.1 LTS (ARM64) |
| Control Plane | 1 Node |
| Worker | 2 Nodes |
| Management | 1 Node |

## Technology Stack

| 구분 | 기술 |
| --- | --- |
| Infrastructure Automation | Ansible |
| Container Orchestration | Kubernetes, kubeadm |
| Container Runtime | containerd |
| Container Network | Calico |
| Application Deployment | Helm |
| Container Build & Registry | Docker, Docker Hub |
| External Access | Cloudflare Tunnel |
| Authentication & Authorization | Nginx Basic Authentication, Kubernetes RBAC |
| Web Terminal | ttyd |
| Documentation | MkDocs, Mermaid, draw.io |

## Key Features

- Ansible Role 기반의 Kubernetes 클러스터 구축 자동화
- Playbook 반복 실행을 통한 멱등성 검증
- Helm 기반의 애플리케이션 배포 및 상태 검증
- Deployment 및 Topology Spread Constraints를 통한 Pod 관리
- Cloudflare Tunnel 기반의 외부 HTTPS 서비스 제공
- ServiceAccount 및 RBAC 기반의 읽기 전용 Kubernetes 접근
- NetworkPolicy 및 SecurityContext 기반의 접근 제어
- 구축 절차, 검증 결과 및 Troubleshooting 문서화

## Project Structure

```text
osc-k8s/
├── ansible/        # 인프라 및 Kubernetes 구축 자동화
├── apps/           # 애플리케이션 및 Docker 이미지
├── kubernetes/     # Kubernetes Helm Charts
├── docs/           # 아키텍처, 구축, 검증 및 장애 대응 문서
├── private/        # 개인정보 및 인증정보 (Git 제외)
└── mkdocs.yml      # 문서 사이트 설정
```

## Getting Started

Management 노드에서 Python 가상환경을 구성하고 Ansible 의존성을 설치합니다.

```bash
cd ansible

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

Inventory 및 SSH 연결 설정을 완료한 후 Playbook을 실행합니다.

```bash
ansible-playbook playbooks/site.yaml -K
```

Kubernetes 클러스터의 구성 상태를 확인합니다.

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

상세한 환경 구성 및 애플리케이션 배포 절차는 Documentation을 참조합니다.

## Documentation

| 문서 | 내용 |
| --- | --- |
| [Physical Architecture](docs/architecture/01-physical.md) | 물리 인프라 및 네트워크 구성 |
| [Logical Architecture](docs/architecture/02-logical.md) | Kubernetes 및 서비스 아키텍처 |
| [Installation](docs/installation/) | 인프라 구축 및 애플리케이션 배포 절차 |
| [Ansible Development](docs/ansible-development/) | Ansible Role의 설계, 구현 및 검증 |
| [Validation](docs/validation.md) | 구축 환경 및 요구사항 검증 결과 |
| [Troubleshooting](docs/troubleshooting/) | 장애 원인 분석 및 해결 과정 |

## Security

관리자 kubeconfig, ServiceAccount Token, Registry 인증정보 등 민감한 정보는 Git 저장소에 포함하지 않습니다.

Kubernetes API Server는 인터넷에 직접 노출하지 않으며, 외부 서비스 접근은 Cloudflare Tunnel을 통해 제공합니다.