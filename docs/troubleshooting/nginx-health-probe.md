# Nginx Health Probe Failure (HTTP 401)

## 1. 증상

이력서 서비스 배포 과정에서 HTTP Probe 실패로 컨테이너가 반복적으로 재시작되는 문제가 발생했습니다.

### 1.1. 발생 환경

| 항목 | 설정 |
| --- | --- |
| Namespace | `resume` |
| Deployment | `resume` |
| Replica | 2 |
| Image | `teize001/osc-resume:0.1.0` |
| HTTP Probe 경로 | `/` |
| 인증 방식 | Nginx Basic Authentication |

### 1.2. 장애 로그

Private Registry 인증, 이미지 다운로드 및 Pod 스케줄링은 정상적으로 수행되었으나, Liveness Probe에서 HTTP 401 응답이 발생했습니다.

```text
Normal   Scheduled  Successfully assigned resume/resume-95ccd956f-57kc4 to worker1
Normal   Pulled     Successfully pulled image "teize001/osc-resume:0.1.0"
Warning  Unhealthy  Liveness probe failed: HTTP probe failed with statuscode: 401
Normal   Killing    Container resume failed liveness probe, will be restarted
```

두 Pod 모두 Ready 상태가 되지 않았으며, Liveness Probe 실패로 컨테이너가 재시작되었습니다.

```text
NAME                       READY   STATUS    RESTARTS
resume-95ccd956f-57kc4     0/1     Running   1
resume-95ccd956f-bd6jw     0/1     Running   1

NAME                     READY   UP-TO-DATE   AVAILABLE
deployment.apps/resume   0/2     2            0
```

## 2. 원인 분석

Pod의 이벤트와 실행 상태를 확인하여 장애 발생 범위를 분석했습니다.

| 검증 항목 | 결과 |
| --- | --- |
| Private Registry 인증 | 정상 |
| Container Image 다운로드 | 정상 |
| Pod 스케줄링 | 정상 |
| 컨테이너 실행 | 정상 |
| Liveness Probe | HTTP 401 |
| Pod Readiness | 실패 |

Kubelet은 Pod IP의 HTTP 포트로 Probe 요청을 전송하며, HTTP 응답 상태 코드가 200 이상 400 미만인 경우 성공으로 판단합니다.

이력서 페이지에는 Nginx Basic Authentication이 적용되어 있으나, Liveness Probe와 Readiness Probe는 인증정보 없이 `/` 경로에 접근하도록 구성되어 있었습니다.

Liveness Probe의 HTTP 401 응답과 컨테이너 재시작은 이벤트에서 직접 확인했습니다. Readiness Probe 역시 동일한 경로를 사용하므로 인증 실패가 원인인 것으로 판단했습니다.

```mermaid
flowchart TD
    A[Kubelet] -->|HTTP GET /| B[Nginx]
    B -->|401 Unauthorized| C[Probe Failure]
    C --> D[Liveness: Container Restart]
    C --> E[Readiness: Not Ready]
```

이미지 다운로드 및 Pod 스케줄링은 정상적으로 수행되었으므로, 인프라 또는 CNI 장애가 아닌 애플리케이션 인증 설정과 Health Check 설정 간의 불일치로 판단했습니다.

## 3. 해결 방법

### 3.1. Health Check 전용 경로 추가

Nginx의 `server` 블록에 인증 없이 상태를 확인할 수 있는 `/healthz` 경로를 추가했습니다.

```nginx
location = /healthz {
    auth_basic off;
    access_log off;
    default_type text/plain;
    return 200 "ok\n";
}
```

기존 이력서 페이지의 인증 설정은 유지하고, Health Check 경로만 인증 대상에서 제외하도록 구성했습니다.

이를 통해 Probe 설정에 별도의 인증정보를 포함하지 않고 Nginx의 HTTP 응답 상태를 확인할 수 있습니다.

### 3.2. Helm Probe 설정 변경

`kubernetes/charts/resume/values.yaml`에서 Liveness Probe와 Readiness Probe의 경로를 `/healthz`로 변경했습니다.

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: http
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /healthz
    port: http
  initialDelaySeconds: 2
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

변경된 요청 흐름은 다음과 같습니다.

```mermaid
flowchart TD
    A[Kubelet] -->|HTTP GET /healthz| B[Nginx]
    B -->|200 OK| C[Probe Success]
    D[Browser] -->|HTTP GET /| E[Basic Authentication]
    E -->|Authenticated| F[Resume Page]
```

### 3.3. 이미지 재빌드 및 배포

변경된 Nginx 설정을 포함하여 Docker 이미지를 다시 빌드하고 Private Registry에 업로드합니다.

다음은 이미지 버전을 `0.1.1`로 지정한 예시입니다.

```bash
docker build \
  --platform linux/arm64 \
  -f apps/resume/Dockerfile \
  -t teize001/osc-resume:0.1.1 .

docker push teize001/osc-resume:0.1.1
```

Helm Chart의 이미지 버전을 변경하고 프로젝트 루트에서 배포합니다.

```bash
helm lint kubernetes/charts/resume

helm upgrade resume kubernetes/charts/resume \
  -n resume --wait --timeout 5m
```

## 4. 검증

### 4.1. Deployment 및 Pod 상태

Deployment의 배포 상태와 Pod의 Ready 상태를 확인합니다.

```bash
kubectl rollout status deployment/resume -n resume
kubectl get pods -n resume -o wide
kubectl get deployment -n resume
kubectl get events -n resume --sort-by=.lastTimestamp
```

### 4.2. HTTP 응답 확인

Management 노드에서 NodePort를 통해 Health Check 및 이력서 페이지의 인증 동작을 확인합니다.

```bash
NODE_IP=192.168.122.41

curl -i "http://${NODE_IP}:30080/healthz"
curl -I "http://${NODE_IP}:30080/"
```

Health Check는 HTTP 200을 반환하고, 인증정보 없이 이력서 페이지에 접근하는 경우 HTTP 401을 반환해야 합니다.

### 4.3. Helm Test

Helm Test의 접속 경로도 `/healthz`로 변경하여 서비스 연결 상태를 검증합니다.

```bash
helm test resume -n resume --logs
```

### 4.4. 검증 결과

| 검증 항목 | 완료 기준 | 결과 |
| --- | --- | --- |
| Resume Deployment | 2/2 Ready | PASS |
| Resume Helm Test | Succeeded | PASS |
| 외부 서비스 접근 | HTTPS 및 웹 인증 | PASS |

개별 NodePort HTTP 응답 및 복구 직후의 컨테이너 재시작 횟수는 별도 검증 로그로 기록하지 않았습니다.

## 5. 결과

애플리케이션의 인증 경로와 Health Check 경로를 분리하여 Probe 실패 문제에 대응했습니다.

기존 이력서 페이지의 Basic Authentication을 유지하면서 Kubernetes가 별도의 인증정보 없이 컨테이너의 HTTP 응답 상태를 확인할 수 있도록 구성했습니다.

최종 Deployment의 Ready 상태, Helm Test 및 외부 서비스 접근 검증을 완료했습니다.

향후 인증이 적용되는 애플리케이션을 배포할 때는 Health Check 전용 경로를 구성하고, 배포 과정에서 Probe 응답과 Deployment의 Ready 상태를 함께 검증합니다.

**관련 참고 자료**

- [Kubernetes - Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [NGINX - ngx_http_auth_basic_module](https://nginx.org/en/docs/http/ngx_http_auth_basic_module.html)