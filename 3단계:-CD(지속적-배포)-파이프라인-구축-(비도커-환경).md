# ☕️ 3단계: CD(지속적 배포) 파이프라인 구축


## 필요성 (Why)

### 🔹 평가자 관점
- 배포 자동화는 수작업 실수 방지 및 서비스의 일관성 있는 품질 확보에 기여합니다. 
- GitHub Actions + GCP VM을 활용하여 파일 기반 배포 파이프라인을 구축함으로써, CI 이후 단계를 자동화했습니다.
- 자동화된 배포 흐름을 통해 DevOps 마인드 및 배포 신뢰성 확보 가능  

### 🔹 실무 관점
- 커피챗은 지속적인 기능 업데이트와 배포가 필요한 서비스로, 자동 배포는 운영 안정성과 연결됨  
- 기존 .jar 수동 복사 방식은 비효율적이며 에러 유발 가능성 존재  
- GitHub Actions로 자동화하여 시간 단축 + 실수 방지 
- 단일 VM 구조에서 SSH 기반 배포는 구현이 간단하고 관리 용이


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
적용 범위 | **운영 환경(prod)**에만 CD 적용
방식 | Continuous Delivery 방식 → main 브랜치에 push되면 자동으로 운영 서버에 배포됨
배포 전략 |  기존 프로세스 종료 후 새로운 .jar 실행 (Blue-Green 미적용)
롤백 전략 | 이전 .jar 자동 백업 + 스크립트로 복원 가능
헬스체크 | curl -f http://localhost:8080/health → HTTP 200 확인
모니터링 도구 | Google Cloud Logging 활용


→ 배포 전략 선택 이유: 단일 서버 구조에서 트래픽 분산이 불가능하므로 Blue-Green 구조는 적용 불가, 프로세스를 안전하게 종료하고 새로운 .jar를 실행하는 방식으로 안정적인 교체를 유도하는 방식이 현실적이며 관리가 용이함. 

→ 롤백 전략 선택 이유: 복잡한 오케스트레이션 시스템이 없는 상황에서, 가장 빠르고 안전하게 서비스를 복구할 수 있는 방식. 자동화보다는 명시적 제어가 가능한 수동 대응이 더 신뢰성 있음



#### 2.2 CD 파이프라인 흐름


** 파이프라인 이미지 첨부 예정 **


1. **Trigger**: main 브랜치에 push 발생

2. **CI 단계**: .jar 빌드 완료

3. **배포 전 작업**:

- 기존 .jar 백업 (예: app-previous.jar)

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

#### 🔸 스크립트 예시

```
name: CD to GCP VM

##워크플로우 트리거 설정

on:
  push:
    branches:
      - main

jobs:
  deploy:
    name: Deploy to GCP VM
    runs-on: ubuntu-latest

## 환경 변수 설정
    env:
      JAR_NAME: app.jar
      REMOTE_PATH: /home/${{ secrets.GCP_USER }}

    steps:
    - name: Checkout source
      uses: actions/checkout@v3

    - name: Set up JDK
      uses: actions/setup-java@v3
      with:
        distribution: 'temurin'
        java-version: '21'

    - name: Build with Gradle
      run: ./gradlew clean build -x test

    - name: Copy jar to GCP VM via SCP
      run: |
        echo "${{ secrets.GCP_SSH_KEY }}" > key.pem
        chmod 600 key.pem

        scp -i key.pem -o StrictHostKeyChecking=no \
          build/libs/${{ env.JAR_NAME }} \
          ${{ secrets.GCP_USER }}@${{ secrets.GCP_HOST }}:${{ env.REMOTE_PATH }}/app.jar

    - name: Restart app via SSH
      run: |
        ssh -i key.pem -o StrictHostKeyChecking=no \
          ${{ secrets.GCP_USER }}@${{ secrets.GCP_HOST }} << 'EOF'
          
          # Backup existing jar
          mv ~/app.jar ~/app-previous.jar || true

          # Kill running Spring Boot app
          pkill -f 'java -jar' || true

          # Run new jar
          nohup java -jar ~/app.jar > ~/app.log 2>&1 &

          sleep 10

          # Health check
          curl -f http://localhost:8080/health || exit 1

        EOF

    - name: ✅ Success Notification
      if: success()
      run: |
        curl -X POST -H 'Content-type: application/json' \
        --data '{"text":"✅ 커피챗 배포 성공!"}' \
        ${{ secrets.SLACK_WEBHOOK_URL }}

    - name: ❌ Failure Notification
      if: failure()
      run: |
        curl -X POST -H 'Content-type: application/json' \
        --data '{"text":"❌ 커피챗 배포 실패. 수동 확인이 필요합니다."}' \
        ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 🔸 주요 환경 변수 및 GitHub Secrets

변수명 | 설명
-- | --
GCP_HOST | GCP VM 외부 IP 주소
GCP_USER | SSH 접속 시 사용하는 사용자 이름
GCP_SSH_KEY | SSH 개인 키
JAR_NAME | 생성된 .jar 파일 이름 (app.jar 등)
SLACK_WEBHOOK_URL | Slack 알림용 Webhook 주소






