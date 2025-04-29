## 🧱 시스템 구조 다이어그램

<img width="596" alt="스크린샷 2025-04-28 오후 2 10 27" src="https://github.com/user-attachments/assets/12028a7b-4543-440a-8a62-6ab7a8a5baeb" />

### ci/cd 파이프라인


## 🐳 Docker 도입 전략 설명서

### 1. 도입 배경 및 목적

기존에는 개발 환경과 운영 환경의 차이로 인해, 다음과 같은 문제점이 반복적으로 발생했습니다.

- **"내 컴퓨터에선 되는데 서버에선 안 돼요"** 현상
- 신규 개발자가 프로젝트 실행을 위해 수많은 설치 및 세팅 과정을 거쳐야 함
- 배포 시 각종 의존성 충돌 및 환경 변수 누락으로 서비스 중단 경험 발생

이에 따라, 서비스 구성요소를 **Docker** 기반으로 컨테이너화하여 다음과 같은 문제를 해결하고자 하였습니다.

문제 | Docker 도입으로 인한 개선
-- | --
환경 불일치 | 컨테이너 내부에 통일된 실행 환경 구성
배포 시간 지연 | 이미지 기반 배포로 몇 초~몇 분 이내 재현 가능
복잡한 의존성 설치 | Dockerfile에 명시하여 자동화
테스트 환경 준비 번거로움 | docker-compose로 한 줄에 전체 시스템 실행 가능

### 2. 도입 범위 및 구조


구성 요소 | 도입 여부 | 컨테이너 역할
-- | -- | --
프론트엔드 (React + Nginx) | ✅ | 정적 자산 서빙
백엔드 (Spring Boot) | ✅ | REST API 제공
AI (FastAPI + AI 모델) | ✅ | 
데이터베이스 (Postgresql) | ✅ | 데이터 저장소

### 3. 기대 효과

개선 항목 | 수치 또는 정성적 근거
-- | --
신규 개발자 개발환경 세팅 시간 | 평균 1~2시간 → 10분 이내로 단축
배포 시간 | 기존 수작업 대비 약 60% 이상 감소
시스템 안정성 | 환경 변수 및 포트 누락 문제 해결
확장성 | 서비스별 스케일 아웃 설계 기반 마련

### 4. 관리 전략

#### 4.1 태깅(Tagging) 전략

항목 | 키 이름(Key) | 값(Value) 예시 | 설명
-- | -- | -- | --
환경(Environment) | env | dev, stage, prod | 개발, 스테이징, 운영 환경 구분
리소스 유형 | component, type | vm, db, container, loadbalancer | 리소스 성격
버전 관리 | version, release | v1.2.0, 20250428-1300 | 릴리즈 버전, 빌드 시간 등

#### 4.2 컨테이너 전략

항목 | 내용
-- | --
빌드 방법 | GitHub Actions로 CI 파이프라인 구성 → Dockerfile 기반 이미지 빌드
레지스트리 | GCP Artifact Registry (GAR)
이미지 관리 | 태그: service-name:env-yyyymmdd-hhmm (ex. backend:prod-20250428-1300)
베이스 이미지 | 경량화된 Ubuntu
스캐닝 | Container Vulnerability Scanning (GCP Security Scanner 사용)
배포 방식 | GCP Managed Instance Group 내 VM에 Docker 직접 실행
Blue/Green | PROD 환경은 Blue/Green 방식
로깅 | Container stdout/stderr를 Stackdriver (GCP Cloud Logging)로 수집

#### 4.3 리소스 전략

10.0.0.0/16 (VPC 전체)

- 10.0.1.0/24 : DEV - Public Subnet (LB)
- 10.0.2.0/24 : DEV - Private Subnet (BE)
- 10.0.3.0/24 : DEV - Private Subnet (AI)
- 10.0.4.0/24 : DEV - Private Subnet (DB)

- 10.0.10.0/24 : PROD Zone-A - Public Subnet (LB)
- 10.0.11.0/24 : PROD Zone-A - Private Subnet (BE)
- 10.0.12.0/24 : PROD Zone-A - Private Subnet (AI)
- 10.0.13.0/24 : PROD Zone-A - Private Subnet (DB)

- 10.0.20.0/24 : PROD Zone-B - Public Subnet (LB)
- 10.0.21.0/24 : PROD Zone-B - Private Subnet (BE)
- 10.0.22.0/24 : PROD Zone-B - Private Subnet (AI)
- 10.0.23.0/24 : PROD Zone-B - Private Subnet (DB)

- 10.0.100.0/24 : SHARED - Public Subnet (OpenVPN)
- 10.0.101.0/24 : SHARED - Private Subnet (Monitoring, AI GPU)

#### 4.4 테스트 전략

#### 4.5 롤백 전략

항목 | 내용
-- | --
App 배포 실패 시 | - MIG 기반으로 이전 정상 버전 인스턴스로 트래픽 전환 (Blue/Green 방식 활용)
DB 롤백 | - Cloud SQL Point-in-Time Recovery (PITR) 기능 활성화- 매일 Snapshot 백업 수행
인프라 롤백 | - Create Before Destroy 전략 사용
네트워크 장애 대응 | GCP Load Balancer 설정 백업
모니터링 경고 | - Prometheus + Alertmanager → Slack 알림 설정- 알람 발생 시 자동 스케일링/롤백 조건 트리거 가능

✅ 실제 롤백 시나리오 예시

Blue/Green 배포 후 장애 발생 시

1. 신규 버전 Blue Group에 트래픽을 일부 보내 테스트
2. 장애 감지 (에러율 증가, 500 응답 급증 등)
3. 바로 Green Group으로 트래픽 복귀
(Load Balancer에서 트래픽 다시 Green 쪽으로 라우팅)
4. 문제 원인 분석 → 수정 → 새 빌드 → 다시 배포 시도

### 5. 배포 설계과 변화

#### 5.1 배포 전략 및 절차

#### 5.2 정량적 근거

- 추후 측정후 추가 예정

#### 5.3 ci/cd 흐름도

슬랙 연동 방식

### 6. 도커 도입 시 고려 사항

- 컨테이너 자원 제한 필요 (CPU/Memory 제한 설정 예정)
- DB 볼륨은 로컬 또는 클라우드 스토리지에 연결 (데이터 유실 방지)

## ⚙️ 기술 명세 표

## 스크립트 예제

### 1. Dockerfile (프론트엔드)
### 2. Dockerfile (백엔드)
### 3. Dockerfile (AI)
### 4. Docker Compose 

## 환경변수 설계

## 비용 예측

