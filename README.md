# Kubernetes on Resume

## Ansible

Ansible

### Issue 1
Ansible으ㄴ 기본적으로 SSH로 원격 접속한 뒤 Python을 통해 모듈 실행
become:false는 sudo를 사용하지 않음
become:true는 sudo로 root 권한을 획득하여 실행

group_vars/all.yaml에 설정한 내용
```yaml
ansible_user: ubuntu
ansible_become: true
ansible_become_method: sudo
```

Ubuntu 26.04에서는 sudo-rs를 기본으로 사용
기존 Ansible 버전이 sudo-rs의 비밀번호 프롬프트를 제대로 인식하지 못하는 호환성 문제가 보고 됨
https://github.com/ansible/ansible/issues/86849

```text
Timeout (12s) waiting for privilege escalation prompt
```

```bash
$ cd ansible

# 가상환경 생성
$ python3 -m venv .venv

# 가상환경 활성화
$ source .venv/bin/activate

# 의존성 설치
$ pip install -r requirements.txt

# 설치 확인
$ ansible --version

# Ping
$ ansible k8s_cluster -m ping -K
worker1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
worker2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
controlplane | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### swapoff
kubelet은 기본 설정에서 Swap이 활성화된 노드에서 시작되지 않음(최신버전은 지원)

```bash
ansible-playbook playbooks/site.yaml -K

ansible k8s_cluster -m command -a "swapon --show"
```

### kernel module
* overlay:	컨테이너 이미지의 계층형 파일시스템(OverlayFS) 지원
* br_netfilter:	Linux Bridge를 통과하는 패킷에 Netfilter 규칙을 적용할 수 있도록 지원

ansible.buildin.command 대신 커널 모듈 관리 전용 모듈 community.general.modprobe 사용
(전용 Ansible 모듈을 사용하면 직접 현재 상태를 조회하고 when 조건을 작성하지 않아도 멱등성을 관리할 수 있다는 장점이 있어.)

```bash
ansible-galaxy collection install -r requirements.yaml
```

```bash
ansible-playbook playbooks/site.yaml -K

# 커널 모듈 확인
ansible k8s_cluster -m shell \
  -a "lsmod | grep -E '^(overlay|br_netfilter)'"

# 영구 설정 확인:
ansible k8s_cluster -m command \
  -a "ls /etc/modules-load.d/"
```