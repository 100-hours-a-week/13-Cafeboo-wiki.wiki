# 2단계: CI(지속적 통합) 파이프라인 구축 설계

---

## 1. CI 도입 필요성 & 기대효과

### 1.1 CI 도입이 필요한 이유

MVP 단계에서는 빠른 배포와 피드백 수렴을 위해 **Big Bang 방식의 수작업 배포**를 선택했습니다. <br>
하지만 **2차 배포**에는 핵심 기능인 **채팅 기능이 추가**될 예정이며, 이를 위해 대규모 기능 업데이트와 코드 수정이 필요합니다. <br>
또한 **1차 배포**가 이루어진 후, 실제 **사용자가 유입되면서 다양한 피드백이 수집**되고 있어, 보다 빈번한 배포와 안정적인 운영이 요구됩니다. <br>
이러한 상황에서 기존의 수작업 배포 방식을 유지할 시 다음과 같은 문제점이 발생할 수 있습니다.

**1. 배포 과정의 휴먼 에러 증가** 
* 기능이 많아질 수록 사람이 관리하는 과정에서 실수가 발생할 가능성이 커집니다.

**2. 개발자 간 충돌 빈도 증가**
* 동시에 여러 기능이 개발되고 병합되면서, 코드 충돌이나 미처리된 변경 사항이 누락될 수 있습니다.

**3. 품질 관리 어려움**
* 수작업 환경에서는 빌드 및 테스트 과정의 일관성을 유지하기 어렵고, 이는 서비스 품질 저하로 이어질 수 있습니다.

### 1.2 기대효과

**1. 안정성 향상**
* 자동화된 테스트와 빌드를 통해 배포 과정의 오류를 사전에 방지하고, 전체 시스템의 안정성을 높일 수 있습니다.

**2. 개발 효율성 증가**
* 반복적인 작업(빌드, 테스트)를 자동화함으로써 핵심 기능 개발에 집중할 수 있습니다.

**3. 신속한 피드백 확보**
* 코드 변경 즉시 테스트 결과를 확인할 수 있어 문제를 빠르게 인지하고 수정할 수 있습니다.

결국 **CI 도입**은 **서비스의 품질을 높이고, 안정적이고 빠른 개발 사이클**을 가능하게 합니다.

## 2. CI 설계 문서

### 2.1 CI 도구

#### 2.1.1 Github Actions
본 프로젝트는 CI 도구로 Github Actions을 선택했으며, 선정 사유는 아래와 같습니다.

**1. Github와의 통합**
* 현재 Github에서 소스코드를 관리하고 있으며, 브랜치 전략 또한 Github 기반으로 운영되고 있습니다.

**2. 간단한 설정과 높은 유연성**
* YAML 파일로 워크플로우를 정의하므로, 빌드·테스트 단계를 쉽게 구성할 수 있습니다.

**3. 비용 효율성**
* 공개 저장소는 무료로 제공되어, 다른 CI 도구와 비교했을때 초기 프로젝트에 적합합니다.


#### 2.1.2 다른 CI 도구와의 비교
### 2.2 다른 CI 도구와의 비교

| CI 도구           | 장점                                                                 | 단점                                                                 | 우리 서비스에 맞지 않는 이유 |
|-------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|------------------------------|
| **GitHub Actions** | GitHub과 자연스러운 통합, 설정 간단, Marketplace 액션 풍부, 무료 플랜 제공 | GitHub 플랫폼 종속성                                                | ✅ 현재 GitHub 기반이라 가장 적합 |
| **Jenkins**        | 강력한 커스터마이징, 플러그인 다양, 자체 서버 운영 가능              | 설치 복잡, 서버 관리 필요, 러닝 커브 높음                           | ❌ 자체 서버 구축 및 유지보수가 부담 |
| **GitLab CI/CD**   | GitLab과 완벽한 통합, 기본 러너 제공, 설정 직관적                    | GitHub와는 별도 플랫폼, 전환 비용 존재                              | ❌ 소스코드를 GitHub에서 관리 중 |
| **CircleCI**       | 빠른 빌드 속도, 병렬 처리 최적화, Docker 지원 우수                    | 무료 플랜 제한적, 고성능 사용 시 비용 증가 가능                     | ❌ 무료 플랜 한계로 비용 부담 가능성 |
| **Travis CI**      | GitHub와 연동 쉬움, 간단한 설정                                      | 업데이트 느림, 커뮤니티 축소, 무료 플랜 제약                         | ❌ 유지 관리와 커뮤니티 활력이 떨어짐 |

### 2.2 CI 파이프라인 다이어그램

<img width="613" alt="image" src="https://github.com/user-attachments/assets/3d54f1b9-20c2-4793-a8b8-697191ac7f7e" />

| 단계 구분          | 설명                                                                 | 적용 서비스   | 실행 조건 (브랜치)       |
|-------------------|----------------------------------------------------------------------|----------------|--------------------------|
| 1. Checkout       | GitHub Actions에서 코드 다운로드 및 워킹 디렉토리 지정                  | 전체           | 모든 단계에 공통 적용     |
| 2. 환경 세팅       | 언어 및 런타임 환경 설정 (Node.js / JDK / Python)                     | 전체           | 모든 단계에 공통 적용     |
| 3. Dependency 설치 | 각 언어별 의존성 설치 (npm ci, pip install, gradle 등)                | 전체           | 모든 단계에 공통 적용     |
| 4. Lint Test       | 코드 스타일 및 정적 분석 (ESLint, Checkstyle, flake8 등)               | 프론트, 백엔드, AI | `develop` 브랜치 PR 시    |
| 5. Unit Test       | 단위 테스트 실행 (Jest, JUnit, pytest 등)                             | 프론트, 백엔드, AI | `develop` 브랜치 PR 시    |
| 6. Integration Test| 서비스 통합 테스트 (Jest, Gradle Task, Pytest 등)                     | 프론트, 백엔드, AI | `release` 브랜치 PR 시    |

### 2.3 브랜치 전략
<img width="792" alt="image" src="https://github.com/user-attachments/assets/3b69ffd9-d758-4f8f-af34-1070e6fb68b3" />

## 3. 설정 및 스크립트 명세

### 3.1 프론트엔드

#### 3.1.1 Lint & Unit Test
```yml
name: Frontend Lint and Unit Test

## develop 브랜치로의 PR 생성시 CI 실행
on:
  pull_request:
    branches:
      - develop

defaults:
  run:
    working-directory: ./frontend # 폴더명에 맞게 수정

jobs:
  frontend-ci:
    runs-on: ubuntu-latest

    steps:
      ## 1. 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      ## 2. Node.js 설치
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      ## 3. 의존성 설치
      - name: Install dependencies
        run: npm ci

      ## 4. Lint Test
      - name: Run Lint
        run: npm run lint
      
      ## 5. Unit Test
      - name: Run Unit Tests
        run: npm test -- --watchAll=false

  ## CI 완료 시 slack 알림      
  notify-slack:
    needs: frontend-ci
    runs-on: ubuntu-latest
    if: always()  # 실패하더라도 실행됨

    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "🛠️ Frontend Lint & Unit Test Workflow - ${{ job.status }}\nRepo: ${{ github.repository }}\nBranch: ${{ github.head_ref || github.ref_name }}\nTrigger: ${{ github.event_name }}\nAuthor: ${{ github.actor }}\nURL: ${{ github.event.pull_request.html_url || github.server_url + '/' + github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 3.1.2 Integration Test
```yml
name: Frontend Integration Test

## release 브랜치로의 PR 생성시 CI 실행
on:
  pull_request:
    branches:
      - release

defaults:
  run:
    working-directory: ./frontend # 프론트 디렉토리명에 맞게 수정

jobs:
  integration-test:
    runs-on: ubuntu-latest

    steps:
      ## 1. 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      ## 2. Node.js 설치
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      ## 3. 의존성 설치
      - name: Install dependencies
        run: npm ci

      ## 4. 통합테스트 실행
      - name: Run Integration Tests
        run: npm run test:integration

  ## CI 완료 시 slack 알림      
  notify-slack:
    needs: frontend-ci
    runs-on: ubuntu-latest
    if: always()  # 실패하더라도 실행됨

    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "🛠️ Frontend Integration Test Workflow - ${{ job.status }}\nRepo: ${{ github.repository }}\nBranch: ${{ github.head_ref || github.ref_name }}\nTrigger: ${{ github.event_name }}\nAuthor: ${{ github.actor }}\nURL: ${{ github.event.pull_request.html_url || github.server_url + '/' + github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```
#### 3.1.3 테스트 설정 (package.json)
```yml
"scripts": {
    // 전체 테스트
    "test": "jest --watchAll=false",
    // 유닛 테스트
    "test:unit": "jest --testPathPattern=unit --watchAll=false",
    // 통합 테스트
    "test:integration": "jest --testPathPattern=integration --watchAll=false"
}
```

### 3.2 백엔드

#### 3.2.1 Lint & Unit Test

```yml
name: Lint and Unit Test

## develop 브랜치로의 PR 생성시 CI 실행
on:
  pull_request:
    branches:
      - develop

jobs:
  lint-unit:
    runs-on: ubuntu-latest

    steps:
      ## 1. 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      ## 2. JDK 설정
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      ## 3. Gradle 캐시 설정
      - name: Cache Gradle packages
        uses: actions/cache@v3
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: gradle-${{ runner.os }}-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            gradle-${{ runner.os }}-

      ## 4. Lint Test
      - name: Lint Check
        run: ./gradlew checkstyleMain checkstyleTest

      ## 5. Unit Test
      - name: Run Unit Tests
        run: ./gradlew test

  ## CI 완료 시 slack 알림      
  notify-slack:
    needs: frontend-ci
    runs-on: ubuntu-latest
    if: always()  # 실패하더라도 실행됨

    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "🛠️ Backend Lint & Unit Test Workflow - ${{ job.status }}\nRepo: ${{ github.repository }}\nBranch: ${{ github.head_ref || github.ref_name }}\nTrigger: ${{ github.event_name }}\nAuthor: ${{ github.actor }}\nURL: ${{ github.event.pull_request.html_url || github.server_url + '/' + github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

```

#### 3.2.2 Integration Test
```yml
name: Integration Test

## release 브랜치로의 PR 생성시 CI 실행
on:
  pull_request:
    branches:
      - release

jobs:
  integration-test:
    runs-on: ubuntu-latest

    steps:
      ## 1. 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      ## 2. JDK 17 설치
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      ## 3. 애플리케이션 빌드
      - name: Build and Run Application
        run: ./gradlew build
      
      ## 4. 통합 테스트 실행
      - name: Run Integration Tests
        run: ./gradlew integrationTest
  ## CI 완료 시 slack 알림      
  notify-slack:
    needs: frontend-ci
    runs-on: ubuntu-latest
    if: always()  # 실패하더라도 실행됨

    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "🛠️ Backend Integration Test Workflow - ${{ job.status }}\nRepo: ${{ github.repository }}\nBranch: ${{ github.head_ref || github.ref_name }}\nTrigger: ${{ github.event_name }}\nAuthor: ${{ github.actor }}\nURL: ${{ github.event.pull_request.html_url || github.server_url + '/' + github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 3.2.3 테스트 설정 (gradle)
```yml
# build.gradle
plugins {
    id 'java'
    id 'checkstyle'
}

repositories {
    mavenCentral()
}

// Junit 의존성 정의
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.3'
}

// UnitTest
test {
    useJUnitPlatform()
}

// LintTest
checkstyle {
    toolVersion = '10.3'
    configFile = file("${rootDir}/config/checkstyle/checkstyle.xml")
}

// 통합 테스트 실행을 위한 Task 정의
sourceSets {
    integrationTest {
        java.srcDir file('src/integrationTest/java')
        resources.srcDir file('src/integrationTest/resources')
        compileClasspath += sourceSets.main.output + sourceSets.test.output
        runtimeClasspath += sourceSets.main.output + sourceSets.test.output
    }
}

configurations {
    integrationTestImplementation.extendsFrom testImplementation
    integrationTestRuntimeOnly.extendsFrom testRuntimeOnly
}

task integrationTest(type: Test) {
    description = 'Runs integration tests.'
    group = 'verification'
    testClassesDirs = sourceSets.integrationTest.output.classesDirs
    classpath = sourceSets.integrationTest.runtimeClasspath
    shouldRunAfter test
}
```


### 3.3 AI

#### 3.3.1 Lint & Unit Test
```yml
name: AI Lint and Test

## develop 브랜치로의 PR 생성시 CI 실행
on:
  pull_request:
    branches:
      - develop

defaults:
  run:
    working-directory: ./ai  # 디렉토리 이름에 맞게 수정

jobs:
  ai-ci:
    runs-on: ubuntu-latest

    steps:
      ## 1. 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      ## 2. Python 설치
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      ## 3. 의존성 설치
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      ## 4. Lint Test
      - name: Run Lint (flake8)
        run: flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics

      ## 5. Unit Test
      - name: Run Unit Tests (pytest)
        run: pytest tests/unit

  ## CI 완료 시 slack 알림      
  notify-slack:
    needs: frontend-ci
    runs-on: ubuntu-latest
    if: always()  # 실패하더라도 실행됨

    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "🛠️ AI Lint & Unit Test Workflow - ${{ job.status }}\nRepo: ${{ github.repository }}\nBranch: ${{ github.head_ref || github.ref_name }}\nTrigger: ${{ github.event_name }}\nAuthor: ${{ github.actor }}\nURL: ${{ github.event.pull_request.html_url || github.server_url + '/' + github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 3.3.2 Integration Test
```yml
name: AI Integration Test

## release 브랜치로의 PR 생성시 CI 실행
on:
  pull_request:
    branches:
      - release

defaults:
  run:
    working-directory: ./ai  # 실제 디렉토리에 맞게 수정

jobs:
  ai-integration-test:
    runs-on: ubuntu-latest

    steps:
      ## 1. 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      ## 2. Python 설치
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      ## 3. 의존성 설치
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      ## 통합 테스트 실행
      - name: Run Integration Tests (pytest)
        run: pytest tests/integration

  ## CI 완료 시 slack 알림      
  notify-slack:
    needs: frontend-ci
    runs-on: ubuntu-latest
    if: always()  # 실패하더라도 실행됨

    steps:
      - name: Send Slack Notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "🛠️ AI Integration Test Workflow - ${{ job.status }}\nRepo: ${{ github.repository }}\nBranch: ${{ github.head_ref || github.ref_name }}\nTrigger: ${{ github.event_name }}\nAuthor: ${{ github.actor }}\nURL: ${{ github.event.pull_request.html_url || github.server_url + '/' + github.repository }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 3.3.3 테스트 설정(requirements.txt)
```txt
fastapi
pytest
flake8
httpx
```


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