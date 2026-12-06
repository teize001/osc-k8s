# Logical Architecture

## 1. Overview

Kubernetes 클러스터의 논리적 구성과 애플리케이션 배포 구조를 설명합니다.

주요 Kubernetes 컴포넌트 간의 관계, 네트워크 구성,
서비스 통신 흐름, 외부 접근 방식 및 접근 제어 구조를 다룹니다.

## 2. Kubernetes Architecture

![Logical Architecture](assets/logical-01.png)

## 3. Technology Stack

| 구분                         | 기술 및 구성              |
| -------------------------- | -------------------- |
| Infrastructure Automation  | Ansible              |
| Kubernetes          | kubeadm, containerd, Calico |
| Application Deployment     | Helm                 |
| Container Build / Registry | Docker, Docker Hub   |
| Resume                     | MkDocs, Nginx        |
| Reviewer Terminal          | ttyd, kubectl, Nginx |
| External Access            | Cloudflare Tunnel    |

> Calico는 Pod 간 네트워크 연결뿐만 아니라 Kubernetes NetworkPolicy를 통한 접근 제어를 지원하며, 다양한 네트워크 구성과 확장성을 고려하여 CNI로 선정하였습니다.
## 4. Network Architecture

| 네트워크 | CIDR | 용도 |
| --- | --- | --- |
| Node Network | `192.168.122.0/24` | libvirt NAT 기반 VM 간 통신 |
| Pod Network | `10.244.0.0/16` | Pod IP 할당 및 Calico 네트워크 |
| Service Network | `10.96.0.0/12` | Kubernetes Service 가상 IP |

> Node Network, Pod Network 및 Service Network 간의 IP 대역이
> 중복되지 않도록 구성하였습니다.

## 5. Application Architecture

![Application Architecture](assets/logical-02.png)

| 구성 | Resume | Reviewer Terminal |
| --- | --- | --- |
| Namespace | `resume` | `resume` |
| Helm Release | `resume` | `web-terminal` |
| Replica | 2 | 1 |
| Service | NodePort 80:30080 | ClusterIP 7681 → Nginx 8080 |
| ServiceAccount | `service-resume` | `service-resume` |
| 웹 인증 | Nginx Basic Authentication | Nginx Basic Authentication |
| 외부 주소 | `https://resume.near2.app` | `https://terminal.near2.app` |

## 6. External Access and Security

### 6.1. External Access

Kubernetes API Server 자체는 인터넷에 공개하지 않는 것을 원칙으로 합니다.
외부 접근은 `Cloudflare Tunnel`을 통해 제공하며, 내부 Service에 접근하도록 하였습니다.

| Public Hostname | Origin Service URL |
| --- | --- |
| `resume.near2.app` | `http://resume.resume.svc.cluster.local:80` |
| `terminal.near2.app` | `http://web-terminal.resume.svc.cluster.local:7681` |

### 6.2. ServiceAccount and RBAC

![ServiceAccount](assets/logical-03.png)

Kubernetes 클러스터의 구성 및 배포 상태를 확인할 수 있도록 `service-resume` ServiceAccount를 구성합니다.

ClusterRole과 ClusterRoleBinding을 통해 클러스터 전역의 조회 권한을 부여하며, 리소스의 생성, 수정 및 삭제 권한은 부여하지 않습니다.

#### **RBAC Configuration**

| 구분                 | 설정                      |
| ------------------ | ----------------------- |
| Namespace          | `resume`                |
| ServiceAccount     | `service-resume`        |
| ClusterRole        | `service-resume-reader` |
| ClusterRoleBinding | `service-resume-reader` |
| Access Scope       | Cluster-wide            |
| Permission         | Read-only               |

#### **ClusterRole Permissions**

| API Group                 | Resources                                                                                                                                                                         | Verbs            |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| -               | namespaces, nodes, pods, services,<br/>endpoints, configmaps, events,<br/>serviceaccounts, persistentvolumes,<br/>persistentvolumeclaims,replicationcontrollers,<br/>resourcequotas, limitranges | get, list, watch |
| -              | pods/log                                                                                                                                                                          | get              |
| apps                      | deployments, replicasets, daemonsets,<br/>statefulsets, controllerrevisions                                                                                                           | get, list, watch |
| autoscaling               | horizontalpodautoscalers                                                                                                                                                          | get, list, watch |
| batch                     | jobs, cronjobs                                                                                                                                                                    | get, list, watch |
| rbac.authorization.k8s.io | roles, rolebindings, clusterroles, clusterrolebindings                                                                                                                            | get, list, watch |
| networking.k8s.io         | networkpolicies, ingresses, ingressclasses                                                                                                                                        | get, list, watch |
| discovery.k8s.io          | endpointslices                                                                                                                                                                    | get, list, watch |
| events.k8s.io             | events                                                                                                                                                                            | get, list, watch |
| storage.k8s.io            | storageclasses, csinodes, csidrivers, volumeattachments                                                                                                                           | get, list, watch |
| apiextensions.k8s.io      | customresourcedefinitions                                                                                                                                                         | get, list, watch |
| crd.projectcalico.org     | ippools, ipamblocks, blockaffinities,<br/>felixconfigurations, bgpconfigurations, bgppeers,<br/>networkpolicies, globalnetworkpolicies                                                    | get, list, watch |

> Resume과 Reviewer Terminal은 동일한 ServiceAccount를 사용합니다. Resume은 Kubernetes API를 사용하지 않으므로 Token을 마운트하지 않으며, Reviewer Terminal에만 Projected ServiceAccount Token을 마운트하여 Kubernetes API 인증에 사용합니다.


### 6.3. NetworkPolicy and Container Isolation

Reviewer Terminal의 네트워크 접근을 제한하기 위해 Calico의 NetworkPolicy를 적용합니다.

Ingress는 cloudflared Pod에서의 접근만 허용하며, Egress는 Kubernetes API Server와의 통신만 허용하도록 구성합니다.

| 방향 | 허용 대상 | Port |
| --- | --- | ---: |
| Ingress | cloudflared Pod → Nginx | TCP 8080 |
| Egress | Kubernetes API Service (`10.96.0.1/32`) | TCP 443 |
| Egress | Kubernetes API Endpoint (`192.168.122.41/32`) | TCP 6443 |

Reviewer Terminal은 일반 사용자 권한으로 실행하며, Kubernetes SecurityContext를 통해 컨테이너의 실행 권한을 제한합니다.

## 7. Project Structure

```text
osc-k8s/
├── ansible/             # 인프라 및 클러스터 구축 자동화
├── apps/
│   ├── resume/          # Resume 컨테이너 이미지
│   └── web-terminal/    # ttyd 및 kubectl 이미지
├── kubernetes/
│   └── charts/
│       ├── resume/
│       ├── cloudflared/
│       └── web-terminal/
├── tests/               # 검증 및 장애 재현 코드
├── private/             # 이력서 원본 및 htpasswd (Git 제외)
└── docs/                # 개발 문서 (mkdocs용 markdown)
```

## Related Documents

- [Physical Architecture](01-physical.md)
- [Installation](../installation/01-environment.md)
- [Resume Deployment](../installation/04-resume-deployment.md)
- [Reviewer Terminal Deployment](../installation/05-reviewer-terminal-deployment.md)
- [Troubleshooting](../troubleshooting/ansible-sudo-compatibility.md)
- [Validation](../validation.md)
