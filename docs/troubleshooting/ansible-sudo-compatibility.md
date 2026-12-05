# Ansible 권한 상승 타임아웃

## 1. 증상

Management 노드에서 Ansible을 사용하여 Kubernetes 대상 노드의 초기 환경을 구성하는 과정에서 sudo 권한 상승에 실패했습니다.

문제 발생 당시의 환경은 다음과 같습니다.

| 항목 | 구성 |
| --- | --- |
| OS | Ubuntu 26.04.1 LTS |
| Architecture | ARM64 |
| Python | 3.14 |
| Ansible | ansible-core 2.20.1 (APT 패키지) |
| 권한 상승 방식 | sudo |
| 대상 노드 | controlplane, worker1, worker2 |

Ansible 실행 시 다음 오류가 발생했습니다.

```text
Timeout (12s) waiting for privilege escalation prompt
```

SSH 연결은 가능했으나 Ansible에서 sudo 권한 상승을 사용하는 경우 정상적으로 명령을 실행하지 못했습니다.

## 2. 원인 분석

SSH 연결, 원격 Python 실행 및 sudo 권한 상승을 분리하여 문제의 발생 범위를 확인했습니다.

먼저 Management 노드의 `ansible/` 디렉터리에서 권한 상승을 비활성화한 상태로 연결을 테스트했습니다.

```bash
ansible k8s_cluster -m ansible.builtin.ping \
  -e ansible_become=false
```

세 노드 모두 `SUCCESS`와 `pong`을 반환했습니다. 이를 통해 SSH 공개키 인증과 원격 Python 실행이 정상적으로 동작하는 것을 확인했습니다.

이후 대상 노드에 직접 SSH로 접속하여 sudo 명령을 실행하는 방식으로 Ansible을 경유하지 않는 권한 상승을 확인했습니다. 다음은 동일한 확인을 수행하는 명령입니다.

```bash
ssh ubuntu@<controlplane-ip>
sudo whoami
```

Worker 노드에도 동일한 방식으로 접근하여 확인할 수 있습니다.

| 검증 항목 | 결과 |
| --- | --- |
| SSH 공개키 인증 | 정상 |
| Ansible ping (권한 상승 제외) | 정상 |
| 직접 SSH 접속 후 sudo 실행 | 정상 |
| Ansible을 통한 sudo 권한 상승 | Timeout |

직접 실행한 sudo는 정상적으로 동작했으므로 문제의 범위를 Ansible을 통한 권한 상승 처리 과정으로 축소했습니다.

Ansible 공식 [GitHub Issue #85837](https://github.com/ansible/ansible/issues/85837)을 통해 기존 sudo become 플러그인과 sudo-rs 간 비밀번호 프롬프트 처리 호환성 문제가 보고된 것을 확인했습니다.

또한 ansible-core 2.20.11의 Release Notes에서 다음과 같은 수정 사항을 확인했습니다.

> sudo become plugin, sudo-rs compatibility fix for non english locales

ansible-core 버전 변경 후 권한 상승이 정상적으로 동작한 결과와 공식 이슈 및 수정 내역을 근거로, sudo-rs와 기존 ansible-core 간 호환성 문제를 장애의 주요 원인으로 판단했습니다.

**관련 이슈 및 참고 자료**

- [Ansible Issue #85837](https://github.com/ansible/ansible/issues/85837)
- [Ansible PR #86175](https://github.com/ansible/ansible/pull/86175)
- [Ansible Core 2.20.11 Release Notes](https://github.com/ansible/ansible/blob/v2.20.11/changelogs/CHANGELOG-v2.20.rst)


## 3. 해결 방법

Ubuntu의 시스템 패키지로 설치한 Ansible 대신 프로젝트별 Python 가상환경을 구성하여 Ansible 버전과 의존성을 관리하도록 변경했습니다.

Management 노드에서 가상환경을 구성합니다.

```bash
sudo apt install -y python3-venv
cd ~/dev/osc-k8s/ansible
python3 -m venv .venv
source .venv/bin/activate
```

문제 해결 과정에서는 가상환경에 ansible-core 2.20.11을 설치한 후 연결 및 권한 상승 테스트가 성공하는 것을 확인했습니다.

```bash
python -m pip install ansible-core==2.20.11
ansible --version
```

이후 프로젝트의 기준 버전을 2.22.1로 변경하고 `ansible/requirements.txt`에 명시하여 관리합니다.

```text
ansible-core==2.22.1
```

최종 프로젝트 환경은 다음 명령으로 구성합니다.

```bash
python -m pip install -r requirements.txt
ansible --version
command -v ansible
```

Ansible 실행 경로가 프로젝트의 `.venv/bin/ansible`인지 확인합니다. 가상환경을 사용하면 기존 시스템 패키지를 제거하지 않고도 프로젝트에서 사용하는 Ansible 버전을 독립적으로 관리할 수 있습니다.

## 4. 검증

Management 노드에서 가상환경을 활성화한 후 Kubernetes 대상 노드의 연결 및 권한 상승을 검증합니다.

```bash
source .venv/bin/activate
ansible k8s_cluster -m ansible.builtin.ping
ansible k8s_cluster -m ansible.builtin.command -a 'whoami' -b -K
```

`-b`는 권한 상승을 활성화하며, `-K`는 sudo 비밀번호 입력을 요청합니다.

| 대상 노드 | Ansible ping | sudo 권한 상승 |
| --- | --- | --- |
| controlplane | PASS | PASS |
| worker1 | PASS | PASS |
| worker2 | PASS | PASS |

세 노드에서 Ansible 연결 및 권한 상승이 정상적으로 동작하는 것을 확인했습니다. 이후 전체 Playbook을 실행하여 Kubernetes 클러스터 구축을 진행했습니다.

```bash
ansible-playbook playbooks/site.yaml -K
```

최종 버전으로 변경한 이후에도 sudo 비밀번호 입력 시 키보드 입력 언어를 확인하고, 연결 및 권한 상승 테스트를 수행합니다.

## 5. 결과

Python 가상환경에 설치한 Ansible을 사용하여 권한 상승 타임아웃을 해결하고 Kubernetes 클러스터 구축을 진행했습니다.

재발 방지 및 구축 환경의 재현성을 확보하기 위해 `requirements.txt`에 ansible-core 버전을 고정하고, 가상환경 활성화 및 실행 경로 확인 절차를 유지합니다.

Ansible 버전과 설치 환경을 함께 변경한 후 정상 동작을 확인한 사례이며, 특정 버전의 결함이나 sudo-rs와의 호환성 문제가 직접적인 원인이었는지는 확인하지 못했습니다.
