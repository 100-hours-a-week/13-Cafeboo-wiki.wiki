## 🧱 아키텍처 설계

<img width="467" height="579" alt="image" src="https://github.com/user-attachments/assets/a97129bf-742a-4236-a82a-4eb994dd546a" />

## ci/cd 파이프라인

<img width="253" height="313" alt="image" src="https://github.com/user-attachments/assets/9f30683e-097f-4e67-8b9a-7dd549229a65" />

## 모니터링 파이프라인
<img width="439" height="351" alt="image" src="https://github.com/user-attachments/assets/bcf4e418-4981-4fd5-be6a-c1fe3a578fa9" />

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

#### Application
- **Scouter Agent**  
  - 애플리케이션 성능 모니터링(APM) 데이터 수집
- **Node Exporter**  
  - 서버 리소스(CPU, Memory, Disk 등) 메트릭 수집
- **Promtail**  
  - 애플리케이션 및 시스템 로그 수집

#### Monitoring Instance
- **Scouter Collector**  
  - Scouter Agent에서 수집한 APM 데이터 집계
- **Prometheus**  
  - Node Exporter에서 수집한 서버 메트릭 저장 및 조회
- **Loki**  
  - Promtail에서 수집한 로그 저장 및 조회
- **Grafana**  
  - Scouter, Prometheus, Loki 데이터를 통합 시각화

#### VPN Instance
- **OpenVPN**  
  - 개발자가 내부망에 안전하게 접속 가능


#### 3.2 모니터링 흐름

**APM 데이터**: Scouter Agent → Scouter Collector → Grafana
2. **서버 메트릭**: Node Exporter → Prometheus → Grafana
3. **로그 데이터**: Promtail → Loki → Grafana
4. **접속 경로**: Developer → OpenVPN → 내부 모니터링 시스템 접근

### 3.3 모니터링 도구별 선택 이유

#### Scouter (Agent / Collector)
- 경량 APM(Application Performance Monitoring) 도구
- 애플리케이션 성능 지표(트랜잭션 처리 시간, SQL 실행, 호출 트레이스 등)를 상세하게 수집
- Agent 기반이라서 자바 애플리케이션에 쉽게 적용 가능
- Collector와 Grafana 연동을 통해 실시간 모니터링 지원

#### Node Exporter
- 서버 리소스(CPU, 메모리, 디스크, 네트워크) 상태를 Prometheus 포맷으로 제공
- Prometheus와 표준적으로 연동되는 Exporter로 안정성이 높음
- 인프라 레벨 모니터링에 필수적

#### Promtail
- Loki로 로그를 전달하는 로그 수집기
- 어플리케이션 및 시스템 로그를 tail 방식으로 수집
- 라벨(Label) 기반 메타데이터를 붙여 로그 검색 및 분석에 용이

#### Prometheus
- 시계열 기반의 메트릭 수집 및 저장
- Pull 방식으로 Exporter에서 직접 메트릭을 가져오기 때문에 안정적
- AlertManager 등과 연계하여 경보 체계 확장 가능
- Grafana와의 연동성이 뛰어나 시각화 용도로 최적화

#### Loki
- 로그 수집 및 저장 시스템
- Prometheus와 유사한 라벨 기반 쿼리 방식을 제공 → 메트릭과 로그의 상관관계 분석이 쉬움
- Elasticsearch 대비 경량 구조라서 운영 비용이 낮음

#### Grafana
- 통합 시각화 대시보드
- Prometheus, Loki, Scouter 등 다양한 데이터 소스를 하나의 화면에서 조회 가능
- 알림(Alert) 기능과 연계 가능, 사용자 맞춤형 대시보드 제공

#### OpenVPN
- 개발자가 안전하게 내부망에 접근할 수 있도록 지원
- VPN을 통한 접근 제어로 보안 강화
- 외부에서 모니터링 시스템에 직접 접근하는 것을 방지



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








