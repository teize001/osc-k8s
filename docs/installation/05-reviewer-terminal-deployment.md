# Reviewer Terminal Deployment

## 1. 개요

> - 웹 브라우저에서 ttyd가 제공하는 터미널을 사용합니다.
>
> - Kubernetes API Server를 인터넷에 직접 노출하지 않으며, kubeconfig 또는 수동 발급한 장기 ServiceAccount Token을 전달하지 않습니다.

Web Terminal은 기존 `resume` Namespace의 `service-resume` ServiceAccount 및 ClusterRoleBinding을 재사용합니다. 일반 Bash를 제공하므로 Kubernetes 읽기 전용 권한이 Linux Shell 자체의 읽기 전용을 의미하지는 않습니다.

| 항목 | 설정 |
| --- | --- |
| 이미지 | `teize001/osc-web-terminal` |
| 이미지 저장소 | Docker Hub Public Repository |
| 빌드 플랫폼 | `linux/arm64` |
| Helm Chart / Release | `web-terminal` |
| Namespace | `resume` |
| ServiceAccount | `service-resume` |
| Replica | 1 |
| 웹 인증	| Nginx Basic Authentication |
| 외부 HTTPS | `https://terminal.near2.app` |
| Tunnel / Connector Release | `osc-k8s` / `cloudflared` |
| Connector Namespace | `cloudflare` |

![Application Architecture](../architecture/assets/logical-02.png)

## 2. 프로젝트 구성

```text
osc-k8s/
├── apps/
│   └── web-terminal/
│       └── Dockerfile
└── kubernetes/
    └── charts/
        ├── resume/
        ├── cloudflared/
        └── web-terminal/
            ├── Chart.yaml
            ├── values.yaml
            └── templates/
                ├── configmap.yaml
                ├── deployment.yaml
                ├── service.yaml
                └── networkpolicy.yaml
```

## 3. Docker 이미지 빌드

`apps/web-terminal/Dockerfile`은 Alpine ARM64 환경에 ttyd, Bash, curl, CA 인증서, kubectl을 설치합니다. kubectl 버전은 클러스터 구축 시 사용한 `v1.37.3`을 기준으로 하며 바이너리의 SHA256을 검증합니다.

```dockerfile
FROM alpine:3.23

ARG TARGETARCH
ARG KUBECTL_VERSION=v1.37.3

RUN apk add --no-cache bash curl ca-certificates ttyd

RUN curl -fsSL \
      "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl" \
      -o /tmp/kubectl \
    && curl -fsSL \
      "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256" \
      -o /tmp/kubectl.sha256 \
    && echo "$(cat /tmp/kubectl.sha256)  /tmp/kubectl" | sha256sum -c - \
    && install -m 0755 /tmp/kubectl /usr/local/bin/kubectl \
    && rm -f /tmp/kubectl /tmp/kubectl.sha256

RUN addgroup -g 10001 reviewer \
    && adduser -D -u 10001 -G reviewer -s /bin/bash reviewer

ENV HOME=/home/reviewer
ENV TERM=xterm-256color
ENV PS1="reviewer@osc-k8s:\w\$ "

USER 10001:10001
WORKDIR /home/reviewer
EXPOSE 7681

CMD ["ttyd", "-W", "-O", "-p", "7681", "-m", "2", "bash", "--noprofile", "--norc"]
```

```bash
docker build \
  --platform linux/arm64 \
  -t teize001/osc-web-terminal:0.1.0 \
  apps/web-terminal
```

로컬 테스트 단계에서는 인증이 적용되지 않은 ttyd를 실행하므로, Management 노드 내부에서만 접근할 수 있도록 `127.0.0.1`에 포트를 바인딩합니다.

```bash
docker run --rm -d \
  --name web-terminal \
  -p 127.0.0.1:7681:7681 \
  teize001/osc-web-terminal:0.1.0
```

Mac에서 SSH Port Forwarding을 실행합니다.

```bash
ssh -N -L 17681:127.0.0.1:7681 ubuntu@192.168.122.8
```

Mac 브라우저에서 `http://localhost:17681`에 접속합니다. `whoami`, `kubectl version --client`를 실행합니다. 로컬 Docker 컨테이너에는 Kubernetes ServiceAccount Token이 없으므로 클러스터 조회는 이 단계의 검증 대상이 아닙니다.

Mac에서 로컬 포트 충돌(`Address already in use`)이 발생하면 `lsof -nP -iTCP:17681 -sTCP:LISTEN`으로 확인하고 기존 포워딩을 종료하거나 사용하지 않는 로컬 포트로 변경합니다.

```bash
docker stop web-terminal
docker push teize001/osc-web-terminal:0.1.0
```

Docker Hub Repository는 Public으로 구성할 수 있습니다. 이미지에 이력서, `.htpasswd`, kubeconfig, ServiceAccount Token을 포함하지 않습니다. 별도의 `imagePullSecrets`는 필요하지 않습니다.

## 4. Helm Chart 및 Nginx 인증 구성

`kubernetes/charts/web-terminal` Chart는 기존 ttyd 이미지와 Nginx Sidecar를 하나의 Pod에 배포합니다. 기존 Resume과 동일한 Basic Authentication을 사용합니다.

`values.yaml`의 주요 설정은 다음과 같습니다.

```yaml
replicaCount: 1

image:
  repository: teize001/osc-web-terminal
  tag: ""
  pullPolicy: IfNotPresent

nginx:
  image:
    repository: nginx/nginx-unprivileged
    tag: stable-alpine
    pullPolicy: IfNotPresent
  auth:
    secretName: resume-auth
  resources:
    requests:
      cpu: 20m
      memory: 16Mi
    limits:
      cpu: 200m
      memory: 64Mi

serviceAccount:
  name: service-resume

service:
  type: ClusterIP
  port: 7681

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 500m
    memory: 256Mi

networkPolicy:
  apiServiceCIDR: "10.96.0.1/32"
  apiEndpointCIDR: "192.168.122.41/32"
  cloudflared:
    namespace: cloudflare
    podLabels:
      app: cloudflared
```

`templates/configmap.yaml`의 `data.default.conf`에 다음 Nginx 설정을 적용합니다.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 8080;
    server_name _;
    server_tokens off;

    auth_basic "OSC Kubernetes Terminal";
    auth_basic_user_file /etc/nginx/auth/.htpasswd;

    location = /healthz {
        auth_basic off;
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }

    location / {
        proxy_pass http://127.0.0.1:7681;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Authorization "";
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_buffering off;
        add_header Cache-Control "no-store" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "DENY" always;
    }
}
```

인증이 성공한 HTTP 요청과 WebSocket Upgrade 요청만 ttyd로 전달합니다. Nginx는 Basic Auth의 Authorization 헤더를 ttyd에 전달하지 않습니다. `/healthz`는 인증을 제외한 Nginx 자체 상태 확인용 경로입니다.

ServiceAccount Token은 Pod 전체에 자동 마운트하지 않고 다음 Projected Volume을 사용합니다.

```yaml
        - name: kube-api-access
          projected:
            sources:
              - serviceAccountToken:
                  path: token
                  expirationSeconds: 3600
              - configMap:
                  name: kube-root-ca.crt
                  items:
                    - key: ca.crt
                      path: ca.crt
              - downwardAPI:
                  items:
                    - path: namespace
                      fieldRef:
                        fieldPath: metadata.namespace
```

이 Volume을 ttyd 컨테이너의 `/var/run/secrets/kubernetes.io/serviceaccount`에 읽기 전용으로 마운트합니다. Nginx에는 해당 Volume을 마운트하지 않습니다.

## 5. Service 및 NetworkPolicy 구성

`templates/service.yaml`에서 Service의 `port: 7681`을 Nginx named port `proxy`로 전달합니다. Nginx 컨테이너는 `containerPort: 8080`, `name: proxy`로 정의합니다.

```mermaid
flowchart LR
    C[cloudflared Pod] -->|7681| S[ClusterIP Service]
    S -->|8080| N[Nginx Sidecar]
    N -->|Loopback 7681| T[ttyd]
    T -->|443 or 6443| K[Kubernetes API]
```

NetworkPolicy는 Gateway API의 HTTPRoute와 독립적인 L3/L4 네트워크 접근 제어 기능입니다. 현재 클러스터에서는 Calico가 정책을 적용합니다. Ingress의 8080은 cloudflared의 포트가 아니라 Service가 전달하는 **목적지 Pod의 Nginx 포트**입니다.

실제 클러스터에서 Kubernetes API Service 및 Endpoint를 확인합니다.

```bash
kubectl get svc kubernetes -n default
kubectl get endpointslices -n default \
  -l kubernetes.io/service-name=kubernetes -o wide
kubectl get pods -n cloudflare --show-labels
```

작업 과정에서 확인한 API Service는 `10.96.0.1:443`, Endpoint는 `192.168.122.41:6443`입니다. cloudflared Label은 실제 결과와 `values.yaml`을 일치시킵니다.

`templates/networkpolicy.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}
  namespace: {{ .Release.Namespace }}
spec:
  podSelector:
    matchLabels:
      app: {{ .Release.Name }}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Values.networkPolicy.cloudflared.namespace }}
          podSelector:
            matchLabels:
              {{- toYaml .Values.networkPolicy.cloudflared.podLabels | nindent 14 }}
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - ipBlock:
            cidr: {{ .Values.networkPolicy.apiServiceCIDR }}
      ports:
        - protocol: TCP
          port: 443
    - to:
        - ipBlock:
            cidr: {{ .Values.networkPolicy.apiEndpointCIDR }}
      ports:
        - protocol: TCP
          port: 6443
```

`namespaceSelector`와 `podSelector`를 AND 조건으로 적용하여 cloudflared Pod의 접근만 허용합니다.

Egress는 Kubernetes API Service 및 실제 API Server Endpoint에 대한 통신을 허용하며, 그 외 인터넷 및 DNS 통신에 대한 허용 규칙은 구성하지 않습니다.

## 6. Helm 배포 및 검증

### 6.1. Chart 검증

```bash
kubectl get serviceaccount service-resume -n resume
kubectl get secret resume-auth -n resume

helm lint kubernetes/charts/web-terminal

helm template web-terminal kubernetes/charts/web-terminal \
  --namespace resume | kubectl apply --dry-run=server -f -
```

Chart에는 ConfigMap, Deployment, ClusterIP Service 및 NetworkPolicy가 구성되어 있어야 합니다. Nginx Sidecar의 `/healthz` 경로, `resume-auth` Secret Volume, `service-resume` ServiceAccount 및 Projected ServiceAccount Token Volume을 확인합니다.

NetworkPolicy의 Kubernetes API Service CIDR, API Endpoint CIDR 및 cloudflared Pod Label이 실제 클러스터 환경과 일치하는지 확인합니다. 기존 Resume Release에서 생성한 ServiceAccount와 Secret을 재사용하므로 Resume 배포가 먼저 완료되어 있어야 합니다.

### 6.2. 최초 설치 또는 업데이트

```bash
helm upgrade --install web-terminal kubernetes/charts/web-terminal \
  --namespace resume \
  --wait \
  --timeout 5m
```

### 6.3. 기존 Release 업데이트

```bash
helm upgrade web-terminal kubernetes/charts/web-terminal \
  -n resume \
  --wait \
  --timeout 5m
```

`upgrade --install`은 Release가 존재하지 않으면 설치하고 존재하면 업데이트합니다. `upgrade`는 기존 Release 업데이트에 사용합니다.

### 6.4. 배포 상태 확인

```bash
helm list -n resume
kubectl get all -n resume
kubectl get pods -n resume -o wide
kubectl rollout status deployment/web-terminal -n resume
kubectl get endpointslices -n resume
kubectl get networkpolicy web-terminal -n resume
```

Web Terminal Pod의 ttyd 및 Nginx Sidecar가 모두 Ready 상태(`2/2`)인지 확인합니다. ClusterIP Service의 EndpointSlice에 정상적인 Pod Endpoint가 등록되어 있고 NetworkPolicy가 생성되었는지 확인합니다.


## 7. 실제 ServiceAccount 권한 및 보안 검증

Web Terminal의 Bash에서 직접 실행합니다. 관리자 kubeconfig로 impersonation하는 방식이 아니라 실제 Pod 내부의 인증 주체를 검증합니다.

```bash
kubectl auth whoami
kubectl get nodes -o wide
kubectl get all -A
kubectl get pods -n resume -o wide
kubectl auth can-i list hpa -A
kubectl auth can-i update deployments -n resume
kubectl auth can-i patch deployments -n resume
kubectl auth can-i delete pods -n resume
kubectl auth can-i list secrets -A
kubectl auth can-i get secrets -n resume
kubectl auth can-i create pods --subresource=exec -n resume
kubectl auth can-i create pods --subresource=portforward -n resume
```

| 검증 항목 | 기대 결과 |
| --- | --- |
| `kubectl auth whoami` | `system:serviceaccount:resume:service-resume` |
| 노드 / Pod / HPA 조회 | 성공 (HPA 권한 `yes`) |
| Deployment 수정 / Pod 삭제 | `no` |
| Secret 조회 | `no` |
| Exec / Port Forward | `no` |

## 8. Cloudflare Tunnel 외부 연결

### 8.1. Published application Route 등록

Cloudflare Dashboard의 `Networking → Tunnels → osc-k8s → Routes`에서 `Add route`를 선택합니다. Tunnel 및 Connector의 최초 설치 절차는 [Resume 배포 문서](04-resume-deployment.md#71-tunnel)를 참조합니다.

Web Terminal의 Nginx Basic Authentication, 브라우저 입력 및 읽기 전용 권한을 검증한 후 기존 `osc-k8s` Tunnel에 추가 Route를 등록합니다. 별도 Tunnel이나 Connector를 만들 필요는 없습니다.

| 항목 | 값 |
| --- | --- |
| Route 유형 | Published application |
| Subdomain | `terminal` |
| Domain | `near2.app` |
| Path | 비워 둠 |
| Service URL | `http://web-terminal.resume.svc.cluster.local:7681` |
| Protect with Access | OFF (Nginx Basic Authentication 사용) |

### 8.2. Cache Bypass 및 외부 공개 범위

Cloudflare 도메인 관리 화면의 `Caching → Cache Rules`에서 Custom filter expression을 사용하여 두 호스트에 Bypass cache를 적용합니다.

```text
(http.host eq "resume.near2.app") or
(http.host eq "terminal.near2.app")
```

## 9. 인증정보 관리

| 항목 | 값 |
| --- | --- |
| Kubernetes Web Terminal | `https://terminal.near2.app` |
| 웹 인증 ID | `reviewer` |
| 웹 인증 비밀번호 | 별도 전달 (Resume과 동일) |
| Kubernetes 인증 주체 | `system:serviceaccount:resume:service-resume` |
| Kubernetes 접근 권한 | 읽기 전용 RBAC allowlist |
| 추가 설치 / kubeconfig 전달 | 불필요 |
