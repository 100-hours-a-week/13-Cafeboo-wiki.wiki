## 🧱 아키텍처 설계

<img width="650" alt="스크린샷 2025-05-01 오후 5 46 53" src="https://github.com/user-attachments/assets/cd6cec7e-b220-4f48-9532-366032654851" />

## ci/cd 파이프라인

<img width="251" alt="스크린샷 2025-05-01 오후 5 47 01" src="https://github.com/user-attachments/assets/299e6983-5283-4325-9e99-242095f88ed4" />

## 모니터링 파이프라인

<img width="189" alt="스크린샷 2025-05-01 오후 5 47 09" src="https://github.com/user-attachments/assets/58d0a5df-234c-4fe1-9608-1e974ced830f" />

## 인프라 흐름도


## 1. Kubernetes 도입 필요성 결정

❓ 왜 Kubeadm만으로는 부족한가?
Kubeadm은 단일 클러스터 설치에 유용하지만, 관리형 서비스(EKS/GKE) 수준의 자동 스케일링, 로깅/모니터링 통합, 보안 정책, 멀티 계정 간 연동 등을 수동으로 구성해야 하므로 운영 복잡도가 급증합니다.

✅ Kubernetes 도입의 핵심 필요성
마이크로서비스 확장: 다이어그램상 최소 10개 이상의 마이크로서비스(ECS/EKS 기반) 운영 중. 서비스 간 독립적 배포 및 장애 격리 필요.

배포 전략 고도화: ArgoCD + Helm 기반 GitOps, Canary/Rolling 배포 전략을 도입하려면 Deployment-level 제어가 가능한 Kubernetes가 적합.

환경 분리/통합 관리: dev/stage/prod 환경을 각각 별도 AWS 계정/클러스터로 관리하고 있음 → Namespace 및 RBAC 기반 격리 필요.

CI/CD 및 IaC 통합: GitHub Actions + ArgoCD + Terraform 등 DevOps 구성요소와 통합이 자연스럽고 효율적임.

2. Kubernetes 배포 아키텍처 설계

2.1 클러스터 구성

2.2 네임스페이스 전략

2.3 리소스 종류

2.4 서비스 디스커버리 및 로드밸런싱

2.5 스토리지

2.6 배포 전략


단계 | 전략 | 도구
-- | -- | --
dev | Rolling | GitHub Actions + ArgoCD
stage | Canary or Blue-Green | ArgoCD + Helm (Argo Rollouts optional)
prod | Rolling with Auto-Rollback | ArgoCD + Slack 알림
공통 | Hook-based pre/post 작업 | Helm, Init Container 등


배포 실패 대응 (자동 롤백 + 알림)
ArgoCD가 자동으로 Health 상태를 감지하여 Sync Fail 시 롤백

AlertManager + Slack 연동으로 실시간 알림 수신

GitHub Actions에서도 배포 후 슬랙 알림 전송



3. 로깅 및 모니터링 설계

4. ??

스크립트 예시
예상 비용
기술 명세표


항목 | Prometheus | Jaeger
-- | -- | --
다루는 데이터 | 메트릭 (시계열 숫자) | 트레이스 (요청의 흐름)
데이터 예시 | CPU 사용률, 파드 상태, HTTP 요청 수 | A 요청이 백엔드 → AI → DB 순으로 1.5초 걸림
목적 | 시스템 리소스/상태 모니터링 | 요청 단위 병목 추적
시각화 도구 | Grafana | Jaeger UI or Grafana Tracing 패널
수집 방식 | pull 방식 (exporter에서 metric 수집) | push 방식 (애플리케이션에서 trace 전송)
예시 질문 | "지금 서버 CPU가 90% 넘었어?" | "이 API 요청이 왜 느리지?"



요소 | 도구 | 설명
-- | -- | --
쿠버네티스 리소스 | Prometheus | 파드, 컨테이너, 네임스페이스 리소스 등
AWS 자원 (EC2, RDS 등) | CloudWatch | 인프라 상태, 네트워크, 로드밸런서 등
로그 | Loki + FluentBit / CloudWatch Logs | 선택적 로그 집계
알림 | AlertManager / CloudWatch Alarm | 메트릭 기반 경보
시각화 | Grafana (CloudWatch 플러그인 사용) | 둘 다 조회 가능

