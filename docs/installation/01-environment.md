# 01. Environment Setup

## 1. 개요

Kubernetes 클러스터를 구축하기 위한 로컬 가상 머신 환경을 구성합니다.
Mac에서 UTM으로 Ubuntu Server VM 4대를 실행하며, Management 노드에서 Ansible을 이용해 Kubernetes 노드 3대를 관리합니다.

이 문서는 VM 생성, OS 설치, 네트워크 및 SSH 접속 환경 구성까지 다룹니다. Ansible 설치 및 Kubernetes 노드의 OS 설정은 이후 단계에서 수행합니다.

## 2. 구축 환경

| 항목 | 구성 |
| --- | --- |
| Host | Mac mini M4 |
| Hypervisor | UTM |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Architecture | ARM64 (aarch64) |
| Network | UTM Shared Network (DHCP) |
| SSH User | `ubuntu` |

### 2.1. 노드 구성

| Hostname | 역할 | vCPU | RAM | Disk |
| --- | --- | ---: | ---: | ---: |
| `management` | Ansible 실행 및 클러스터 관리 | 2 | 2 GiB | 64 GiB |
| `controlplane` | Kubernetes Control Plane | 2 | 4 GiB | 64 GiB |
| `worker1` | Kubernetes Worker | 2 | 2 GiB | 64 GiB |
| `worker2` | Kubernetes Worker | 2 | 2 GiB | 64 GiB |

## 3. Ubuntu Server 설치

### 3.1. VM 생성

[Ubuntu Server ARM64 ISO](https://ubuntu.com/download/server/arm)를 다운로드하고 UTM에서 Linux 가상 머신을 생성합니다.

- 실행 방식: Virtualize (ARM64)
- CPU 및 메모리: 노드 구성에 맞게 할당
- Storage: 가상 디스크 생성
- Network Mode: Shared Network
- Boot ISO: Ubuntu Server ARM64 ISO
- OpenSSH Server: 설치

설치가 완료되면 설치용 ISO를 제거하고 재부팅합니다.

## 4. VM 복제 및 노드 식별 정보 설정

1개의 Ubuntu를 설치한 후 복제 기능으로 추가 3개의 VM을 생성합니다.
복제된 VM은 원본과 동일한 시스템 식별 정보를 가질 수 있으므로, 노드 간 중복을 방지하기 위해 다음 항목을 확인하고 설정합니다.

### 4.1. MAC 주소

UTM에서 복제한 VM을 종료한 상태로 `Edit > Network`에 진입하여 MAC 주소를 Randomize합니다.

### 4.2. Hostname

각 복제 VM의 콘솔에서 해당 노드 이름으로 변경합니다. 다음은 `worker2`의 예시입니다.

```bash
sudo hostnamectl set-hostname worker2
sudoedit /etc/hosts
```

`/etc/hosts`의 기존 로컬 호스트명 항목을 변경합니다. 다른 기존 항목은 유지합니다.

```text
127.0.0.1 localhost
127.0.1.1 worker2
```

### 4.3. Machine ID

각 노드에서 Machine ID를 확인합니다.

```bash
cat /etc/machine-id
```

복제한 VM의 Machine ID가 원본과 동일한 경우에만 다음 작업을 수행합니다. 기존 시스템의 식별 정보를 변경하는 작업이므로 신규 복제 VM에서 Kubernetes 설치 전에 실행합니다.

```bash
sudo rm -f /var/lib/dbus/machine-id
sudo truncate -s 0 /etc/machine-id
sudo systemd-machine-id-setup
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id
sudo reboot
```

### 4.4. IP Address

각 노드에서 할당된 IP 주소를 확인합니다.

```bash
ip -br addr
```

노드별 IP 주소는 이후 SSH 접속 및 Ansible Inventory 구성에 사용합니다.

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

- [UTM - Ubuntu Installation Guide](https://docs.getutm.app/guides/ubuntu/)
- [UTM - Network Settings](https://docs.getutm.app/settings-qemu/devices/network/network/)
- [UTM - macOS Preferences](https://docs.getutm.app/preferences/macos/)
- [systemd - machine-id](https://www.freedesktop.org/software/systemd/man/latest/machine-id.html)
- [systemd - systemd-machine-id-setup](https://www.freedesktop.org/software/systemd/man/latest/systemd-machine-id-setup.html)
