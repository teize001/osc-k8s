# Calico Manifest 적용 시 반복적인 변경 보고

## 1. 증상

Kubernetes 클러스터 구축 완료 후 Ansible Playbook을 반복 실행하는 과정에서 Calico Manifest 적용 Task가 계속 `changed`로 표시되는 현상이 발생했습니다.

```text
TASK [cni : Apply Calico manifest]
changed: [controlplane]
```

상세 실행 결과에서 다음 세 리소스가 `configured`로 표시되는 것을 확인했습니다.

| 리소스 | 종류 | 결과 |
| --- | --- | --- |
| `calico-kube-controllers` | PodDisruptionBudget | configured |
| `clusternetworkpolicies.policy.networking.k8s.io` | CRD | configured |
| `calico-node` | DaemonSet | configured |

나머지 리소스는 모두 `unchanged`로 표시되었습니다.

## 2. 원인 분석

기존 Task는 `kubectl apply`의 출력에 `created` 또는 `configured`가 포함된 경우 Ansible에서 변경이 발생한 것으로 판단하도록 구성되어 있습니다.

```yaml
register: calico_apply
changed_when: >
  ' created' in calico_apply.stdout or
  ' configured' in calico_apply.stdout
```

실제 리소스의 변경 여부를 확인하기 위해 Control Plane에서 `kubectl diff`를 실행했습니다.

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  diff -f /etc/kubernetes/calico-v3.33.1.yaml
```

`kubectl diff`에서는 변경 사항이 출력되지 않았습니다. 이후 실제 리소스를 변경하지 않는 Server Dry Run을 수행했습니다.

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  apply --dry-run=server \
  -f /etc/kubernetes/calico-v3.33.1.yaml
```

```text
poddisruptionbudget.policy/calico-kube-controllers configured (server dry run)
...
customresourcedefinition.apiextensions.k8s.io/clusternetworkpolicies.policy.networking.k8s.io configured (server dry run)
...
daemonset.apps/calico-node configured (server dry run)
```

또한 Management 노드에서 Calico Pod의 실행 상태를 확인했습니다.

```bash
kubectl get pods -n kube-system -l k8s-app=calico-node -o wide
```

| Node | READY | STATUS | AGE |
| --- | --- | --- | --- |
| worker1 | 1/1 | Running | 35h |
| worker2 | 1/1 | Running | 35h |
| controlplane | 1/1 | Running | 35h |

세 Pod 모두 기존 실행 시간을 유지하고 있었으며, 해당 Manifest 재적용으로 Pod가 교체된 정황은 확인되지 않았습니다.

Client-Side Apply에서는 생성된 Patch가 비어 있지 않으면 `configured`로 표시될 수 있습니다. API Server의 기본값 처리 또는 리소스 정규화에 의해 Patch 적용 후의 상태가 기존 상태와 같을 수 있습니다.

이번 사례에서는 `kubectl diff`와 `kubectl apply`의 변경 보고가 일치하지 않는 것을 확인했습니다. 다만 반복적인 Patch 생성을 유발한 정확한 필드는 확인하지 못했습니다.

## 3. 해결 방법

Manifest를 매번 적용하는 대신 `kubectl diff`를 통해 변경 사항을 먼저 확인하고, 차이가 있는 경우에만 `kubectl apply`를 실행하도록 개선합니다.

`roles/cni/tasks/install.yaml`의 다운로드 및 적용 Task를 다음과 같이 구성합니다.

```yaml
---
- name: Download Calico manifest
  ansible.builtin.get_url:
    url: "{{ calico_manifest_url }}"
    dest: "{{ calico_manifest_path }}"
    owner: root
    group: root
    mode: "0644"

- name: Check Calico manifest differences
  ansible.builtin.command:
    cmd: >-
      kubectl --kubeconfig=/etc/kubernetes/admin.conf
      diff -f {{ calico_manifest_path }}
  register: calico_diff
  changed_when: false
  failed_when: calico_diff.rc not in [0, 1]

- name: Apply Calico manifest
  ansible.builtin.command:
    cmd: >-
      kubectl --kubeconfig=/etc/kubernetes/admin.conf
      apply -f {{ calico_manifest_path }}
  register: calico_apply
  changed_when: >
    ' created' in calico_apply.stdout or
    ' configured' in calico_apply.stdout
  when: calico_diff.rc == 1
```

`kubectl diff`의 종료 코드를 기준으로 Task 실행 여부를 결정합니다.

| 종료 코드 | 의미 | 처리 |
| --- | --- | --- |
| 0 | 변경 사항 없음 | Apply 생략 |
| 1 | 변경 사항 있음 | Apply 실행 |
| 그 외 | 오류 발생 | Task 실패 |

기존 DaemonSet 배포 완료 및 Node Ready 대기 Task는 그대로 유지합니다. 실제 변경을 숨기기 위해 Apply Task에 `changed_when: false`를 설정하지 않습니다.

## 4. 검증

Management 노드의 Ansible 프로젝트에서 전체 Playbook을 다시 실행합니다.

```bash
ansible-playbook playbooks/site.yaml -K -v
```

변경 사항이 없는 환경에서 기대하는 결과는 다음과 같습니다.

```text
TASK [cni : Download Calico manifest]
ok: [controlplane]

TASK [cni : Check Calico manifest differences]
ok: [controlplane]

TASK [cni : Apply Calico manifest]
skipping: [controlplane]
```

이후 클러스터 상태를 확인합니다.

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system -l k8s-app=calico-node -o wide
```

| 검증 항목 | 기대 결과 |
| --- | --- |
| Manifest 차이 없음 | Diff 종료 코드 0, Apply 생략 |
| Manifest 차이 있음 | Diff 종료 코드 1, Apply 실행 |
| Calico DaemonSet | 모든 대상 노드에서 정상 실행 |
| Kubernetes Node | 모든 노드 Ready |
| Playbook 반복 실행 | 불필요한 변경 없음 |

## 5. 결과

기존 실행 로그와 Dry Run을 통해 반복적인 변경 보고 현상을 확인했습니다. `kubectl diff` 기반의 조건부 적용 방식으로 불필요한 Manifest 재적용을 방지하도록 개선안을 구성했습니다.

개선 후 전체 Playbook 재실행 및 최초 설치 환경에서의 동작 검증은 추가로 수행해야 합니다. `kubectl diff`에서 변경 사항이 없다는 결과는 비교 대상 필드의 상태가 동일하다는 의미이며, 모든 내부 메타데이터의 동일성까지 보장하지는 않습니다.
