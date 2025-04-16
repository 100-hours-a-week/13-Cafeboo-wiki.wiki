## ☕️ 3단계: CD(지속적 배포) 파이프라인 구축 (비도커 환경)

---

### ✅ 필요성 (Why)

#### 🔹 평가자 관점
- 도커 기반이 아니더라도 CD 자동화 구조를 스스로 설계할 수 있는 실무 역량 입증  
- `.jar` 기반 Spring Boot 프로젝트에서 직접 서버에 배포하는 경험은 실제 운영환경과 매우 유사함  
- 자동화된 배포 흐름을 통해 DevOps 마인드 및 배포 신뢰성 확보 가능  

#### 🔹 실무 관점
- 커피챗은 지속적인 기능 업데이트와 배포가 필요한 서비스로, 자동 배포는 운영 안정성과 연결됨  
- 사람이 직접 `.jar`를 복사하고 실행하던 번거로운 과정을 GitHub Actions를 통해 자동화  
- 수동 배포 시 발생하는 실수, 시간 지연, 일관성 문제를 자동화로 해소   
- SSH 기반 배포는 단일 VM 환경에서 효율적이고 간편하게 적용 가능  

---

### 🛠️ 설계 과제

#### 🔸 CD 도구 선택 및 필요성

- **GitHub Actions** 선택  
  - GitHub와의 자연스러운 통합  
  - SSH, scp 등을 통해 간편하게 원격 배포 자동화 가능  
  - CI와 동일한 환경에서 무리 없이 연결 가능  

---

#### 🔸 CD 파이프라인 설계

##### ✅ 트리거 조건 (Trigger Condition)

| 이벤트 | 설명 | 실행 내용 |
|--------|------|-----------|
| `push` to `main` | 기능 브랜치의 PR이 main에 merge될 경우 | `.jar` 빌드 후 GCP VM에 배포 스크립트 자동 실행 |

##### ✅ 정의 예시

<pre><code>on:
  push:
    branches:
      - main
</code></pre>

---

<img width="345" alt="스크린샷 2025-04-15 오후 3 31 09" src="https://github.com/user-attachments/assets/061ed535-12cf-4e86-9964-15b51a271c97" />


#### 🔸 자동 수행 단계

1. GitHub Actions에서 코드 Checkout  
2. Gradle로 프로젝트 빌드 (`.jar` 생성)  
3. `scp` 명령어를 사용해 GCP VM으로 `.jar` 파일 전송  
4. SSH 접속 → 기존 프로세스 중지 및 새 `.jar` 실행  

---

#### 🔸 파이프라인 구성 명세

| 단계 | 설명 |
|------|------|
| `checkout` | GitHub 리포지토리 코드 가져오기 |
| `setup-java` | JDK 설치 (예: temurin 17) |
| `build` | Gradle 빌드 실행 (`./gradlew build`) |
| `scp-upload` | 생성된 `.jar` 파일을 GCP VM에 복사 |
| `ssh-deploy` | GCP VM에 접속하여 기존 앱 종료 후 `.jar` 재실행 |

---

### ✅ 설정 및 스크립트 명세

#### 🔸 워크플로우 파일 위치


.github/workflows/cd.yml


#### 🔸 주요 환경 변수 및 GitHub Secrets

변수명 | 설명
-- | --
SERVER_HOST | GCP VM 외부 IP 주소
SERVER_SSH_KEY | SSH 개인 키
JAR_NAME | 생성된 .jar 파일 이름 (app.jar 등)
