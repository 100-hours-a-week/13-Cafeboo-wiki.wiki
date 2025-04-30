# 1. 확장성 적용 방안 
서비스 사용량 증가 시 요청 부하를 감당하기 위한 **컨테이너화**, **오토스케일링**, **부하 분산** 외 기능 적용

![ai아키텍쳐-Page-1 drawio (1)](https://github.com/user-attachments/assets/a53f9618-04aa-436b-9a70-c7afffb4788c)

##  1. 컨테이너화 (Containerization)
- 각 모듈 및 API 서버는 Docker 컨테이너로 구성
- `Dockerfile`을 각 기능별로 작성 (예: module-1, module-4 등)


## 2. Kubernetes 클러스터 구성

```plaintext
[ Load Balancer (Ingress) ]
            ↓
[ FastAPI Gateway (Router) ]
            ↓
+----------------------------------------------+
|              Kubernetes Cluster              |
|                                              |
|  [module-1 pod]  [module-2 pod]              |
|  [module-3 pod]  [module-5 pod]              |
|  [postgres pod]  [vector DB pod]             |
|                                              |
|  GPU Node Pool:                              |
|    [module-4 pod - LLM+RAG (GPU)]            |
+----------------------------------------------+
```

## 3. 부하 분산 (Load Balancing)
- **NGINX Ingress Controller** 또는 **Istio**
- FastAPI의 라우팅 구조와 연계
  - `/internal/ai/predict_limit` → module-1
  - `/internal/ai/coffee_recommend` → module-5

## 4. 오토스케일링 (Auto Scaling)
- Kubernetes HPA (Horizontal Pod Autoscaler) 사용
- CPU 사용률 또는 사용자 요청 수(QPS) 기준으로 스케일 조정

예시 (module-5):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: module-5-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: module-5
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

## 5. 비동기 및 배치 처리 (Batch/Queue)
- `module-4`: 주간 리포트 생성을 위한 **비동기 큐 처리**
- Celery + Redis, 또는 Kubernetes CronJob 사용
- 비동기 처리를 통해 메인 API 서버 부하 분산

## 6. GPU 리소스 할당 (GPU Node Pool)
- LLM 기반 모듈(`module-4`)은 GPU 노드에 배치
- Taints & Tolerations 혹은 `nodeSelector`로 GPU 전용 스케줄링 설정

```yaml
spec:
  containers:
  - name: module-4
    resources:
      limits:
        nvidia.com/gpu: 1
  nodeSelector:
    accelerator: nvidia
```

## 7. CI/CD 파이프라인
- GitHub Actions로 코드 푸시 시 자동 빌드
- ArgoCD 또는 Tekton을 통한 배포 자동화

Workflow:
1. Git push → GitHub Actions
2. Docker Image Build & Push
3. ArgoCD가 이미지 변경 감지 → 자동 배포

## 8. 모니터링 & 로깅
- **Prometheus + Grafana**: 메트릭 수집 및 대시보드 시각화
- **ELK Stack** (ElasticSearch + Logstash + Kibana): 로그 수집 및 조회
- 장애 대응 및 트래픽 분석에 유용

## 기술 스택 요약

| 목적               | 기술 스택                          |
|--------------------|-------------------------------------|
| 컨테이너화         | Docker                              |
| 오케스트레이션     | Kubernetes                          |
| API 서비스         | FastAPI                             |
| 부하 분산          | NGINX Ingress, Istio                |
| 오토스케일링       | HPA, KEDA                           |
| 배치/비동기 작업   | Celery + Redis, Kubernetes CronJob  |
| GPU 할당           | Nvidia GPU Operator                 |
| CI/CD              | GitHub Actions + ArgoCD             |
| 모니터링           | Prometheus + Grafana                |
| 로깅               | ELK Stack (ElasticSearch 등)        |

---

## 시각화 다이어그램 요약

```plaintext
            ┌──────────────┐
            │ LoadBalancer │
            └─────┬────────┘
                  │
        ┌─────────▼──────────┐
        │   FastAPI Gateway  │
        └─────────┬──────────┘
                  │
        ┌─────────▼──────────── Kubernetes Cluster ─────────────┐
        │  [module-1 pod]   [module-2 pod]   [module-3 pod]     │
        │  [module-5 pod]   [postgres pod]   [vector DB pod]    │
        │                   [module-4 pod - GPU]                │
        └───────────────────────────────────────────────────────┘
```
![image](https://github.com/user-attachments/assets/2b5dfca6-2ca5-4bb8-9619-e343fbcf7898)
  
---
 
# 2. 모니터링 및 로깅 구성 방안

## 모니터링 주요 지표

| 분류         | 지표                      | 설명 |
|--------------|---------------------------|------|
| API 레벨  | 응답 시간 (Latency)       | 각 AI API 엔드포인트의 평균/최대 응답 시간 |
| API 레벨  | 오류율 (Error Rate)       | HTTP 4xx / 5xx 응답 비율 |
| 모델 레벨 | 추론 시간 (Inference Time) | LightGBM, fastText, OpenAI 모델 추론 시간 |
| 시스템    | CPU 사용률                | Kubernetes Pod 단위 자원 사용량 |
| 시스템    | GPU 사용률                | GPU Pod(module-4) 사용률 및 메모리 |
| 배치/큐 지표 | 리포트 큐 길이, 작업 성공/실패 건수      | batch 안정성 모니터링 |
| 사용자 지표  | 요청 수, 엔드포인트별 호출 건수         | UX 개선 및 트래픽 분포 파악 |


## 구성 툴 스택

| 목적          | 도구                           | 설명 |
|---------------|----------------------------------|------|
| 메트릭 수집   | Prometheus                       | CPU, 메모리, 커스텀 메트릭 수집 |
| 시각화        | Grafana                          | 대시보드 구성 |
| GPU 모니터링  | NVIDIA DCGM Exporter             | GPU 메트릭 Prometheus로 export |
| 로깅 수집     | Fluent Bit / Fluentd             | 로그 필터링 및 수집 |
| 로그 저장소   | Elasticsearch                    | 로그 저장 |
| 로그 조회     | Kibana                           | 로그 검색 및 분석 UI |
| 트레이싱      | OpenTelemetry / Jaeger           | API 호출 흐름 추적 (A → B → C) |


## FastAPI 지표 수집  (Prometheus)
### 메트릭 수집

| 구성 요소                | 설명 |
|--------------------------|------|
| `prometheus_fastapi_instrumentator` | FastAPI 요청/응답 메트릭 자동 수집 |
| `prometheus_client.Histogram`       | 모델 추론 시간 수동 수집 |
| `DCGM Exporter`                     | NVIDIA GPU 메트릭 수집 |
| `Node Exporter`                     | 시스템 자원 (CPU/MEM) 수집 |

### 로그 수집

| 대상 모듈     | 방식                                |
|----------------|--------------------------------------|
| module-1 ~ 5    | Python logging + stdout → Fluent Bit |
| Batch Server    | stderr 로그 수집 or Job 로그 export |
| FastAPI 라우터  | custom middleware 로깅 추가 가능     |


## GPU 메트릭 수집 (DCGM)
- NVIDIA 공식 [dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) 사용
- 주요 지표:
  - `DCGM_FI_DEV_GPU_UTIL` (GPU 사용률)
  - `DCGM_FI_DEV_FB_USED` (메모리 사용량)

## Grafana 대시보드 구성 예시
| 패널 이름             | 내용 |
|------------------------|------|
| Module 응답 시간      | 각 module별 95th/99th percentile 응답 시간 |
| API 오류율          | 4xx, 5xx 비율 추이 |
| GPU 사용량           | module-4의 GPU 사용률 및 memory 사용량 |
| 리포트 처리 상태     | module-4의 리포트 성공/실패 비율 |
| 사용자 트래픽        | 요청 수, 피크 시간, 인기 엔드포인트 |

## GCP + Grafana 기반 AI 시스템 모니터링 구성 정리

| 범주        | 지표                             | 설명 |
|-------------|----------------------------------|------|
| API         | 응답 시간, 오류율                | 엔드포인트별 응답 시간, 5xx 오류율 |
| 모델        | 추론 시간                        | LightGBM, LLM 등의 처리 시간 |
| 인프라      | CPU, 메모리, GPU 사용률          | GKE Pod 및 GPU 노드 상태 |
| 배치/큐     | 큐 길이, 작업 성공/실패 비율     | module-4 리포트 처리 모듈 |
| 사용자 행동 | 요청 수, 사용자별 트래픽 분포     | API 사용량 모니터링 |


## GCP 도구 스택

| 기능         | 도구                       | 설명 |
|--------------|----------------------------|------|
| 지표 수집    | **Cloud Monitoring**       | 시스템, 앱, 커스텀 메트릭 수집 |
| 로그 분석    | **Cloud Logging**          | FastAPI 및 GKE 로그 수집 |
| 분산 추적    | **Cloud Trace**            | API 호출 흐름 시각화 |
| 오류 알림    | **Cloud Error Reporting**  | 예외 자동 집계 및 알림 |
| 성능 분석    | **Cloud Profiler**         | CPU/메모리 Hotspot 추적 |
| 비동기 처리  | **Cloud Tasks / PubSub**   | 큐 기반 AI 리포트 분산 처리 |

## Helm 번들 추천

- `kube-prometheus-stack` : Prometheus + Grafana
- `dcgm-exporter` : GPU 상태 모니터링
- `Fluent Bit` : 로그 수집 → Cloud Logging 연동
- `OpenTelemetry Collector` : Trace, Metric, Log 통합 수집


## 전체 구성 흐름 요약

```plaintext
+--------------------------+
|      FastAPI Service     |
+------------+-------------+
             |
             v
+--------------------------+
|  Prometheus / Exporters  | ← (metrics)
+--------------------------+
             |
             v
+-----------+-------------+
|       Grafana           |
|  (Cloud Monitoring Plugin) |
+--------------------------+

+--------------------------+
|     Cloud Logging        | ← (Fluent Bit)
|     Cloud Trace          | ← (OpenTelemetry)
|     Error Reporting      |
+--------------------------+
```

## 정리

- GCP에서 제공하는 **Cloud Monitoring + Grafana** 조합은 AI API 시스템의 메트릭, 추론 시간, GPU 사용률 등을 효과적으로 분석 가능
- GCP 기본 서비스 + Grafana 연동을 통해 **효율적 시각화 및 운영 체계 구축 가능**
- GKE, Cloud Run 등 GCP 인프라 전반에 활용 가능

## Prometheus + Grafana 퍼센타일 응답 시간 시각화 구성
HTTP 요청의 응답 시간을 측정하기 위한 **Histogram** 메트릭
- `http_request_duration_seconds_bucket`
- `http_request_duration_seconds_sum`
- `http_request_duration_seconds_count`

### Grafana 패널 구성

| 섹션               | 설명 |
|--------------------|------|
| 응답 지연 분석      | 평균, 95%, 99% 응답 시간 추이 |
| 느린 경로 추적      | `/predict_limit`, `/recommend` 별 지연 |
| 사용자 체감 지연 비교 | 평균 vs 99퍼센타일 비교 그래프 |

### Grafana JSON Snippet 예시
```json
{
  "title": "99th Percentile Latency",
  "type": "timeseries",
  "targets": [
    {
      "expr": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))",
      "legendFormat": "99th percentile",
      "interval": ""
    }
  ],
  "fieldConfig": {
    "defaults": {
      "unit": "ms"
    }
  }
}
```
> 위 JSON은 Grafana에서 `Dashboard → Import → Paste JSON`으로 사용 가능

### 유의
- Histogram 메트릭이 먼저 애플리케이션에서 정의
- `prometheus_fastapi_instrumentator`, `prometheus_flask_exporter` 등을 통해 수집
- `rate()`의 윈도우는 요청 수에 따라 `1m`, `5m`, `10m` 등으로 조절

## 알림 및 운영 설정
- Slack 또는 Webhook 알림 연동
- 경고 예시:
  - 오류율 5% 초과 시 경고
  - 추론 시간 1초 초과 시 경고

| 조건                          | 알림 채널 |
|-------------------------------|------------|
| 응답 시간 99% > 1.5초         | Slack      |
| GPU 사용률 > 90%              | Email      |
| 리포트 실패율 > 5%            | Slack + PagerDuty |
| 5xx 오류율 > 2% (5분 평균)     | Slack      |


## Helm 기반 번들 구성
- `kube-prometheus-stack` (Prometheus, Grafana, Node Exporter 포함)
- `dcgm-exporter` (GPU 모니터링)
- `fluent-bit` → Elasticsearch → Kibana
- `openTelemetry-collector` → Jaeger

## 예시 아키텍처 시각화

```plaintext
+---------------------+       +---------------------+
| FastAPI Endpoints   | <---> | Prometheus Metrics  |
+---------------------+       +---------------------+
        |                               |
        |       +-------------+         |         +----------+
        +-----> | GPU Pod     | ------> |         | Grafana  |
                | (module-4)  | dcgm     | <-----+ | Alerts   |
                +-------------+         |         +----------+
        |                               |
        |       +-------------+         |         +----------+
        +-----> | Batch Queue | ------> |         | Kibana   |
                +-------------+ logs    | <-----+ | Search   |
                                        |         +----------+
```


