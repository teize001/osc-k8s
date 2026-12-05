# Resume Deployment

## 1. 개요

Resume Website는 Nginx Basic Authentication으로 접근을 제한하고 Cloudflare Tunnel로 외부 HTTPS 접속 주소를 제공합니다.

| 항목 | 설정 |
| --- | --- |
| 이미지 | `teize001/osc-resume` |
| 이미지 저장소 | Docker Hub Private Repository |
| 빌드 플랫폼 | `linux/arm64` |
| Helm Chart / Release | `resume` |
| Namespace | `resume` |
| ServiceAccount | `service-resume` |
| Service | `NodePort`, 80 → 30080 |
| Replica | 2 |
| 웹 인증 | Nginx Basic Authentication |
| 외부 HTTPS | `https://resume.near2.app` |
| Tunnel / Connector Release | `osc-k8s` / `cloudflared` |
| Connector Namespace | `cloudflare` |

![Application Architecture](../architecture/assets/logical-02.png)

## 2. 프로젝트 구성

```text
osc-k8s/
├── apps/
│   └── resume/
│       ├── nginx.conf
│       ├── requirements.txt
│       └── Dockerfile
└── private/
│   ├── resume.pdf
│   ├── resume.md
│   └── .htpasswd
├── mkdocs.yml
└── .dockerignore
```

`private/`는 이력서 원본 및 인증 파일을 관리하는 로컬 디렉터리입니다. Git에 포함하지 않습니다. Resume 이미지의 Docker 빌드 컨텍스트는 프로젝트 루트이며, Dockerfile에서는 필요한 파일만 명시적으로 복사합니다. `.htpasswd`는 이미지에 포함하지 않고 런타임에 마운트합니다.

`.gitignore` 예시:

```gitignore
/private/
**/.htpasswd
```

Docker 빌드에서도 `.htpasswd`가 불필요하게 전달되지 않도록 `.dockerignore`에 `private/.htpasswd`를 추가할 수 있습니다.

## 3. Basic Authentication 파일 생성

```bash
mkdir -p private

docker run --rm -it \
  --user "$(id -u):$(id -g)" \
  -v "$PWD/private:/auth" \
  httpd:2.4-alpine \
  htpasswd -cB /auth/.htpasswd reviewer
```

| 옵션 | 설명 |
| --- | --- |
| `--rm` | 명령 실행이 끝나면 컨테이너 제거 |
| `--user` | 현재 사용자 UID/GID로 파일 생성 |
| `-v` | 로컬 private 디렉터리를 컨테이너에 마운트 |
| `-c` | 인증 파일 신규 생성 (기존 파일 덮어쓰기 주의) |
| `-B` | bcrypt 해시 사용 |

사용자 이름은 `reviewer`이며 비밀번호는 프롬프트에서 입력합니다. 이 계정은 이력서 및 Web Terminal의 공용 웹 인증 계정입니다. 실제 비밀번호는 문서 및 Git에 기록하지 않습니다. 기존 파일에 사용자를 추가하거나 비밀번호를 변경할 때에는 다른 사용자 항목이 삭제되지 않도록 `-c`를 제외합니다.

## 4. Docker 이미지 빌드 및 로컬 검증

### 4.1. 이미지 빌드

```bash
docker build \
  --platform linux/arm64 \
  -f apps/resume/Dockerfile \
  -t teize001/osc-resume:0.1.2 \
  .
```

현재 Kubernetes 노드는 ARM64 환경입니다. Dockerfile은 MkDocs 정적 사이트를 빌드하여 Nginx에서 제공하는 구조를 전제로 합니다.

### 4.2. 컨테이너 로컬 실행

```bash
docker run --rm -d \
  --name resume \
  -p 8080:80 \
  -v "$PWD/private/.htpasswd:/etc/nginx/auth/.htpasswd:ro" \
  teize001/osc-resume:0.1.2
```

로컬의 `.htpasswd`를 Nginx 인증 파일 경로에 읽기 전용으로 마운트합니다.

```bash
curl -I http://localhost:8080/
curl -u reviewer -I http://localhost:8080/
curl -i http://localhost:8080/healthz
```

기대 결과는 미인증 요청 `401`, 올바른 인증정보를 사용한 요청 `200`, 인증이 필요 없는 Health Check 요청 `200`입니다. `curl -u reviewer`는 비밀번호를 별도로 입력받습니다.

Nginx에는 `/healthz` 경로가 구성되어 있어야 하며, liveness/readiness Probe에서도 동일한 경로를 사용합니다.

검증 완료 후 로컬 테스트 컨테이너를 종료합니다.

```bash
docker stop resume
```

### 4.3. Private Registry 업로드

Docker Hub에서 `teize001/osc-resume` Repository가 Private인지 확인합니다.

```bash
docker login -u teize001
docker push teize001/osc-resume:0.1.2
```

이미지 내용이 변경되면 기존 태그를 재사용하기보다는 새 버전을 부여합니다. Kubernetes에서 `IfNotPresent`를 사용하는 경우 동일 태그의 이전 이미지가 노드에 캐시되어 있을 수 있습니다.

## 5. Kubernetes Secret 구성

### 5.1. Namespace 생성

```bash
kubectl create namespace resume --dry-run=client -o yaml | \
kubectl apply -f -
```

Secret은 이를 사용하는 Pod와 동일한 Namespace에 생성합니다.

### 5.2. Nginx 인증 Secret

```bash
kubectl create secret generic resume-auth \
  -n resume \
  --from-file=.htpasswd=private/.htpasswd
```

Helm Chart의 Deployment에서 `resume-auth`를 Secret Volume으로 참조하고 `/etc/nginx/auth`에 읽기 전용으로 마운트합니다. Secret Key가 `.htpasswd`이므로 컨테이너 내부 경로는 `/etc/nginx/auth/.htpasswd`가 됩니다. Web Terminal도 동일한 Namespace에 있으므로 별도 인증 Secret을 생성하지 않고 이 Secret을 Nginx Sidecar에만 마운트합니다.

`values.yaml`의 연동 설정:

```yaml
auth:
  enabled: true
  existingSecret: resume-auth
  mountPath: /etc/nginx/auth
```

Deployment Template에도 위 설정을 참조하는 `volumes`와 `volumeMounts`가 필요합니다. 이 설정이 누락되면 Nginx는 인증 파일을 찾지 못하여 `403 Forbidden`을 반환할 수 있습니다.

인증 파일을 변경한 경우 Secret을 갱신합니다.

```bash
kubectl create secret generic resume-auth \
  -n resume \
  --from-file=.htpasswd=private/.htpasswd \
  --dry-run=client -o yaml | kubectl apply -f -
```

### 5.3. Docker Hub 이미지 다운로드 인증

Docker Hub에서 이미지 Pull 전용 Read-only Personal Access Token을 발급합니다. 이미지 업로드용 인증정보와 분리합니다.

```bash
REGISTRY_CONFIG=$(mktemp -d)

docker --config "$REGISTRY_CONFIG" login -u teize001
```

로그인 프롬프트에 Read-only Token을 입력합니다. 로그인에 성공한 후 다음 명령을 실행합니다.

```bash
kubectl create secret generic dockerhub-secret \
  -n resume \
  --type=kubernetes.io/dockerconfigjson \
  --from-file=.dockerconfigjson="$REGISTRY_CONFIG/config.json"

rm -rf "$REGISTRY_CONFIG"
unset REGISTRY_CONFIG
```

임시 Docker 설정 파일은 Kubernetes Secret 생성이 성공한 후 삭제합니다. 이미 Secret이 존재한다면 `--dry-run=client -o yaml | kubectl apply -f -` 방식을 사용하여 갱신할 수 있습니다.

Deployment는 다음 설정을 통해 Private Registry 인증정보를 사용합니다.

```yaml
imagePullSecrets:
  - name: dockerhub-secret
```

```bash
kubectl get secrets -n resume
```

## 6. Helm 배포 및 검증

### 6.1. Chart 검증

```bash
helm lint kubernetes/charts/resume

helm template resume kubernetes/charts/resume \
  --namespace resume | kubectl apply --dry-run=server -f -
```

Chart에는 Deployment, NodePort Service, ServiceAccount, ClusterRole 및 ClusterRoleBinding이 구성되어 있어야 합니다. `/healthz` Probe, `resume-auth` Volume, `dockerhub-secret` 참조를 확인합니다.

### 6.2. 최초 설치 또는 업데이트

```bash
helm upgrade --install resume kubernetes/charts/resume \
  --namespace resume \
  --wait \
  --timeout 5m
```

### 6.3. 기존 Release 업데이트

```bash
helm upgrade resume kubernetes/charts/resume \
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
kubectl rollout status deployment/resume -n resume
kubectl get endpointslices -n resume
```

기대 결과는 Deployment `2/2` Ready, 두 Pod `1/1 Running`, NodePort `80:30080/TCP`입니다. Topology Spread Constraints에 의해 Worker 간 분산 배치를 유도하지만 `ScheduleAnyway` 설정이므로 분산이 강제되지는 않습니다.

내부 네트워크에서 NodePort를 확인합니다.

```bash
curl -i http://192.168.64.6:30080/healthz
```

> 기존 Helm 연결 테스트가 인증이 필요한 `/` 경로를 호출한다면 `401`로 실패할 수 있습니다. 테스트 경로를 `/healthz`로 수정한 뒤 `helm test resume -n resume --logs`를 실행합니다. 이는 서비스 연결 검증이며 실제 인증 성공은 별도로 확인합니다.

### 6.5. Helm Test

`kubernetes/charts/resume/templates/tests/test-connection.yaml`에서 인증이 필요한 `/` 대신 `/healthz`를 조회합니다. 기존 테스트에서 Service 연결은 성공했지만 `401 Unauthorized` 응답으로 실패한 것이 확인되었습니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "resume.fullname" . }}-test-connection"
  labels:
    {{- include "resume.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-delete-policy": before-hook-creation
spec:
  automountServiceAccountToken: false
  containers:
    - name: wget
      image: busybox:1.37
      command: ["wget"]
      args:
        - "-O"
        - "-"
        - "-T"
        - "5"
        - "http://{{ include "resume.fullname" . }}:{{ .Values.service.port }}/healthz"
  restartPolicy: Never
```

```bash
helm upgrade resume kubernetes/charts/resume -n resume --wait
helm test resume -n resume --logs
```

기대 결과는 `Phase: Succeeded`와 `ok` 응답입니다. 수정 후 테스트 성공 여부는 별도로 확인합니다.

## 7. Cloudflare Tunnel 구성

### 7.1. Tunnel 생성

Cloudflare Dashboard에서 `near2.app` 도메인의 관리 상태를 확인하고 `Networking → Tunnels → Create Tunnel`을 선택합니다.

- Tunnel 이름: `osc-k8s`
- Connector: cloudflared

### 7.2. Namespace 및 Tunnel Token Secret 생성

```bash
kubectl create namespace cloudflare
```

이미 Namespace가 존재하면 이 명령을 생략합니다.

Cloudflare에서 생성한 Tunnel Token을 붙여넣기 합니다. Token은 화면에 표시하지 않으며 비어 있는 값은 등록하지 않습니다.

```zsh
read -rs "TUNNEL_TOKEN?Tunnel Token: "
echo

if [[ -n "$TUNNEL_TOKEN" ]]; then
  printf '%s' "$TUNNEL_TOKEN" | \
    kubectl create secret generic cloudflared-token \
      -n cloudflare \
      --from-file=token=/dev/stdin
else
  echo "Tunnel Token is empty; Secret was not created."
fi

unset TUNNEL_TOKEN
```

```bash
kubectl describe secret cloudflared-token -n cloudflare
```

`token`의 크기가 `0 bytes`가 아닌지 확인합니다. Token 원문은 출력하지 않습니다.

### 7.3. cloudflared Helm 배포

기존 `kubernetes/charts/cloudflared` Chart를 사용합니다. Connector는 `cloudflared-token` Secret의 `token` Key를 `TUNNEL_TOKEN` 환경변수로 참조합니다.

```bash
helm lint kubernetes/charts/cloudflared

helm upgrade --install cloudflared \
  kubernetes/charts/cloudflared \
  -n cloudflare \
  --wait --timeout 5m
```

```bash
kubectl get pods -n cloudflare -o wide
kubectl logs -n cloudflare -l app=cloudflared --tail=30
```

Cloudflare Dashboard에서 Active replicas가 2이고 Tunnel 상태가 `Healthy`인지 확인합니다.

### 7.4. Published application Route 등록

Cloudflare Dashboard의 `Networking → Tunnels → osc-k8s → Routes`에서 `Add route`를 선택합니다.

| 항목 | 값 |
| --- | --- |
| Route 유형 | Published application |
| Subdomain | `resume` |
| Domain | `near2.app` |
| Path | 비워 둠 |
| Service URL | `http://resume.resume.svc.cluster.local:80` |
| Additional application settings | 기본값 |

Service DNS는 `resume` Namespace에 있는 `resume` Service를 의미합니다. cloudflared가 클러스터 내부에서 실행되므로 NodePort 30080을 경유하지 않습니다. Cloudflare가 공개 호스트명에 대한 DNS 레코드를 구성합니다.

### 7.5. 외부 HTTPS 검증

```bash
curl -I https://resume.near2.app/
curl -u reviewer -I https://resume.near2.app/
```

브라우저에서도 `https://resume.near2.app`에 접속하여 Basic Authentication 및 이력서 페이지 표시를 확인합니다.

브라우저와 Cloudflare Edge 사이 및 Tunnel 구간은 암호화됩니다. Connector와 Nginx 사이의 통신은 현재 구성에서 HTTP입니다. 내부 NodePort는 외부에 별도로 포트 포워딩하지 않습니다.

### 7.6. Cache Bypass 및 외부 공개 범위

Cloudflare 도메인 관리 화면의 `Caching → Cache Rules`에서 Custom filter expression을 사용하여 Bypass cache를 적용합니다.

```text
(http.host eq "resume.near2.app")
```

## 8. 인증정보 관리

| Secret | Namespace | 용도 |
| --- | --- | --- |
| `resume-auth` | `resume` | Resume Nginx Basic Authentication |
| `dockerhub-secret` | `resume` | Docker Hub Private 이미지 Pull |
| `cloudflared-token` | `cloudflare` | Cloudflare Tunnel 연결 |

인증정보의 원문, Secret YAML 및 관리자 kubeconfig는 Git이나 공개 포트폴리오에 포함하지 않습니다.

| 항목 | 값 |
| --- | --- |
| 이력서 | `https://resume.near2.app` |
| 웹 인증 ID | `reviewer` |
| 웹 인증 비밀번호 | 별도 전달 |
