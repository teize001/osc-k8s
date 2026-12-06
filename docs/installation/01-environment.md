# 01. Environment Setup

## 1. 개요

QEMU/KVM으로 Ubuntu 기반의 Management VM 1대, Control Plane VM 1대, Worker VM 2대를 구성합니다. Management 노드에서 Ansible을 이용해 Kubernetes 노드 3대를 관리합니다.

이 문서는 VM 생성, OS 설치, 네트워크 및 SSH 접속 환경 구성까지 다룹니다. Ansible 설치 및 Kubernetes 노드의 OS 설정은 이후 단계에서 수행합니다.

## 2. 구축 환경

| 항목 | 구성 |
| --- | --- |
| Host | Mac mini M1 |
| Host OS | Fedora Asahi Remix 45 |
| Hypervisor | KVM |
| VMM | QEMU |
| VM Management | libvirt |
| Management UI | Cockpit Machines |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Architecture | ARM64 (aarch64) |
| Network | libvirt NAT |
| SSH User | `ubuntu` |

### 2.1. 노드 구성

| Hostname | 역할 | vCPU | RAM | Disk |
| --- | --- | ---: | ---: | ---: |
| `management` | Ansible 실행 및 클러스터 관리 | 2 | 2 GiB | 40 GiB |
| `controlplane` | Kubernetes Control Plane | 2 | 4 GiB | 40 GiB |
| `worker1` | Kubernetes Worker | 2 | 2 GiB | 40 GiB |
| `worker2` | Kubernetes Worker | 2 | 2 GiB | 40 GiB |

## 3. Ubuntu Server 설치

### 3.1. VM 생성

[Ubuntu Server ARM64 ISO](https://ubuntu.com/download/server/arm)를
다운로드하고 Cockpit의 Virtual Machines(Cockpit Machines)를
이용하여 4개의 Linux 가상 머신을 각각 생성합니다.

- Virtualization: QEMU/KVM
- Architecture: ARM64 (aarch64)
- CPU 및 메모리: 노드 구성에 맞게 할당
- Storage: 노드별 독립 가상 디스크 생성
- Network: libvirt NAT (`default`)
- Boot ISO: Ubuntu Server ARM64 ISO
- OpenSSH Server: 설치

### 3.2. Ubuntu Server 설치

각 VM에 Ubuntu Server를 독립적으로 설치합니다.

- Hostname: 2.1의 노드 구성에 따라 설정
- Username: `ubuntu`
- OpenSSH Server: 설치

설치가 완료되면 설치용 ISO를 제거하고 재부팅합니다.

## 4. 노드 식별 정보 및 네트워크 확인

Kubernetes 구축에 앞서 각 노드의 시스템 식별 정보와 네트워크 구성을 확인합니다.

### 4.1. MAC Address

각 노드의 네트워크 인터페이스 및 MAC 주소를 확인합니다.

```bash
ip -br link
```

각 VM의 MAC 주소가 고유한지 확인합니다.

### 4.2. Hostname

설치 과정에서 설정한 Hostname을 확인합니다.

```bash
hostnamectl --static
```

각 노드의 Hostname이 노드 구성에 정의된 이름과 일치하는지 확인합니다.

### 4.3. Machine ID

각 노드에서 시스템의 고유 식별 정보인 Machine ID를 확인합니다.

```bash
cat /etc/machine-id
```

각 VM의 Machine ID가 서로 중복되지 않는지 확인합니다.

### 4.4. IP Address

각 노드에서 libvirt NAT 네트워크를 통해 할당된 IP 주소를 확인합니다.

```bash
ip -br addr
ip route
```

Node Network는 `192.168.122.0/24` 대역을 사용하며, 노드별 IP 주소는 이후 SSH 접속 및 Ansible Inventory 구성에 사용합니다.

### 4.5. Network Connectivity

Management 노드에서 각 Kubernetes 노드로 네트워크 통신 및 SSH 접속이 가능한지 확인합니다.

```bash
ping -c 3 <NODE_IP>
ssh ubuntu@<NODE_IP>
```

모든 노드의 네트워크 연결 및 SSH 접속을 확인한 후 Ansible 기반 Kubernetes 환경 구성을 진행합니다.

## 5. SSH 접속 환경 구성

SSH를 이용하여 Mac에서 Management 노드로, Management 노드에서 Kubernetes 노드로 접속할 수 있도록 구성합니다.

### 5.1. Mac에서 Management 노드 접속

Mac에 사용할 SSH 키가 없다면 생성합니다.

```bash
ssh-keygen -t ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@<management-ip>
ssh ubuntu@<management-ip>
```

### 5.2. Management에서 Kubernetes 노드 접속

Management 노드에서 전용 SSH 키를 생성하고 각 노드에 공개키를 등록합니다. 이미 생성한 키가 있다면 재사용합니다.

```bash
ssh-keygen -t ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@<controlplane-ip>
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@<worker1-ip>
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@<worker2-ip>
```

### 5.3. SSH Config

Management 노드의 `~/.ssh/config`에 호스트별 접속 정보를 등록하면 이름으로 접속할 수 있습니다. 아래 IP 자리표시자는 실제 주소로 변경합니다.

```txt
Host controlplane
    HostName <controlplane-ip>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host worker1
    HostName <worker1-ip>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519

Host worker2
    HostName <worker2-ip>
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```

```bash
chmod 600 ~/.ssh/config
ssh controlplane
ssh worker1
ssh worker2
```

SSH Config의 별칭은 편의 설정이며, Ansible Inventory는 다음 단계에서 별도로 구성합니다.

### 5.4. sudo 권한 확인

Management 노드에서 각 Kubernetes 노드에 접속하여 `ubuntu` 사용자가 sudo를 사용할 수 있는지 확인합니다.

```bash
ssh -t controlplane 'sudo -k; sudo whoami'
ssh -t worker1 'sudo -k; sudo whoami'
ssh -t worker2 'sudo -k; sudo whoami'
```

각 노드에서 sudo 비밀번호를 입력한 후 `root`가 출력되어야 합니다.

## References

- [Cockpit - Official Documentation](https://cockpit-project.org/)
- [Cockpit Machines - Virtual Machine Management](https://github.com/cockpit-project/cockpit-machines)
- [QEMU - System Emulation](https://www.qemu.org/docs/master/system/)
- [KVM - Kernel-based Virtual Machine](https://www.linux-kvm.org/)
- [libvirt - Virtual Networking](https://wiki.libvirt.org/Networking)
- [libvirt - Network XML Format](https://libvirt.org/formatnetwork.html)
- [Ubuntu Server - ARM64 Download](https://ubuntu.com/download/server/arm)
- [Ubuntu Server - Installation Guide](https://ubuntu.com/server/docs/basic-installation/)
- [systemd - machine-id](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)