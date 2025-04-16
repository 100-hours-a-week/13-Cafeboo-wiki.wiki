# 1단계: Big Bang 방식 수작업 배포 설계

## 수작업 배포 아키텍처 다이어그램
<img width="491" alt="image" src="https://github.com/user-attachments/assets/557c7c73-069d-4c9a-a01e-1b9369c2c4cf" />

### 서버 내부 구성도

<img width="471" alt="image" src="https://github.com/user-attachments/assets/97379985-e74d-484b-9401-c1ab98c1524d" />

## 배포 절차 설명서

### 담당자 역할

| 역할 | 담당자 | sub | 설명 |
|------|--------|------|------|
| 인프라 구축 | jeff | dora | 서버 접속, 서비스 프로세스 제어 및 시스템 로그를 통해 인프라를 안정적으로 운영합니다. |
| 애플리케이션 배포 & 빌드 | dora | jeff | 애플리케이션 빌드 수행 및 배포 파일 전송, 배포 전후 기능 정상 여부를 검증합니다. |
| 오류 대응 & 모니터링 | jeff, dora | team Cafeboo |  배포 및 실행 중 발생하는 오류를 분석하고, Cloud Logging을 통해 시스템 상태를 지속적으로 모니터링합니다. |

### 예상 소요 시간 및 다운타임
| 항목 | 예상 소요 시간 | 다운타임 여부 |
|------|----------------|----------------|
| 코드 빌드 | 약 1~2분 | ❌ 없음 |
| 파일 전송 | 약 1분 | ❌ 없음 |
| 서비스 재시작 | 약 3~5초 | ✅ **잠깐의 중단 가능성** |
| 전체 배포 | 약 5분 내외 | ✅ 최대 수 초 이내 다운 가능성 있음 |

### 배포 절차 단계별 설명

| 단계 | 설명 | 명령어 / 도구 |
|------|------|----------------|
| 1. GitHub 최신 코드 Pull | 로컬에서 최신 코드를 가져옴 | `git pull origin main` |
| 2. 빌드 수행 (Spring) | `.jar` 생성 | `./gradlew build` |
| 3. 서버 접속 (SSH) | Compute Engine에 접속 | `gcloud compute ssh [INSTANCE_NAME] --zone [ZONE]` |
| 4. 기존 서비스 종료 | 백그라운드 실행 중인 프로세스 종료 | `sudo systemctl stop spring-app` or `kill -9 [PID]` |
| 5. 파일 전송 (JAR) | 로컬 → 서버로 전송 | `scp build/libs/app.jar ubuntu@[EXTERNAL_IP]:~/app.jar` |
| 6. 실행 및 백그라운드 처리 | Spring Boot 재시작 | `sudo systemctl start spring-app` or `nohup java -jar app.jar &` |
| 7. 로그 확인 | 오류 여부 확인 | `journalctl -u spring-app` or `tail -f log.txt` |
| 8. Slack 알림 확인 | 오류 발생 시 자동 알림 수신 | Cloud Logging → Slack |
| 9. 사용자 테스트 | 웹 접속 후 이상 여부 확인 | 브라우저 or Postman |

### 배포 체크리스트

- [ ] GitHub 코드 최신화
- [ ] 로컬 빌드 완료
- [ ] 서버 접속 성공
- [ ] 기존 서비스 중지
- [ ] 새 JAR 전송
- [ ] 서비스 재시작
- [ ] 로그 정상 확인
- [ ] Slack 알림 확인
- [ ] 최종 기능 테스트 완료

## 도입 배경 및 한계 분석

### ✅ 도입 배경

해당 배포 절차는 **GCP VM 기반 단일 서버 환경**에서  
**수동과 자동화를 조합한 최소한의 운영 구조**를 목표로 설계되었습니다.

---

#### 🔹 1. 단일 VM 구조로도 충분한 성능 확보
- 초기 사용자 수가 많지 않고, 고성능 연산이 필요한 기능이 제한적이었음  
- GCP VM 한 대로 프론트엔드, 백엔드, AI 서버까지 모두 수용 가능  
- 비용 효율성과 관리 편의성 확보

---

#### 🔹 2. 간단하고 명확한 수동 배포 흐름
- `.jar` 파일을 로컬에서 빌드 후 `scp`로 VM에 전송  
- SSH 접속 후 `java -jar` 명령어로 수동 실행  
- DevOps에 익숙하지 않은 팀원도 쉽게 이해하고 실행 가능

---

#### 🔹 3. 빠른 MVP 출시와 기능 테스트에 적합
- 초기에는 **기능 구현 → 바로 반영 → 사용자 피드백 수집**이 중요  
- 단순한 배포 구조로 빠른 반복 개발 및 릴리즈 가능  
- 서비스 규모가 작을 땐 과도한 자동화보다 수동이 오히려 효율적일 수 있음

---

#### 🔹 4. 도구/기술 학습 비용 최소화
- Docker, Kubernetes, Helm 등의 인프라 기술은 초기에는 불필요한 학습 부담  
- 실무에 익숙하지 않은 팀원들도 안정적으로 개발과 운영 가능  
- 오히려 과한 기술 스택은 개발 속도 저하 요인이 될 수 있었음

---

### ✅ 한계 분석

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



## 기타 

### 참고 사항

- Nginx는 정적 파일(React) 및 API 리버스 프록시(Spring)를 담당합니다.
- FastAPI는 Spring에서 내부 요청으로만 사용됩니다 (Nginx 프록시 제외).
- MySQL은 Compute Engine 내부에서 로컬 IP 기반으로 연결됩니다.
- Cloud Logging은 `stdout` 또는 `/home/ubuntu/logs/*.log` 경로 기반으로 로그를 수집합니다.


## ☕️ 2단계: CI(지속적 통합) 파이프라인 구축 설계

---

### ✅ 필요성 (Why)

#### 🔹 평가자 관점
- 실무 수준의 CI/CD 도입 역량을 검증할 수 있음  
- 코드 변경 시 테스트 자동화로 품질을 사전에 확보  
- 팀 협업 시 코드 충돌, 빌드 실패 등을 빠르게 감지 → 신뢰성 있는 개발문화 정착  
- 린한 배포 흐름을 통해 DevOps 이해도를 드러냄  

#### 🔹 실무 관점
- 커피챗 서비스는 잦은 기능 추가 및 UI 개선이 반복되는 구조로, 코드 변경의 빈도가 높음  
- CI를 통해 커밋 또는 PR 발생 시 자동으로 빌드/테스트가 수행되어, 개발-테스트-배포 전환 시간을 단축  
- 서비스 규모가 확장될수록 사람 손이 닿기 힘든 부분을 자동 검증하는 체계가 필수  
- 결과적으로 빠른 기능 출시와 서비스 품질을 동시에 보장할 수 있는 기반 확보  

---

### 🛠️ 설계 과제

#### 🔸 CI 도구 선택 및 필요성

- **GitHub Actions** 선택  
  - GitHub와의 연동이 자연스럽고 설정이 간편함  
  - Open source 및 다양한 템플릿 활용 가능  
  - 작은 프로젝트에서 확장 가능한 구조 제공  

---

#### 🔸 CI 파이프라인 설계

##### - 트리거 조건 (Trigger Condition)

| 이벤트 | 설명 | 실행 내용 |
|--------|------|-----------|
| `pull_request` to `dev` | 개발자가 기능 브랜치에서 PR 생성 시 | CI: 빌드 및 테스트만 수행 (코드 품질 검증) |
| `push` to `dev` | 개발자가 dev에 바로 push한 경우 | CI: 빌드 및 테스트만 수행 (코드 품질 검증) |

##### - 정의 예시

<pre><code>on:
  push:
    branches:
      - dev
  pull_request:
    branches:
      - dev
</code></pre>

##### - 자동 수행 단계

<img width="327" alt="스크린샷 2025-04-15 오후 2 41 34" src="https://github.com/user-attachments/assets/4090311a-4ec4-42cf-a533-d8e76f5f4332" />

1. 코드 Checkout   
2. 빌드 수행  
3. 테스트 자동 실행  
4. 빌드 결과 확인 및 PR 상태 반영  



##### - 파이프라인 구성 명세

| 단계 | 설명 |
|------|------|
| `checkout` | GitHub 리포지토리 코드 가져오기 |
| `setup` | JDK, Node 등 환경 세팅 |
| `build` | 빌드 도구(Gradle/Maven/NPM 등) 실행 |
| `test` | 단위 테스트 실행 후 결과 수집 |
| `report` | 테스트 결과 GitHub PR에 코멘트 or 상태 표시 |

---

🎯 테스트 성공/실패 기준
성공 기준: ./gradlew test 명령이 0 exit code를 반환할 경우

실패 기준: 단위 테스트 실패 또는 빌드 에러 발생 시, 워크플로우가 즉시 중단되며 PR에 ❌ 표시

<pre><code>
- name: Run Tests
  run: ./gradlew test
</code></pre>

실패 시 Actions 탭에서 로그 확인 && Slack 알림 연동

### ✅ 설정 및 스크립트 명세

#### 🔸 워크플로우 파일 위치


.github/workflows/ci.yml

#### 🔸 주요 환경 변수 및 GitHub Secrets

변수명 | 설명
-- | --
SERVER_HOST | GCP VM 외부 IP 주소
SERVER_SSH_KEY | SSH 개인 키
DEPLOY_SCRIPT_PATH | 배포 스크립트 경로 (서버 내)

### 📦 제출 항목

- [x] **CI 파이프라인 다이어그램**
    - 전체 흐름 시각화 (Trigger → Build → Test → Report)
- [x] **CI 설계 문서**
    - 도구 선정 이유, 트리거 조건, 단계별 명세
- [x] **설정 및 스크립트 명세**
    - `.github/workflows/main.yml` 워크플로우 파일 설명
    - 주요 스크립트, 환경 변수, 시크릿 키 명세 포함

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


