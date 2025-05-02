## 🧱 아키텍처 설계

<img width="602" alt="스크린샷 2025-05-02 오후 1 51 30" src="https://github.com/user-attachments/assets/6e6931c4-6aeb-4d4f-afa9-6b9182f9a463" />

## ci/cd 파이프라인

<img width="234" alt="스크린샷 2025-05-02 오후 1 51 52" src="https://github.com/user-attachments/assets/594972d3-9a18-4d75-bf1c-1ea9c4f19dfa" />

## 모니터링 파이프라인
<img width="454" alt="스크린샷 2025-05-02 오후 12 42 45" src="https://github.com/user-attachments/assets/bee04279-74e4-4cf5-bcac-a2339e6fa3f1" />


## 인프라 흐름도
<img width="461" alt="스크린샷 2025-05-02 오후 12 42 52" src="https://github.com/user-attachments/assets/360cdd9c-f3ef-4b01-b6b6-39dc707f5268" />


## 1. Kubernetes 도입 필요성 결정

### 왜 Kubeadm만으로는 부족한가?

Kubeadm은 단일 클러스터 설치에 유용하지만, 관리형 서비스(EKS/GKE) 수준의 자동 스케일링, 로깅/모니터링 통합, 보안 정책, 멀티 계정 간 연동 등을 수동으로 구성해야 하므로 운영 복잡도가 급증합니다.

### Kubernetes 도입의 핵심 필요성
- 마이크로서비스 확장: 다이어그램상 최소 10개 이상의 마이크로서비스(ECS/EKS 기반) 운영 중. 서비스 간 독립적 배포 및 장애 격리 필요.

- 배포 전략 고도화: ArgoCD + Helm 기반 GitOps, Canary/Rolling 배포 전략을 도입하려면 Deployment-level 제어가 가능한 Kubernetes가 적합.

- 환경 분리/통합 관리: dev/stage/prod 환경을 각각 별도 AWS 계정/클러스터로 관리하고 있음 → Namespace 및 RBAC 기반 격리 필요.

- CI/CD 및 IaC 통합: GitHub Actions + ArgoCD + Terraform 등 DevOps 구성요소와 통합이 자연스럽고 효율적임.

## 2. 인프라 아키텍처 설계

### 2.1 클라우드별 계정 및 환경


계정/플랫폼 | 환경 목적 | 주요 구성 요소
-- | -- | --
AWS Shared | 공통 인프라 (관측 및 보안) | Prometheus, Grafana, Loki, OpenVPN, S3, ACM, WAF
AWS Dev | 개발 환경 | Docker 기반 서비스(Chat, BE, AI), ALB, 단일 DB
AWS Stage | 검증 환경 | EKS
AWS Prod | 운영 환경 | EKS
GCP | AI 분석 및 벡터DB | AI 서비스(GPU), chromaDB (Docker 기반)


### 2.2 클러스터 구성

### 2.3 리소스 종류

### 2.4 서비스 디스커버리 및 로드밸런싱

### 2.5 스토리지

### 2.6 배포 전략

#### 2.6.1 환경 구성 요약

AWS Account(dev): 개발 환경

AWS Account(stage): 사전 검증 환경 (staging)

AWS Account(prod): 운영 환경 (production)

GCP: AI(GPU), ChromaDB 등 일부 연산용 처리

#### 2.6.2 배포 전략 상세

| 환경 | 목적 | 전략/특징 |
|------|------|------------|
| **dev** | 기능 개발 및 테스트 | 수시 배포 | 
| **stage** | 운영 전 검증 | Rolling Update 배포 | 
| **prod** | 운영 서비스 | Blue/Green 배포 | 

#### 2.6.3 전략 비교

항목 | Blue/Green 배포 | Rolling Update
-- | -- | --
방식 | 새 버전(그린)을 병렬로 배포 → 트래픽 전환 | 기존 인스턴스를 점진적으로 교체
무중단 배포 | O (트래픽 전환으로 가능) | O (단계적 교체로 가능)
배포 속도 | 빠름 (한 번에 전환) | 느림 (순차적 교체)
롤백 속도 | 빠름 (트래픽 다시 전환) | 느림 (인스턴스 재배포 필요)
자원 소모 | 높음 (기존 + 신규 인프라 동시에 필요) | 적음 (기존 자원 재활용)
리스크 분산 | 낮음 (버전 간 명확 구분) | 높음 (혼합 상태 존재)
적합 상황 | 트래픽 많고 오류 감지 즉시 롤백이 중요한 경우 | 자원이 제한되거나 변경이 적은 경우


### 2.7 롤백 전략

## 3. 로깅 및 모니터링 설계

### 3.1 모니터링 구성 요소 정리

요소 | 도구 | 설명
-- | -- | --
쿠버네티스 리소스 | Prometheus | 파드, 컨테이너, 네임스페이스 리소스, 메트릭 수집
AWS 자원 (EC2, RDS 등) | CloudWatch | 인프라 상태, 네트워크, 로드밸런서 등 모니터링
로그 | 🔹 Loki + FluentBit🔹 CloudWatch Logs | 어플리케이션/시스템 로그 집계 (선택적으로 구성)
분산 트레이싱 | Jaeger | 요청 흐름 추적 및 트랜잭션 성능 분석
알림 | 🔹 AlertManager🔹 CloudWatch Alarm | Prometheus/CloudWatch 기반 경보 전송
시각화 | Grafana | Prometheus, Loki, Jaeger, CloudWatch 등 시각화 가능


### 3.2 모니터링 도구별 선택 이유

도구 | 선택 이유
-- | --
Prometheus | - Kubernetes 네이티브 메트릭 수집 도구로, Pod, Node, Namespace 단위 리소스 모니터링에 최적화됨- Pull 방식으로 메트릭 수집 → 안정적이고 유연한 수집 방식- 다양한 Exporter 지원 (node, kube-state, custom 등)
CloudWatch | - AWS 리소스(EC2, RDS, ALB 등)의 상태, 사용량, 네트워크 트래픽 등을 모니터링하기 위한 AWS 기본 도구- 자동화된 지표 수집, 알람 설정, 로그 수집 기능이 내장되어 있음- AWS 서비스 간 통합이 뛰어나고 운영비용 예측이 쉬움
Loki + FluentBit | - 경량 로그 수집기(FluentBit)를 통해 Loki로 로그 전송 가능- 구조화되지 않은 로그도 키워드 기반으로 검색 가능- Prometheus처럼 라벨 기반의 로그 조회 가능 (시계열 로그 분석에 유리)- Grafana와의 통합으로 통합 모니터링 대시보드 구성 가능
CloudWatch Logs | - AWS에서 실행되는 애플리케이션의 로그를 서버리스로 저장 및 조회 가능- IAM, Lambda 등과 통합되어 AWS 환경에서 운영 시 자연스러운 선택지
Jaeger | - 분산 시스템의 트랜잭션 흐름을 시각적으로 추적 가능- 서비스 간 호출 시간, 지연 구간 파악에 유리- 마이크로서비스 아키텍처의 성능 병목 분석에 최적화
AlertManager | - Prometheus와 함께 사용되는 경고 시스템- 다양한 알림 채널(Slack, Email 등)과 연동 가능- 경보 규칙을 코드 기반으로 선언적 관리 가능
CloudWatch Alarm | - CloudWatch 메트릭 기반 알람 설정 가능- EC2, RDS 등의 상태 이상 감지 및 자동화 대응(예: Auto Scaling) 가능
Grafana | - Prometheus, Loki, CloudWatch, Jaeger 등 다양한 소스 시각화 지원- 커스터마이징 가능한 대시보드 제공- 통합된 모니터링 환경 구성에 가장 많이 사용되는 시각화 툴

### 3.3 기타사항

질문 | 답변
-- | --
Prometheus를 Shared에만 두면 안 되는 이유는? | Pull 방식이라 EKS 내 Pod에 접근 불가
해결 방법은? | 각 클러스터 내부에 Prometheus 설치 후, Federation으로 Shared에서 읽기
구현 시 도구 | Helm + Prometheus chart, ServiceMonitor(CRD) 활용
최종 구조 | 각 환경 → 로컬 Prometheus → Shared Prometheus (Federated) → Grafana

## 스크립트 예시


## 예상 비용

항목 | 구성 | 가정 조건
-- | -- | --
EKS 노드 | EC2 m5.large (2vCPU, 8GiB) | Stage/Prod 각각 3노드
EC2 (Dev) | t3.medium (2vCPU, 4GiB) | 1대 상시
RDS (MySQL) | db.m5.large + 1 Read Replica | Multi-AZ 적용
S3 | 10GB 사용 | 요청 수 무시
CloudFront | 5GB 전송 | 소량 콘텐츠
Prometheus/Grafana | t3.medium + EBS 30GB | 1대 (Shared)
GCP VM (GPU) | n1-standard-4 + T4 | 4시간/일 × 15일
ChromaDB | t3.medium | 상시 실행
트래픽 | 소규모 트래픽 (WAF, NAT 등 저비용 추정) |  
총 기간 | 15일간 사용 |  

구분 | 비용(USD)
-- | --
EC2 / EKS | $309
RDS (MySQL) | $148
S3 / CloudFront / NAT | $38
GCP | $60
예상 합계 (15일) | 💵 약 $555 ~ 600








