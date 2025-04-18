
## 📊 필요성 (Why)

### 🔹 평가자 관점
- 배포 자동화는 수작업 실수 방지 및 서비스의 일관성 있는 품질 확보에 기여합니다. 
- GitHub Actions + GCP VM을 활용하여 파일 기반 배포 파이프라인을 구축함으로써, CI 이후 단계를 자동화했습니다.
- 자동화된 배포 흐름을 통해 DevOps 마인드 및 배포 신뢰성 확보 가능  

### 🔹 실무 관점
- 커피챗은 지속적인 기능 업데이트와 배포가 필요한 서비스로, 자동 배포는 운영 안정성과 연결됨  
- 기존 .jar 수동 복사 방식은 비효율적이며 에러 유발 가능성 존재  
- GitHub Actions로 자동화하여 시간 단축 + 실수 방지 
- 단일 VM 구조에서 SSH 기반 배포는 구현이 간단하고 관리 용이


## ✏️ 브랜치 전략

<img width="672" alt="image" src="https://github.com/user-attachments/assets/398fc105-e0b0-4eb3-bb28-5b552c019c89" />

| 브랜치 이름     | 역할 설명                                           | 트리거 여부 | 수행 단계                             |
|----------------|------------------------------------------------------|-------------|----------------------------------------|
| feature/*      | 개별 기능 개발 브랜치                                | ❌          | 미실행                              |
| develop        | 기능 통합 및 1차 테스트 브랜치                        | ✅           | Lint Test                  |
| release        | 통합 테스트 및 버전 관리 브랜치                              |  ✅          | Unit Test, Integration Test                      |
| stage       | QA 브랜치                              | ❌           | STAGE 환경 CD 예정                     |
| main           | 운영 배포 브랜치                                      | ✅    | PROD 환경 CD     |
| hotfix/*       | 운영 중 긴급 수정 브랜치                              |   ❌        | Lint Test (`develop` 병합) |


## 🛠️ 설계 과제

### 1. CD 도구 선택 및 필요성

- **GitHub Actions** 선택  
  - GitHub와의 자연스러운 통합  
  - SSH, scp 등을 통해 간편하게 원격 배포 자동화 가능  
  - CI와 동일한 환경에서 무리 없이 연결 가능  


### 2. CD 파이프라인 설계

#### 2.1 CD 적용 범위 및 방식 결정


항목 | 내용
-- | --
적용 범위 | **운영 환경(prod)** 에만 적용
방식 | Continuous Delivery 방식 → main 브랜치에 push되면 자동으로 운영 서버에 배포됨
배포 전략 |  기존 프로세스 종료 후 새로운 .jar 실행 (Blue-Green 미적용)
롤백 전략 | 이전 .jar 자동 백업 + 스크립트로 복원 가능
헬스체크 | curl -f http://localhost:8080/health → HTTP 200 확인
모니터링 도구 | Google Cloud Logging 활용


→ 배포 전략 선택 이유: 단일 서버 구조에서 트래픽 분산이 불가능하므로 Blue-Green 구조는 적용 불가, 프로세스를 안전하게 종료하고 새로운 .jar를 실행하는 방식으로 안정적인 교체를 유도하는 방식이 현실적이며 관리가 용이함. 

→ 롤백 전략 선택 이유: 복잡한 오케스트레이션 시스템이 없는 상황에서, 가장 빠르고 안전하게 서비스를 복구할 수 있는 방식. 자동화보다는 명시적 제어가 가능한 수동 대응이 더 신뢰성 있음



#### 2.2 CD 파이프라인 흐름

<img width="648" alt="image" src="https://github.com/user-attachments/assets/bc6df4cf-9e0a-46f2-b28f-51cc66feb8f1" />

1. **Trigger**: main 브랜치에 push 발생

2. **CI 단계**: .jar 빌드 완료

3. **배포 전 작업**:

3.1. 백업

| 파트          | 백업 대상                                | 백업 방식                                            | 비고                                                             |
|---------------|-------------------------------------------|--------------------------------------------------------------|------------------------------------------------------------------|
| 백엔드 (Java) | 실행 중인 `.jar` 파일 (`app.jar`)        | `cp ~/app/app.jar ~/app/app-previous.jar`                    | 롤백 시: `java -jar app-previous.jar` 실행                      |
| 프론트엔드    | 정적 빌드 결과물 (`build/` 디렉토리)     | `cp -r ~/frontend/build ~/frontend/build_backup_$(date +%Y%m%d%H%M%S)` | React 기준, 오류 시 `build_backup` 디렉토리로 복구         |
| AI (FastAPI)  | 전체 서비스 디렉토리 (`main.py`, 모델 등) | `cp -r ~/ai ~/ai_backup_$(date +%Y%m%d%H%M%S)`                | 모델 포함 전체 복사, 롤백 시 디렉토리 복원 후 재시작 필요 |


- 실행 중인 프로세스 종료

4. **배포 단계**:

- GitHub Actions에서 .jar → GCP VM에 SCP 전송

- SSH 접속 → 실행 스크립트로 서비스 재시작

5. **검증 단계**:

- curl로 /health 호출 → HTTP 200 확인

- 성공 시: Slack 또는 Cloud Logging으로 성공 메시지

- 실패 시: 이전 버전 복원 후 재실행



---
### 3. 롤백 방식

배포 전 .jar 파일을 app-previous.jar로 자동 백업

``
pkill -f 'java -jar'
nohup java -jar app-previous.jar &
``

### 4. 모니터링 및 알림

#### 4.1 로그 수집 설정


항목 | 설정 내용
-- | --
대상 | GCP VM의 애플리케이션 로그, 시스템 로그
전송 방식 | journald 또는 stdout 로그 → Google Cloud Logging 수집
로그 라우팅 | VM 인스턴스 메타데이터 및 Cloud Ops Agent로 자동 설정

✅ GCP에선 Cloud Logging Agent 또는 Ops Agent를 설치하면 .jar로 실행된 Spring Boot 로그도 자동 수집



---

### 5. 설정 및 스크립트 명세

#### 🔸 워크플로우 파일 위치

.github/workflows/cd.yml

#### 🔸 상세 스크립트


### **Frontend** (React)
```yml
name: Deploy Frontend

# main 브랜치로 푸시 시 CD 실행
on:
  push:
    branches:
      - main
    paths:
      - 'frontend/**'

jobs:
  deploy-frontend:
    runs-on: ubuntu-latest

    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v3

      # 2. Node.js 설치
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      # 3. 의존성 설치
      - name: Install Dependencies
        working-directory: ./frontend
        run: npm install

      # 4. 프로젝트 빌드
      - name: Build Project
        working-directory: ./frontend
        run: npm run build

      # 5. 백업: 서버에 있는 기존 build 디렉토리 복사
      - name: Backup existing frontend build
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            timestamp=$(date +%Y%m%d%H%M%S)
            if [ -d ~/frontend/build ]; then
              cp -r ~/frontend/build ~/frontend/build_backup_$timestamp
              echo "✅ Backup complete: build_backup_$timestamp"
            fi

      # 6. 배포
      - name: Upload new frontend build
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "./frontend/build/**"
          target: "~/frontend/build"

      # 7. 서버 재시작
      - name: Restart Frontend on Server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            pm2 restart frontend || pm2 start npm --name "frontend" -- run start

      # 8. Health Check
      - name: Health Check
        id: health
        uses: appleboy/ssh-action@v1.0.0
        continue-on-error: true
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "🩺 Running health check..."
            for i in {1..5}; do
              curl -f http://localhost:3000 || sleep 3
            done

      # 9. 롤백 (헬스체크 실패 시 실행)
      - name: Rollback to previous build
        if: steps.health.outcome == 'failure'
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "❌ Health check failed. Rolling back..."
            latest_backup=$(ls -td ~/frontend/build_backup_* | head -n 1)
            if [ -d "$latest_backup" ]; then
              rm -rf ~/frontend/build
              cp -r "$latest_backup" ~/frontend/build
              pm2 restart frontend
              echo "✅ Rolled back to backup: $latest_backup"
            else
              echo "⚠️ No backup found. Rollback skipped."
            fi

      # 10. Slack Notification
      - name: Notify Slack
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": ":rocket: *Frontend 배포 결과: `${{ steps.health.outcome }}`*\n• Repo: ${{ github.repository }}\n• Branch: ${{ github.ref_name }}\n• Triggered by: ${{ github.actor }}\n• <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|Workflow Link>"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### **Backend** (Spring Boot)

```yml
name: Deploy Backend

# main 브랜치로 푸시 시 CD 실행
on:
  push:
    branches:
      - main
    paths:
      - 'backend/**'

jobs:
  deploy-backend:
    runs-on: ubuntu-latest

    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v3

      # 2. JDK 다운로드
      - name: Set up JDK 21
        uses: actions/setup-java@v3
        with:
          java-version: '21'
          distribution: 'temurin'

      # 3. Gradle 빌드
      - name: Build with Gradle
        working-directory: ./backend
        run: ./gradlew clean build -x test

      # 4. 기존 JAR 백업
      - name: Backup existing JAR on server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            mkdir -p ~/backend/backups
            if ls ~/backend/*.jar 1> /dev/null 2>&1; then
              timestamp=$(date +%Y%m%d%H%M%S)
              cp ~/backend/*.jar ~/backend/backups/app_$timestamp.jar
              echo "✅ JAR backed up to app_$timestamp.jar"
            fi

      # 5. 배포
      - name: Upload JAR to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "./backend/build/libs/*.jar"
          target: "~/backend/"

      # 6. 서버 재시작
      - name: Restart Backend on Server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            pkill -f 'java -jar' || true
            nohup java -jar ~/backend/*.jar > ~/backend/log.txt 2>&1 &

      # 7. Health Check
      - name: Health Check
        id: health
        uses: appleboy/ssh-action@v1.0.0
        continue-on-error: true
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "🩺 Running health check..."
            for i in {1..5}; do
              curl -f http://localhost:8080/actuator/health && exit 0 || sleep 3
            done
            exit 1

      # 8. 롤백 (헬스체크 실패 시 실행)
      - name: Rollback to previous JAR
        if: steps.health.outcome == 'failure'
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "❌ Health check failed. Rolling back..."
            latest_backup=$(ls -t ~/backend/backups/app_*.jar | head -n 1)
            if [ -f "$latest_backup" ]; then
              rm -f ~/backend/*.jar
              cp "$latest_backup" ~/backend/app.jar
              pkill -f 'java -jar' || true
              nohup java -jar ~/backend/app.jar > ~/backend/log.txt 2>&1 &
              echo "✅ Rolled back to $latest_backup"
            else
              echo "⚠️ No backup found. Rollback skipped."
            fi

      # 9. Slack 알림
      - name: Notify Slack
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": ":gear: *Backend 배포 결과: `${{ steps.health.outcome }}`*\n• Repo: ${{ github.repository }}\n• Branch: ${{ github.ref_name }}\n• Triggered by: ${{ github.actor }}\n• <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|Workflow Link>"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```
### **AI**

```yml
name: Deploy AI Server

# main 브랜치로 푸시 시 CD 실행
on:
  push:
    branches:
      - main
    paths:
      - 'ai-server/**'

jobs:
  deploy-ai:
    runs-on: ubuntu-latest

    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v3

      # 2. 기존 코드 디렉토리 백업
      - name: Backup existing AI server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            timestamp=$(date +%Y%m%d%H%M%S)
            if [ -d ~/ai-server ]; then
              cp -r ~/ai-server ~/ai-server_backup_$timestamp
              echo "✅ Backup complete: ai-server_backup_$timestamp"
            fi

      # 3. 배포
      - name: Upload Code to GCP VM
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "./ai-server/**"
          target: "~/ai-server/"

      # 4. 서버 재시작
      - name: Restart AI Server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            cd ~/ai-server
            python3 -m venv venv
            source venv/bin/activate
            pip install -r requirements.txt
            pkill -f app.py || true
            nohup python3 app.py > log.txt 2>&1 &

      # 5. Health Check
      - name: Health Check
        id: health
        uses: appleboy/ssh-action@v1.0.0
        continue-on-error: true
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "🩺 Running health check..."
            for i in {1..5}; do
              curl -f http://localhost:8000/health && exit 0 || sleep 3
            done
            exit 1

      # 6. 롤백 (헬스체크 실패 시 실행)
      - name: Rollback to previous AI server
        if: steps.health.outcome == 'failure'
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "❌ Health check failed. Rolling back..."
            latest_backup=$(ls -td ~/ai-server_backup_* | head -n 1)
            if [ -d "$latest_backup" ]; then
              rm -rf ~/ai-server
              cp -r "$latest_backup" ~/ai-server
              cd ~/ai-server
              source venv/bin/activate || python3 -m venv venv && source venv/bin/activate
              pip install -r requirements.txt
              pkill -f app.py || true
              nohup python3 app.py > log.txt 2>&1 &
              echo "✅ Rolled back to $latest_backup"
            else
              echo "⚠️ No backup found. Rollback skipped."
            fi

      # 7. Slack 알림
      - name: Notify Slack
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": ":robot_face: *AI 서버 배포 결과: `${{ steps.health.outcome }}`*\n• Repo: ${{ github.repository }}\n• Branch: ${{ github.ref_name }}\n• Triggered by: ${{ github.actor }}\n• <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|Workflow Link>"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

```
#### 🔸 주요 환경 변수 및 GitHub Secrets

변수명 | 설명
-- | --
GCP_HOST | GCP VM 외부 IP 주소
GCP_USER | SSH 접속 시 사용하는 사용자 이름
GCP_SSH_KEY | SSH 개인 키
JAR_NAME | 생성된 .jar 파일 이름 (app.jar 등)
SLACK_WEBHOOK_URL | Slack 알림용 Webhook 주소






