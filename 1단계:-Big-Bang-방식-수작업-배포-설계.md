
## 1. 개요 및 배포 전략

### 1.1 배포 전략 정의

> **Big Bang 방식 수작업 배포**란, 서비스의 모든 구성 요소를 한 번에 일괄적으로 수동으로 배포하는 방식을 의미한다.
> 개발자가 직접 서버에 접속하여 애플리케이션을 빌드하고, 실행 파일을 복사해 서비스를 재시작하는 형태로,
> **자동화된 배포 도구나 파이프라인 없이 전체를 한 번에 교체**하는 점에서 Big Bang 특성을,
> **명령어 실행과 배포 절차를 사람이 직접 수행한다는 점에서 수작업 특성**을 가진다.

### 1.2 도입 배경

1. **서비스 초기 구조와 기능 범위**

* mvp 단계에서의 서비스는 **카페인 섭취 관리 및 리포트 기능** 중심으로, 사용자 흐름이 단순하고 리소스 소모가 크지 않음
* 사용자 수도 초기에는 제한적이며, 내부 테스트 또는 소규모 공개 수준이므로 **빠른 개발-배포-피드백 반복**이 더 중요한 시점 

2. **배포 전략 측면**

* **'코드 빌드 -> 파일 전송 -> 서비스 재시작'** 과 같은 단순하고 반복적이지 않은 배포 절차
* 기능이 완성되는 대로 즉시 반영 가능해야 하며, 자동화보다 사람이 직접 절차를 이해하고 통제하는 것이 유리함
* 초기에는 사용자 수가 적기에, 과도한 자동화보다 명확하고 예측 가능한 배포 흐름 확보가 더 효과적임

3. **운영 측면**

* 서비스의 기능 복잡도와 트래픽 수준이 낮아, 리소스 분산이나 오토스케일링, 부하 분산 구성은 오히려 운영 과잉이 될 수 있음
* 단일 인스턴스를 기반으로 구성함으로써 개발/배포 속도를 높이고, 디버깅및 유지보수의 복잡도를 낮추려고 함

### 1.3 GCP 채택 배경

1. **비용 부담 저하**

* GCP는 **신규 사용자에게 $300 크레딧**을 제공하며, Compute Engine, DNS, Logging 등 대부분의 기본 리소스를 크레딧 내에서 운영 가능함

2. **HTTPS 구성의 단순성과 직관성**

* GCP는 **DNS 연결 → Load Balancer 설정 → SSL 인증서 자동 발급** 과정을 하나의 콘솔 UI 내에서 간결하게 처리할 수 있음

3. **Cloud Logging 을 통한 Slack 알림 연동**

* GCP의 Cloud Logging은 서버에서 출력되는 로그를 자동으로 수집하고, 조건에 따라 Slack으로 실시간 알림을 전송할 수 있음
별도의 외부 도구 없이 **GCP 콘솔 안에서 로그 수집과 Slack 연동까지 처리 가능**

4. **IAM(권한 설정) 구성의 간결함**

* GCP는 **프로젝트 단위**로 역할을 부여하는 RBAC 기반 IAM 구조를 제공하며, **직관적이고 단순한 설정 과정**을 가지고 있음
직접 배포나 로그 확인을 하는 일이 많기에, 복잡한 권한 정책보다 단순한 권한 부여가 효율적임

## 2. 시스템 구성도

### 2.1 수작업 배포 아키텍처 다이어그램

<img width="713" alt="스크린샷 2025-04-22 오후 9 04 34" src="https://github.com/user-attachments/assets/b706329a-cf26-4032-8a9a-fc38b0a391e2" />

### 2.2 서버 내부 구성도

<img width="447" alt="image" src="https://github.com/user-attachments/assets/fa854ebd-8ff2-45fe-8389-e636a788ebc4" />

### 2.3 GCP VM 통합 서버 스펙 (백엔드 + 프론트 + AI + DB)

항목 | 추천 사양
-- | --
머신 타입 | e2-standard-4 (vCPU 4, RAM 16GB)
운영체제 | Ubuntu 22.04 LTS
디스크 | 100GB Balanced Persistent Disk (SSD)
외부 IP | 고정 IP(Static IP) 할당
방화벽 | 80/443 (웹), 22 (SSH), DB 포트는 내부만 허용


####  2.3.1 왜 이 구성이 좋은가요?

- e2-standard-4 :

 비용 효율적인 VM 타입 중 하나 
 vCPU 4개 / RAM 16GB로 Spring Boot + Nginx/React + MySQL 등 동시 구동 가능

- 100GB SSD :

OS + 프로젝트 빌드 파일 + 로그 + DB 데이터까지 충분히 저장 가능
- 고정 IP :

 프론트/백엔드 접속을 위한 도메인 연결에 필수
- 방화벽 제한 :

DB 포트(예: 3306)는 외부에서 막고 내부 요청만 허용하면 보안 강화

#### 2.3.2 비용

항목 | 월 예상 비용
-- | --
VM (e2-standard-4) | 약 50~70 USD/월
디스크 | 약 8~12 USD/월
고정 IP | 약 3 USD/월 (할당만 하고 사용 안 하면 더 나감)
합계 | 약 60~85 USD/월 수준


### 2.4 GCP GPU 인스턴스 스펙

항목 | 추천 사양
-- | --
머신 타입 | n1-standard-4 (vCPU 4, RAM 15GB)
GPU | NVIDIA T4 1개
운영체제 | Ubuntu 22.04 LTS
디스크 | 100GB Balanced Persistent Disk (SSD)
외부 IP | 없음 (내부 통신 전용, Compute Engine만 접근)
방화벽 | Compute Engine → GPU 포트만 허용 (예: 5000)

#### 2.4.1 왜 이 구성이 좋은가요?

- NVIDIA T4 GPU:

추론(inference)용으로 적합, 비용 대비 성능 우수
TensorRT 최적화나 PyTorch, TensorFlow 모두 지원

- n1-standard-4:

T4 GPU 1개를 붙이기에 적절한 머신 타입 (권장 vCPU ≥ 4)

- 내부 통신 전용 구성:

외부 노출 없이 Compute Engine 백엔드에서만 접근 가능
보안 강화 + 외부 IP 비용 절약

#### 2.4.2 비용


항목 | 월 예상 비용 (서울 리전 기준, On-Demand 기준)
-- | --
GPU (T4 1개) | 약 45~60 USD/월 (24시간 사용 기준)
n1-standard-4 | 약 110~120 USD/월
디스크 + 네트워크 | 약 10~20 USD/월
합계 | 약 170~200 USD/월

#### 2.4.3 서비스 도입 이유



## 3. 배포 절차 설명서

### 3.1 담당자 역할

| 역할 | 담당자 | sub | 설명 |
|------|--------|------|------|
| 인프라 구축 | jeff | dora | 서버 접속, 서비스 프로세스 제어 및 시스템 로그를 통해 인프라를 안정적으로 운영합니다. |
| 애플리케이션 배포 & 빌드 | dora | jeff | 애플리케이션 빌드 수행 및 배포 파일 전송, 배포 전후 기능 정상 여부를 검증합니다. |
| 오류 대응 & 모니터링 | jeff, dora | team Cafeboo |  배포 및 실행 중 발생하는 오류를 분석하고, Cloud Logging을 통해 시스템 상태를 지속적으로 모니터링합니다. |


### 3.2 예상 소요 시간 및 다운타임
| 항목 | 예상 소요 시간 | 다운타임 여부 |
|------|----------------|----------------|
| 코드 빌드 | 약 1~2분 | ❌ 없음 |
| 파일 전송 | 약 1분 | ❌ 없음 |
| 서비스 재시작 | 약 3~5초 | ✅ **잠깐의 중단 가능성** |
| 전체 배포 | 약 5분 내외 | ✅ 최대 수 초 이내 다운 가능성 있음 |

### 3.3 배포 시점 전략

현재 배포 방식은 서비스 재시작 과정에서 약 **3~5초의 짧은 중단(downtime)** 이 발생할 수 있으며, 전체 배포 시간은 약 5분 이내 <br>
이에 따라 사용자 서비스에 영향을 최소화하기 위해 다음과 같은 전략으로 배포를 진행함:

- **정기 배포 시간**  
  - 서비스 특성상 사용자는 주로 **출근 전, 점심 전, 오후 시간대** 에 집중적으로 활동하므로,  
    **00:30 ~ 06:00 사이 새벽 시간대**에 배포를 수행 
  - 특히 **평일 새벽 1시~5시**는 트래픽이 가장 낮은 시간대이며,  
    이 시간대를 기본 배포 창구로 설정하여 사용자 영향도를 최소화

- **긴급 배포 시 예외 처리**  
  - 긴급한 이슈 대응이 필요한 경우에는 예외적으로 임의 시간대에 배포가 진행될 수 있음 

- **무중단 배포 도입 계획**  
  - 추후에는 Blue-Green 배포 구조로 전환하여, 서비스 중단 없는 무중단 배포 환경을 구축할 예정임

### 3.4 구성 요소 설치 순서 및 역할

| 구성 요소   | 설치 위치         | 포트   | 설명                                      |
|-------------|-------------------|--------|-------------------------------------------|
| Nginx       | GCP VM            | 80/443 | 리버스 프록시 및 HTTPS 처리               |
| React 앱    | /var/www/frontend | -      | 정적 파일로 빌드하여 Nginx가 서빙         |
| 백엔드 서버 | /home/backend     | 8080   | API 서버(Spring Boot 또는 Node.js 등)     |
| AI 서버     | /home/ai-server   | 5000   | 모델 추론 서버 (FastAPI, Flask 등)        |
| MySQL       | 로컬 설치         | 3306   | 사용자 정보, 게시글 등 RDB 저장용         |





### 3.5 배포 절차 단계별 설명

#### GitHub 기반 배포 방식 (VM에서 직접 코드 가져오기)

- Termius에서 GCP VM에 SSH 접속
- 각 디렉토리에서 `git pull` 후 빌드/실행


✅ 프론트엔드 (React)

| 단계 | 설명 |
|------|------|
| 1 | GitHub에서 프론트 코드 `git pull` |
| 2 | `npm install` → `npm run build` |
| 3 | 정적 파일을 `/var/www/html/`로 복사 |
| 4 | Nginx가 80/443 포트로 정적 파일 서비스 |


✅ Spring Boot 백엔드

| 단계 | 설명 |
|------|------|
| 1 | GitHub에서 백엔드 코드 `git pull` |
| 2 | `./gradlew build` 명령어로 `.jar` 파일 생성 |
| 3 | `pkill -f 'java -jar'`로 기존 서버 종료 |
| 4 | `nohup java -jar build/libs/app.jar &` 로 백엔드 서버 실행 |
| 5 | `curl localhost:8080/health` 또는 로그 확인으로 정상 여부 확인 |


### 3.6 배포 스크립트 (최초)

#### 3.6.1 Front
```bash
#!/bin/bash

# 1. Node.js 설치 (버전 관리 도구 없이 직접 설치)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. Git 설치
sudo apt-get update
sudo apt-get install -y git

# 3. 프로젝트 클론
git clone https://github.com/100-hours-a-week/13-Cafeboo-FE
cd 13-Cafeboo-FE

# 4. 의존성 설치 및 빌드
npm install
npm run build

# 5. Nginx 설치 및 설정
sudo apt-get install -y nginx
sudo rm -rf /var/www/html/*
sudo cp -r build/* /var/www/html/

# 6. 방화벽 허용 & 서버 시작
sudo ufw allow 'Nginx Full'
sudo systemctl restart nginx
```

#### 3.6.2 Back
```bash
#!/bin/bash

# 1. Java 17 설치
sudo apt update
sudo apt install -y openjdk-17-jdk

# 2. Git 설치
sudo apt install -y git

# 3. Gradle 설치 (필요시)
sudo apt install -y gradle

# 4. 프로젝트 클론
git clone https://github.com/100-hours-a-week/13-Cafeboo-BE
cd 13-Cafeboo-BE

# 5. 빌드
./gradlew build

# 6. 앱 실행
nohup java -jar build/libs/*.jar > app.log 2>&1 &
```

#### 3.6.3 AI
```bash
#!/bin/bash

# 1. Python 설치
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git

# 2. 프로젝트 클론
git clone https://github.com/100-hours-a-week/13-Cafeboo-AI
cd 13-Cafeboo-AI

# 3. 가상환경 세팅
python3 -m venv venv
source venv/bin/activate

# 4. 의존성 설치
pip install -r requirements.txt

# 5. 실행
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > app.log 2>&1 &
```

#### 3.6.4 DB
```bash
#!/bin/bash

# 1. MySQL 서버 설치
sudo apt update
sudo apt install -y mysql-server

# 2. MySQL 서비스 시작 및 자동 실행 설정
sudo systemctl enable mysql
sudo systemctl start mysql

# 3. DB 및 사용자 생성 (비밀번호 포함)
sudo mysql <<EOF
CREATE DATABASE cafeboo_db;
CREATE USER 'cafeboo'@'localhost' IDENTIFIED BY 'cafeboo_pass';
GRANT ALL PRIVILEGES ON cafeboo_db.* TO 'cafeboo'@'localhost';
FLUSH PRIVILEGES;
EOF
```

### 3.7 배포 스크립트 (배포)

#### 3.7.1 Front
```bash
#!/bin/bash

# 1. 서버 접속
ssh USER@REACT_SERVER_IP

# 2. 프로젝트 디렉토리로 이동
cd /home/USER/13-Cafeboo-FE

# 3. 기존 배포 파일 백업
sudo mkdir -p /var/www/html_backup
sudo cp -r /var/www/html /var/www/html_backup/html_$(date +%F-%T)

# 4. Git 최신 코드 가져오기
git pull origin main

# 5. 의존성 설치
npm install

# 6. 빌드
npm run build

# 7. 빌드된 파일을 Nginx 또는 Apache의 루트 디렉토리로 복사
cp -r build/* /var/www/html/

# 8. 웹 서버 재시작
sudo systemctl restart nginx
```

#### 3.7.2 Back
```bash
#!/bin/bash

# 1. 서버 접속
ssh USER@SPRING_SERVER_IP

# 2. 프로젝트 디렉토리로 이동
cd /home/USER/13-Cafeboo-BE

# 3. 기존 JAR 백업
mkdir -p backup
cp build/libs/*.jar backup/cafeboo-backend_$(date +%F-%T).jar

# 4. Git 최신 코드 가져오기
git pull origin main

# 5. 빌드
./gradlew build

# 6. 실행 중인 애플리케이션 종료
pkill -f 'java -jar'

# 7. 새로운 JAR 파일 실행
nohup java -jar build/libs/cafeboo-backend-0.0.1-SNAPSHOT.jar > app.log 2>&1 &
```

#### 3.7.3 AI
```bash
#!/bin/bash

# 1. 서버 접속
ssh USER@FASTAPI_SERVER_IP

# 2. 프로젝트 디렉토리로 이동
cd /home/USER/13-Cafeboo-AI

# 3. 기존 코드 백업
mkdir -p backups
cp -r . backups/backup_$(date +%F-%T)

# 4. Git 최신 코드 가져오기
git pull origin main

# 5. 가상 환경 활성화
source venv/bin/activate

# 6. 의존성 설치
pip install -r requirements.txt

# 7. 실행 중인 애플리케이션 종료
pkill -f 'uvicorn'

# 8. FastAPI 애플리케이션 실행
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > app.log 2>&1 &
```

#### 3.7.4 DB
```bash
#!/bin/bash

# 1. 서버 접속 (설명용, 스크립트 안에서는 생략)
# ssh USER@MYSQL_SERVER_IP

# 2. MySQL 서비스 상태 확인
sudo systemctl status mysql

# 3. 데이터베이스 백업
# -u: 사용자명
# -p: 비밀번호 입력 (스크립트 안에서는 환경변수나 expect로 처리 가능)
# --databases: 특정 DB만 덤프
mysqldump -u cafeboo -pYOUR_PASSWORD cafeboo_db > backup_$(date +%F).sql

# 4. MySQL 서비스 재시작
sudo systemctl restart mysql
```

### 3.8 수동 롤백

| 서버 유형 | 복원 방식 | 롤백 대상 경로 예시 | 주의 사항 |
|-----------|-----------|---------------------|------------|
| **React (Frontend)** | 정적 파일 복사 | `/var/www/html_backup/html_YYYY-MM-DD-HH:MM:SS/` → `/var/www/html/` | Nginx 재시작 필수 |
| **Spring Boot (Backend)** | 이전 JAR 교체 실행 | `/home/USER/13-Cafeboo-BE/backup/cafeboo-backend_*.jar` | `nohup`으로 백그라운드 실행 후 로그 확인 필요 |
| **FastAPI (AI Server)** | 전체 프로젝트 디렉토리 복사 | `/home/USER/13-Cafeboo-AI/backups/backup_YYYY-MM-DD-HH:MM:SS/` → 현재 프로젝트 디렉토리 | 현재 디렉토리 완전 삭제 후 복사, `venv` 주의 |
| **MySQL (DB)** | SQL 덤프 파일 복원 | `~/db_backups/cafeboo_db_YYYY-MM-DD-HH:MM:SS.sql` | 기존 데이터 덮어씀, `root` 비밀번호 필요 |


#### 3.8.1 Front

```bash
#!/bin/bash

# 1. 이전 빌드 백업 디렉토리 선택
ROLLBACK_DIR="/var/www/html_backup/html_2024-04-21-15:30:00"

# 2. 현재 빌드 파일 제거
sudo rm -rf /var/www/html/*

# 3. 이전 버전 복원
sudo cp -r $ROLLBACK_DIR/* /var/www/html/

# 4. Nginx 재시작
sudo systemctl restart nginx
```
#### 3.8.2 Back

```bash
#!/bin/bash

# 1. 실행 중인 앱 종료
pkill -f 'java -jar'

# 2. 롤백할 JAR 선택
cd /home/USER/13-Cafeboo-BE/backup
JAR_NAME="cafeboo-backend_2024-04-21-15:30:00.jar"

# 3. 복구 실행
nohup java -jar $JAR_NAME > rollback.log 2>&1 &
```
#### 3.8.3 AI

```bash
#!/bin/bash

# 1. 실행 중인 서버 종료
pkill -f 'uvicorn'

# 2. 롤백할 백업 디렉토리 선택
ROLLBACK_DIR="backups/backup_2024-04-21-15:30:00"

# 3. 현재 프로젝트 디렉토리 제거 (주의!)
rm -rf ./*

# 4. 백업 복원
cp -r $ROLLBACK_DIR/* .

# 5. 가상환경 활성화 및 재실행
source venv/bin/activate
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > rollback.log 2>&1 &
```
#### 3.8.4 DB

```bash
#!/bin/bash

# 1. 복원할 백업 파일 선택 (SQL 파일 기준)
ROLLBACK_FILE="~/db_backups/cafeboo_db_2024-04-21-15:30:00.sql"

# 2. 복원 실행
mysql -u cafeboo -pYOUR_PASSWORD cafeboo_db < $ROLLBACK_FILE

# 3. MySQL 재시작
sudo systemctl restart mysql
```
### 3.9 배포 체크리스트

단계 | 항목 | 설명 | 담당자
-- | -- | -- | --
1 | GitHub 코드 최신화 | 최신 커밋 기준으로 git pull 확인 | jeff
2 | 서버 접속 성공 | GCP VM에 SSH 접속 (Termius 등) | dora
3 | 로컬 빌드 완료 | ./gradlew build → .jar 생성 여부 확인 | jeff
4 | 환경 변수 확인 | .env, application.yml 등 설정 누락 확인 | dora
5 | 기존 서비스 중지 | pkill -f 'java -jar'로 백엔드 서버 중단 | dora
6 | 새 JAR 전송 또는 git pull | 빌드한 JAR 전송 또는 VM에서 pull | jeff
7 | 백엔드 서버 재시작 | nohup java -jar ... & 실행 | dora
8 | 로그 확인 | tail -f, curl /health로 정상 작동 확인 | jeff
9 | 포트 충돌 여부 체크 | lsof -i:8080 등으로 포트 사용 확인 | jeff
10 | Slack 알림 전송 | 배포 시작/완료 메시지 전송 | dora
11 | 최종 기능 테스트 | 프론트 및 주요 API 정상 작동 확인 | jeff, dora

</div></div>

## 4. QA 전략

### - 기능 회귀 테스트
- [ ] 기존 기능과 신규 기능이 함께 정상 작동하는지 검증
- [ ] 핵심 사용자 흐름 시나리오 기반 테스트 (예: 로그인 → 주요 기능 → 저장)

### - 통합 테스트
- [ ] 모듈 간 API 연동 정상 여부 확인
- [ ] DB, 외부 API 연동 및 데이터 흐름 확인

### - 성능 / 부하 테스트
- [ ] 최대 동시 사용자 10~20명 기준 응답 속도 확인
- [ ] 에러율, 타임아웃 등 확인

### - Smoke Test (배포 직후)
- [ ] 로그인, 메인 기능, 주요 버튼 클릭 정상 여부
- [ ] 404/500 에러 등 주요 에러 페이지 미노출 확인


## 5. 한계 분석

### 5.1 한계 분석

하지만 해당 방식은 서비스가 성장함에 따라 다음과 같은 기술적/운영적 한계를 드러냅니다

구분 | 한계점
-- | --
수동 개입 필요 | 서버 접속, 파일 전송, 서비스 재시작 등을 사람이 직접 수행해야 하므로 반복성 낮고 실수 가능성 존재
재현성 부족 | 동일 환경을 복제하기 어려워, 테스트/운영 환경 간의 불일치 가능성
스케일링 어려움 | 단일 VM 기준으로 배포되므로, 트래픽 증가 시 자동 확장 불가능
모니터링 한계 | Slack 연동 외 별도 메트릭, 로그 기반 장애 예측/대응 체계 미비
롤백 어려움 | 빌드 파일 하나만 존재하며, 특정 시점으로의 자동 롤백 기능 부재
배포 이력 관리 부재 | 어떤 시점에 어떤 버전이 배포되었는지 명확히 기록/추적하기 어려움
보안 노출 가능성 | SSH 비밀번호/키 관리, 환경 변수 설정이 명확한 정책 없이 운영될 경우 보안 리스크 증가

## 6. 모니터링 전략


항목 | Cloud Logging | Cloud Storage
-- | -- | --
목적 | 로그 수집, 실시간 분석, 모니터링 | 장기 저장, 백업, 규정 준수
검색 기능 | 쿼리로 실시간 검색 가능 | 없음 (파일 자체 보관)
보존 기간 | 기본 30일 (유료로 연장 가능) | 원하는 만큼 장기 보관 가능 (수년 이상도 OK)
형식 | 구조화된 로그 데이터 (JSON 등) | 자유로운 파일 형식 (CSV, JSON, 로그 원본 등)
비용 | 검색·조회·보관에 따라 요금 발생 | 저장 용량 기준 요금 (상대적으로 저렴)
사용 예시 | 실시간 에러 추적, 알림, 모니터링 대시보드 | 회계감사용 로그 백업, 법적 증빙 자료

### 6.1 사용 도구
항목 | 도구 | 비고
-- | -- | --
로그 수집 | Cloud Logging | GCP 서비스와 자연스럽게 연동
로그 보존 | Cloud Storage (옵션) | 장기 보존 시
실시간 모니터링 | Cloud Monitoring | Alert → Slack 연동
GPU 메트릭 | Cloud Monitoring (Ops Agent) | VM 인스턴스에 Ops Agent를 설치


