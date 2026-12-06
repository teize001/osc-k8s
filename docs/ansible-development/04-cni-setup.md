# 04. CNI Setup

## 1. 개요

Control Plane과 Worker 노드가 등록된 Kubernetes 클러스터에 Calico를 설치하여 Pod 네트워크를 구성합니다. 이 단계에서는 Calico 컴포넌트의 배포, 노드 Ready 상태, CoreDNS 상태 및 Pod IP Pool을 검증합니다.

Ansible 명령은 Management 노드의 프로젝트 `ansible/` 디렉터리에서 실행합니다.

CNI(Container Network Interface)는 컨테이너 네트워크 설정을 위한 표준 인터페이스입니다. Calico는 Pod IP 할당(IPAM), Pod 간 네트워크 연결 및 NetworkPolicy 구현을 지원합니다.

```mermaid
flowchart TD
    M[Management / Ansible] -->|SSH| C[Control Plane / kubectl]
    C -->|apply| A[Kubernetes API Server]
    A --> D[calico-node DaemonSet]
    A --> K[calico-kube-controllers Deployment]
    D --> N1[controlplane]
    D --> N2[worker1]
    D --> N3[worker2]
```

## 2. 설치 방식 및 네트워크 설정

| 항목 | 설정 |
| --- | --- |
| 설치 방식 | Manifest |
| Calico 설정 버전 | `v3.33.1` |
| Kubernetes 설정 버전 | `v1.37.3` |
| Node Network | `192.168.122.0/24` |
| Pod Network | `10.244.0.0/16` |
| Service Network | `10.96.0.0/12` |

Calico 공식 문서는 Operator 방식의 설치 및 수명주기 관리를 권장합니다. 본 프로젝트는 구성 요소를 직접 확인하고 설치 절차를 단순화하기 위해 Manifest 방식을 선택합니다.

Manifest 방식에서 Calico는 kubeadm의 Pod CIDR을 감지할 수 있으므로 신규 클러스터에서 원본 Manifest를 사용합니다. 실제 IP Pool이 `kubernetes_pod_subnet`과 일치하는지는 설치 후 별도로 확인합니다. 이미 생성된 IP Pool이 있다면 자동 감지에 의존하여 변경하지 않습니다.

## 3. Role 구성

```text
roles/cni/
├── defaults/
│   └── main.yaml
├── tasks/
│   ├── main.yaml
│   └── install.yaml
└── tests/
    └── test.yaml
```

`roles/cni/defaults/main.yaml`:

```yaml
---
calico_version: "v3.33.1"

calico_manifest_url: "https://raw.githubusercontent.com/projectcalico/calico/{{ calico_version }}/manifests/calico.yaml"

calico_manifest_path: "/etc/kubernetes/calico-{{ calico_version }}.yaml"
```

Manifest를 버전별 경로에서 내려받아 사용합니다.

## 4. Calico 설치

`roles/cni/tasks/install.yaml`:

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

- name: Wait for Calico node daemonset
  ansible.builtin.command:
    cmd: >-
      kubectl --kubeconfig=/etc/kubernetes/admin.conf
      rollout status daemonset/calico-node
      -n kube-system --timeout=600s
  changed_when: false

- name: Wait for Kubernetes nodes to be ready
  ansible.builtin.command:
    cmd: >-
      kubectl --kubeconfig=/etc/kubernetes/admin.conf
      wait --for=condition=Ready nodes
      --all --timeout=600s
  changed_when: false
```

| Task | 역할 |
| --- | --- |
| Download Calico manifest | Control Plane에 Manifest 다운로드 |
| Check Calico manifest differences | 현재 Kubernetes 리소스와 Manifest의 차이 확인 |
| Apply Calico manifest | 변경 사항이 있는 경우에만 Kubernetes 리소스 생성 및 갱신 |
| Wait for Calico node daemonset | DaemonSet 배포 완료 대기 |
| Wait for Kubernetes nodes to be ready | 등록된 노드의 Ready 조건 대기 |

kubectl diff를 통해 Manifest 적용 전 변경 사항을 확인합니다. 변경 사항이 있는 경우에만 Manifest를 적용하여 불필요한 API 요청을 방지하고 Playbook의 멱등성을 확보합니다.

`roles/cni/tasks/main.yaml`:

```yaml
---
- name: Install Calico CNI
  ansible.builtin.import_tasks: install.yaml
```

## 5. Playbook 적용

`playbooks/site.yaml` (CNI 설치까지 포함한 전체 구성):

```yaml
---
- name: Prepare Kubernetes nodes
  hosts: k8s_cluster
  become: true
  gather_facts: true

  roles:
    - common
    - containerd
    - kubernetes

- name: Initialize Kubernetes control plane
  hosts: control_plane
  become: true
  gather_facts: false

  roles:
    - control_plane

- name: Join Kubernetes worker nodes
  hosts: workers
  become: true
  gather_facts: false

  roles:
    - worker

- name: Configure Kubernetes network
  hosts: control_plane
  become: true
  gather_facts: false

  roles:
    - cni
```

Manifest 적용은 단일 Control Plane에서 수행하며, `calico-node` DaemonSet이 각 노드에 필요한 Pod를 배포합니다.

```bash
ansible-playbook playbooks/site.yaml --syntax-check
ansible-playbook playbooks/site.yaml -K
```

## 6. 검증 및 완료 기준

### 6.1. Role 검증 Playbook

`roles/cni/tests/test.yaml`:

```yaml
---
- name: Verify Kubernetes network
  hosts: control_plane
  become: true
  gather_facts: false

  environment:
    KUBECONFIG: /etc/kubernetes/admin.conf

  tasks:
    - name: Check Kubernetes nodes
      ansible.builtin.command: kubectl get nodes -o json
      register: kubernetes_nodes
      changed_when: false

    - name: Verify expected nodes are registered
      vars:
        nodes: "{{ (kubernetes_nodes.stdout | from_json)['items'] }}"
        registered_names: "{{ nodes | map(attribute='metadata.name') | list }}"
      ansible.builtin.assert:
        that:
          - (registered_names | sort) == (groups['k8s_cluster'] | sort)
        fail_msg: "Registered nodes do not match the inventory"

    - name: Verify all nodes are ready
      vars:
        nodes: "{{ (kubernetes_nodes.stdout | from_json)['items'] }}"
      ansible.builtin.assert:
        that:
          - >-
            item.status.conditions
            | selectattr('type', 'equalto', 'Ready')
            | selectattr('status', 'equalto', 'True')
            | list | length == 1
        success_msg: "{{ item.metadata.name }} is Ready"
        fail_msg: "{{ item.metadata.name }} is not Ready"
      loop: "{{ nodes }}"
      loop_control:
        label: "{{ item.metadata.name }}"

    - name: Verify Calico daemonset
      ansible.builtin.command: >-
        kubectl rollout status daemonset/calico-node
        -n kube-system --timeout=60s
      changed_when: false

    - name: Verify Calico controllers
      ansible.builtin.command: >-
        kubectl rollout status deployment/calico-kube-controllers
        -n kube-system --timeout=60s
      changed_when: false

    - name: Verify CoreDNS deployment
      ansible.builtin.command: >-
        kubectl rollout status deployment/coredns
        -n kube-system --timeout=60s
      changed_when: false

    - name: Check Calico IP pools
      ansible.builtin.command: >-
        kubectl get ippools.crd.projectcalico.org -o json
      register: calico_ip_pools
      changed_when: false

    - name: Verify Calico Pod CIDR
      ansible.builtin.assert:
        that:
          - >-
            kubernetes_pod_subnet in
            ((calico_ip_pools.stdout | from_json)['items']
            | map(attribute='spec.cidr') | list)
        success_msg: "Calico Pod CIDR is correctly configured"
```

기존에 제시했던 테스트의 노드 개수 검증을 별도 Task로 분리하고 Inventory의 호스트 이름 전체와 비교하도록 보완하였습니다. 노드 목록이 비어 있을 경우 반복문이 생략되어 검증에 성공하는 상황이나, 동일한 개수의 다른 노드가 등록된 상황을 방지합니다. 기존 테스트 파일을 사용 중이라면 해당 부분을 교체합니다.

`environment`는 각 명령에 `KUBECONFIG` 환경변수를 전달합니다. `from_json`, `map`, `selectattr` 필터를 통해 구조화된 Kubernetes 리소스에서 필요한 값을 추출합니다.

```bash
ansible-playbook roles/cni/tests/test.yaml -K
```

이 테스트는 기존 리소스의 상태만 조회합니다.

### 6.2. 상태 확인

Management에서 Control Plane을 통해 조회합니다.

```bash
ssh controlplane
```

이후 Control Plane에서:

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods -n kube-system -o wide
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get ippools.crd.projectcalico.org
```

노드 기대 상태(실제 출력이 아닌 예시):

```text
NAME           STATUS   ROLES
controlplane   Ready    control-plane
worker1        Ready    <none>
worker2        Ready    <none>
```

| 검증 대상 | 완료 기준 |
| --- | --- |
| Kubernetes Node | Inventory의 모든 노드가 등록되고 Ready 상태 |
| calico-node | DaemonSet 배포 완료 및 각 대상 노드에서 정상 동작 |
| calico-kube-controllers | Deployment 배포 완료 |
| CoreDNS | Deployment 배포 완료 |
| Calico IP Pool | `10.244.0.0/16` 포함 |

### 6.3. 멱등성 검증

```bash
ansible-playbook playbooks/site.yaml -K
```

이미 정상적으로 구성된 클러스터에서 불필요한 재초기화, Worker 재등록 또는 containerd 재시작이 발생하지 않아야 합니다. 전체 Playbook의 `changed=0`, `failed=0`, `unreachable=0`을 목표로 실제 결과를 확인합니다.

### 6.4. 장애 발생 시 조회

Calico 배포 또는 노드 Ready 대기가 실패하면 Control Plane에서 다음과 같이 상태 및 이벤트를 확인합니다.

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods -n kube-system -o wide
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf describe daemonset calico-node -n kube-system
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get events -n kube-system --sort-by=.metadata.creationTimestamp
```

각 노드에서는 다음 명령으로 kubelet, containerd 및 CNI 설정을 확인할 수 있습니다.

```bash
sudo journalctl -u kubelet -n 100 --no-pager
sudo journalctl -u containerd -n 100 --no-pager
sudo ls -l /etc/cni/net.d/
```

이는 진단 절차이며 실제 장애 발생 및 복구 결과는 별도 Troubleshooting 문서에 기록합니다.

## References

- [Calico on-premises installation](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises)
- [Customizing your Calico installation](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/config-options)
- [Configuring calico/node](https://docs.tigera.io/calico/latest/reference/configure-calico-node)
- [Kubernetes DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
