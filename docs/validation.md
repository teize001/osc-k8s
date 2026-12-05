# Validation

## 1. Overview

Kubernetes 클러스터 구축, 인프라 자동화, 애플리케이션 배포 및 접근 제어에 대한 검증 결과를 정리합니다.

각 구성 요소의 정상 동작과 사전 과제의 요구사항 충족 여부를 확인합니다.

## 2. Infrastructure Validation

Ansible Role별 테스트를 통해 인프라 및 Kubernetes 클러스터의 구성 상태를 검증합니다.

| Role | 검증 항목 | 결과 |
| --- | --- | --- |
| common | Swap, Kernel Module, sysctl | PASS |
| containerd | CRI, Systemd Cgroup | PASS |
| kubernetes | Package Version, Version Hold | PASS |
| control_plane | API Server Readiness | PASS |
| worker | Node Registration | PASS |
| cni | Calico, CoreDNS, Node Ready | PASS |
| management | kubectl, Docker, Helm | PASS |

### 2.1. Cluster Status

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get --raw=/readyz
```

Control Plane 1대와 Worker 2대의 등록 상태 및 Kubernetes 구성 요소의 실행 상태를 확인합니다.

## 3. Idempotency

전체 Ansible Playbook을 반복 실행하여 이미 구성된 환경에서 불필요한 변경이 발생하지 않는지 검증합니다.

```bash
ansible-playbook playbooks/site.yaml -K
```

### 3.1. PLAY RECAP

| Node | Changed | Failed | Unreachable |
| --- | --- | --- | --- |
| management | 0 | 0 | 0 |
| controlplane | 0 | 0 | 0 |
| worker1 | 0 | 0 | 0 |
| worker2 | 0 | 0 | 0 |

실행 결과를 기준으로 멱등성을 확인합니다.

## 4. Application Validation

| 검증 항목 | 완료 기준 | 결과 |
| --- | --- | --- |
| Resume Deployment | 2/2 Ready | PASS |
| Reviewer Terminal Deployment | 1/1 Ready | PASS |
| Cloudflared | 2/2 Ready | PASS |
| Resume Helm Test | Succeeded | PASS |
| Resume External Access | HTTPS 및 웹 인증 | PASS |
| Terminal External Access | HTTPS 및 터미널 접속 | PASS |

### 4.1. Deployment Status

```bash
kubectl get deployments -A
kubectl get pods -n resume -o wide
kubectl get svc -n resume
kubectl get pods -n cloudflare
```

### 4.2. Helm Test

```bash
helm test resume -n resume --logs
```

### 4.3. External Access

| Service | URL |
| --- | --- |
| Resume | https://resume.near2.app |
| Reviewer Terminal | https://terminal.near2.app |

미인증 접근이 제한되는지 확인하고, 인증 후 각 서비스가 정상적으로 동작하는지 검증합니다.

## 5. RBAC Validation

Reviewer Terminal에서 `service-resume` ServiceAccount를 사용하여 클러스터 조회 및 접근 제한을 검증합니다.

```bash
kubectl auth whoami
kubectl get nodes
kubectl get all -A

kubectl auth can-i list pods -A
kubectl auth can-i create deployments -n resume
kubectl auth can-i update deployments -n resume
kubectl auth can-i delete deployments -n resume
kubectl auth can-i list secrets -A
```

| 검증 항목 | 기대 결과 | 결과 |
| --- | --- | --- |
| ServiceAccount 인증 | service-resume | PASS |
| Kubernetes 리소스 조회 | 허용 | PASS |
| 리소스 생성 | no | PASS |
| 리소스 수정 | no | PASS |
| 리소스 삭제 | no | PASS |
| Secret 조회 | no | PASS |

## 6. Final Result

| 요구사항 | 결과 |
| --- | --- |
| Kubernetes Control Plane 1대, Worker 2대 구성 | PASS |
| Ansible 기반 클러스터 구축 자동화 | PASS |
| 이력서 애플리케이션 배포 | PASS |
| 외부 서비스 접근 | PASS |
| service-resume 기반 읽기 전용 접근 | PASS |

Kubernetes 클러스터 구축부터 애플리케이션 배포,
외부 접근 및 권한 제어까지 검증을 완료하였습니다.