# 03. Cluster Provisioning

[Environment Setup](01-environment.md)과 [Ansible Setup](02-ansible-setup.md)을 완료한 뒤 Management 노드에서 저장소의 플레이북을 실행합니다.

## 1. 플레이북 실행

저장소 루트에서 다음 명령을 실행합니다.

```bash
cd ansible
source .venv/bin/activate
ansible-playbook playbooks/site.yaml --syntax-check
ansible-playbook playbooks/site.yaml -K
```

플레이북은 Kubernetes 노드를 준비하고 Control Plane을 초기화한 뒤 Worker 노드를 연결합니다. 이후 Calico를 설치하고 Management 노드의 kubectl, kubeconfig, Docker, Helm을 구성합니다. 실행 결과의 `PLAY RECAP`에서 모든 호스트의 `failed`와 `unreachable`이 `0`인지 확인합니다.

## 2. 구축 상태 확인

Management 노드에서 플레이북을 실행한 사용자로 확인합니다.

```bash
kubectl get nodes -o wide
kubectl get pods -A
helm version --short
helm list -A
```

- Control Plane과 Worker 노드가 모두 `Ready` 상태여야 합니다.
- CoreDNS와 Calico Pod가 준비될 때까지 기다립니다.
- `helm list -A`가 클러스터에 연결되면 배포를 진행할 수 있습니다. 첫 배포 전에는 릴리스 목록이 비어 있을 수 있습니다.

## 3. 애플리케이션 배포

[Resume Deployment](04-resume-deployment.md)를 먼저 진행합니다. [Reviewer Terminal Deployment](05-reviewer-terminal-deployment.md)는 Resume 배포에서 구성한 Namespace, ServiceAccount, Cloudflare Tunnel을 재사용합니다.

## Ansible Role 개발 문서

- [Node Preparation](../ansible-development/01-node-preparation.md)
- [Container Runtime](../ansible-development/02-container-runtime.md)
- [Kubernetes Cluster](../ansible-development/03-kubernetes-cluster.md)
- [CNI Setup](../ansible-development/04-cni-setup.md)
- [Management Setup](../ansible-development/05-management-setup.md)
