## 🧱 시스템 구조 다이어그램

<img width="717" alt="스크린샷 2025-04-29 오후 5 35 52" src="https://github.com/user-attachments/assets/001c8d5f-fbf2-442f-b7f0-ff4d89dd35c0" />

## ci/cd 파이프라인

<img width="263" alt="스크린샷 2025-04-29 오후 5 33 35" src="https://github.com/user-attachments/assets/e3d90aff-c28d-4d1b-aa39-dcbfa0a177bb" />

## 모니터링 파이프라인

<img width="304" alt="스크린샷 2025-05-01 오후 2 59 02" src="https://github.com/user-attachments/assets/84496d52-6ee7-49e4-87f6-be52be72152f" />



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
데이터베이스 (Mysql) | ✅ | 데이터 저장소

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

- 10.0.0.0/16 : VPC 전체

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

#### 4.4 부하 테스트 전략

- 주요 지표

항목 | 의미 | 목표
-- | -- | --
응답 시간(Response Time) | 요청 → 응답까지 걸린 시간 | 빠를수록 좋음 (예: 95% 요청이 200ms 이내)
TPS/QPS (Transaction/Query per Second) | 초당 처리 가능한 요청 수 | 목표 수치 이상 유지
에러율(Error Rate) | 요청 중 실패한 비율 | 거의 0%에 가까워야 함
CPU/Memory 사용률 | 서버 자원 소모율 | CPU 70% 이내, 메모리 여유 확보
DB 커넥션 수 | DB 연결 수, 과부하 여부 | 연결 수 급증시 튜닝 필요

- 테스트 툴 비교

툴 | 특징 | 장점 | 단점 | 추천 상황
-- | -- | -- | -- | --
k6 | Go 언어로 만들어진 현대적 CLI 부하 테스트 도구 (스크립트는 JS) | - 사용법 직관적- 코드 관리 쉬움- Prometheus, Grafana 연동 굿 | - UI 없음 (CLI 위주)- 아주 복잡한 워크플로우 설계는 제한적 | 빠른 부하 테스트Cloud 모니터링 연동
Locust | Python 기반 부하 테스트 프레임워크 | - Python 스크립트 기반- 시나리오 커스터마이징 용이 | - 대규모 동접 시 스케일링 고려 필요 | 정교한 사용자 행동 시뮬레이션 필요할 때
JMeter | Java 기반 GUI 부하테스트 툴 (전통적인 방식) | - 복잡한 테스트 시나리오 설계 가능- GUI 지원 | - 사용법 다소 복잡- 리소스 많이 먹음 | 대규모 복합 트랜잭션 시뮬레이션
Artillery | Node.js 기반 경량 부하테스트 툴 | - 설치 가볍고 빠름- 간단한 설정 | - 복잡한 로직 설계 한계 있음 | 빠른 단순 API 부하 테스트

- **JMeter** 선정 이유

풍부한 기능의 오픈소스 성능 테스트 도구
Apache JMeter는 HTTP, WebSocket, JDBC, FTP, SOAP/REST API 등 다양한 프로토콜을 지원하는 오픈소스 도구로, 다양한 형태의 서비스 성능 테스트에 활용할 수 있습니다.

실시간 결과 수집, 그래프 분석, 결과 파일 저장 및 커스터마이징된 리포트 생성 기능을 제공합니다.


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

#### 5.1.1 Blue-Green Deployment 전략 적용

- 목적: 무중단 배포(Zero Downtime) 및 빠른 롤백 가능성 확보

- 방식:

기존 버전은 Blue Group에 운영 중

신규 버전은 Green Group에 배포하여 검증 후 트래픽 전환

문제가 발생하면 즉시 Blue로 복구

#### 5.1.2 배포 절차

1. 코드 머지 및 빌드 완료 (CI)
2. Docker Image 빌드 및 레지스트리에 푸시
3. Green Group 인스턴스에 신규 버전 배포
4. VPN을 통한 내부 테스트 및 사전 검증
5. Load Balancer 트래픽을 Green Group으로 전환
6. 실시간 모니터링 및 Health Check
7. 문제 발생 시 Blue Group으로 즉시 롤백
8. 문제 없으면 배포 완료 후 24시간 모니터링

#### 5.2 정량적 근거

- 추후 측정후 추가 예정

#### 5.3 ci/cd 흐름도

[Developer] 
   ↓ Push
[GitHub]
   ↓ Webhook
[CI Pipeline]
   ├─ 코드 빌드
   ├─ 테스트 실행
   ├─ Docker Build
   └─ Docker Image Push (GCR)
   
   ↓

[CD Pipeline]
   ├─ Green Group 신규 배포
   ├─ Pre-Deployment 테스트
   ├─ Health Check
   ├─ LoadBalancer 트래픽 전환
   └─ 모니터링 및 롤백 준비

   ↓

[Production 서비스 운영]

### 6. 도커 도입 시 고려 사항

- 컨테이너 자원 제한 필요 (CPU/Memory 제한 설정 예정)
- DB 볼륨은 로컬 또는 클라우드 스토리지에 연결 (데이터 유실 방지)

## ⚙️ 기술 스택 정리

카테고리 | 사용 기술
-- | --
클라우드 플랫폼 | GCP (Google Cloud Platform)
컨테이너화 | Docker
CI/CD | GitHub Actions
도메인 관리 | AWS Route53
로드 밸런서 | GCP HTTP(S) Load Balancer
데이터베이스 | Cloud SQL (mysql)
모니터링 | Prometheus, Cloud Logging
VPN | OpenVPN
보안 | Cloud Armor, NAT Gateway, IAM
메시지 알림 | Slack Webhook
코드 저장소 | GitHub

## 스크립트 예제

### 1. Dockerfile (프론트엔드)

```yml
# frontend/Dockerfile
FROM node:18

# 앱 디렉토리 생성
WORKDIR /app

# 의존성 설치
COPY package.json package-lock.json ./
RUN npm install

# 소스 복사
COPY . .

# 빌드
RUN npm run build

# serve 패키지로 정적 파일 서비스
RUN npm install -g serve

# 앱 실행
CMD ["serve", "-s", "build", "-l", "3000"]
```

### 2. Dockerfile (백엔드)

```yml
# backend/Dockerfile
FROM openjdk:21-jdk-slim

# JAR 파일 복사
ARG JAR_FILE=build/libs/*.jar
COPY ${JAR_FILE} app.jar

# 포트 노출
EXPOSE 8080

# 실행
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 3. Dockerfile (AI)

```yml
# ai/Dockerfile
FROM python:3.10-slim

# 작업 디렉토리 설정
WORKDIR /app

# 필요한 파일 복사
COPY requirements.txt .

# 라이브러리 설치
RUN pip install --no-cache-dir -r requirements.txt

# 소스 복사
COPY . .

# 포트 노출
EXPOSE 8000

# 실행
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

```
### 4. docker-compose.dev.yml
```yml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "${FRONTEND_PORT}:${FRONTEND_PORT}"
    environment:
      - NODE_ENV=development
    volumes:
      - ./frontend:/app
    command: npm start
    depends_on:
      - backend
      - ai
    networks:
      - app-network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "${BACKEND_PORT}:${BACKEND_PORT}"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
    volumes:
      - ./backend:/app
    networks:
      - app-network
    depends_on:
      - ai

  ai:
    build:
      context: ./ai
      dockerfile: Dockerfile
    ports:
      - "${AI_PORT}:${AI_PORT}"
    environment:
      - ENV=development
    volumes:
      - ./ai:/app
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

```

### 5. docker-compose.prod.yml
``` yml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "${FRONTEND_PORT}:${FRONTEND_PORT}"
    environment:
      - NODE_ENV=production
    command: serve -s build -l ${FRONTEND_PORT}
    depends_on:
      - backend
      - ai
    networks:
      - app-network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "${BACKEND_PORT}:${BACKEND_PORT}"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
    networks:
      - app-network
    depends_on:
      - ai

  ai:
    build:
      context: ./ai
      dockerfile: Dockerfile
    ports:
      - "${AI_PORT}:${AI_PORT}"
    environment:
      - ENV=production
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

```
## 환경변수 설계

### .env.dev (예시)

``` yml
# 공통 포트
FRONTEND_PORT=3000
BACKEND_PORT=8080
AI_PORT=8000

# Frontend
REACT_APP_BACKEND_URL=http://localhost:8080
REACT_APP_AI_URL=http://localhost:8000
REACT_APP_MODE=development

# Backend
SPRING_PROFILES_ACTIVE=dev
SERVER_PORT=8080
FRONTEND_URL=http://localhost:3000
AI_SERVICE_URL=http://ai:8000
DB_URL=jdbc:postgresql://localhost:5432/devdb
DB_USERNAME=devuser
DB_PASSWORD=devpassword

# AI
ENV=development
SERVER_PORT=8000
BACKEND_URL=http://backend:8080
MODEL_PATH=./models/dev_model.pkl
```

### .env.prod (예시)

``` yml
# 공통 포트
FRONTEND_PORT=80
BACKEND_PORT=8080
AI_PORT=8000

# Frontend
REACT_APP_BACKEND_URL=https://api.yourdomain.com
REACT_APP_AI_URL=https://ai.yourdomain.com
REACT_APP_MODE=production

# Backend
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=8080
FRONTEND_URL=https://yourdomain.com
AI_SERVICE_URL=http://ai:8000
DB_URL=jdbc:postgresql://cloudsql.internal:5432/proddb
DB_USERNAME=produser
DB_PASSWORD=prodpassword

# AI
ENV=production
SERVER_PORT=8000
BACKEND_URL=http://backend:8080
MODEL_PATH=./models/prod_model.pkl
```

## 비용 예측(10일 / 하루 6시간 기준)

항목 | 수량 | 사양 | 단가 (USD) | 사용량 | 예산
-- | -- | -- | -- | -- | --
PROD VM (e2-standard-4) | 2대 | 4vCPU, 16GB | ~$0.134/hr | 6hr x 10d x 2대 | $16.08
DEV VM (e2-medium) | 1대 | 2vCPU, 4GB | ~$0.038/hr | 6hr x 10d | $2.28
GPU VM (n1-standard-4 + T4) | 1대 | + NVIDIA T4 | ~$0.615/hr | 3hr | $1.85
Cloud SQL (PostgreSQL) | 1대 | db-f1-micro | ~$0.02/hr | 6hr x 10d | $1.20
Load Balancer (HTTP+Internal) | 2개 | 요청 단위 | 평균 | 소규모 트래픽 | $3
Cloud NAT | 1개 | NAT Gateway | 트래픽 기준 | 10일 소규모 | $2
Cloud Armor | 1개 | 기본 정책 1개 | ~$0.005/hr | 240hr | $1.2
OpenVPN (e2-micro) | 1대 | 최소 사양 | ~$0.01/hr | 6hr x 10d | $0.6
Prometheus (모니터링) | 1대 | e2-small | ~$0.023/hr | 6hr x 10d | $1.38
Cloud Storage + CDN | - | 정적 자산 5GB | 소규모 | 10일 기준 | $0.5
Route53 도메인 | 1개 | AWS | 고정 | 10일 환산 | $0.5


✅ 총 예상 비용: 약 $30 ~ $35 정도


