# 1. 확장성 적용 방안
서비스 사용량 증가 시 요청 부하를 감당하기 위한 **컨테이너화**, **오토스케일링**, **부하 분산** 등을 적용한 구조입니다.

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

