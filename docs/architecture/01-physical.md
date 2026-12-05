# Physical Architecture

## 1. Overview

Kubernetes 클러스터를 구성하기 위한 물리 장비는 Mac mini M4 (24G)입니다.

UTM과 Ubuntu 가상 머신을 이용하여 Management VM 1대, Control Plane VM 1대, Worker VM 2대를 구성합니다.
Management 노드는 Kubernetes 클러스터에 가입하지 않으며, 인프라 구축 및 클러스터 관리 환경을 실행 환경과 분리합니다.

## 2. Physical Topology

![Physical Architecture](assets/physical-01.png)

## 3. Node Configuration

| 노드 | 역할 | 수량 | 주요 용도 |
| --- | --- | ---: | --- |
| `management` (`mgt`) | Management | 1 | Ansible 실행, 이미지 빌드, kubectl 및 Helm 관리 |
| `controlplane` | Control Plane | 1 | Kubernetes 제어 계층 실행 |
| `worker1` | Worker | 1 | 애플리케이션 및 시스템 Workload 실행 |
| `worker2` | Worker | 1 | 애플리케이션 및 시스템 Workload 실행 |

| 항목 | 구성 |
| --- | --- |
| Physical Host | Mac mini M4 |
| Host OS | macOS |
| Virtualization | UTM on Apple Silicon |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Guest Architecture | ARM64 (aarch64) |
| Network Mode | UTM Shared Network (NAT) |
| SSH Authentication | 공개키 인증 (ED25519) |

## 4. Physical Network

| 항목 | 주소 | 용도 |
| --- | --- | --- |
| Node Network | `192.168.64.0/24` | UTM VM 간 통신 |
| Management | `192.168.64.8` | SSH 및 관리 작업 |
| Control Plane | `192.168.64.6` | SSH 및 Kubernetes API 접근 |
| Worker 1 | `192.168.64.2` | SSH 및 Workload 네트워크 |
| Worker 2 | `192.168.64.7` | SSH 및 Workload 네트워크 |

## Related Documents

- [Logical Architecture](02-logical.md)
- [Environment Setup](../installation/01-environment.md)
- [Ansible Setup](../installation/02-ansible-setup.md)
- [Validation](../validation.md)
