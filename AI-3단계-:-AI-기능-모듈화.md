# ☕ AI 서비스 모듈화 설계 
5개의 AI 기능을 **모듈화**하여 관리하고, FastAPI 서버를 통해 통합 제공
1. **유저 하루 최대 카페인 복용량 계산**
2. **실시간 커피 권장**
3. **사용자 입력 검열**
4. **일주일 카페인 리포트 생성**
5. **커피 추천**

## FastAPI 기반 AI 백엔드 아키텍처
![image](https://github.com/user-attachments/assets/64e02445-2a9c-420e-b0af-ab5678dcf47b)

##  전체 흐름

1. 사용자 → FastAPI에 POST 요청 전송
2. Router가 요청 경로에 따라 모듈 분기
3. 각 모듈은 AI 모델 기반으로 요청 처리
4. 응답은 Response를 통해 반환
5. 일부 모듈은 GPU AI 서버에서 동작
6. 데이터는 PostgreSQL + Vector DB에 저장되며, 일부는 Batch 서버에서 주기적 갱신

---

## 모듈 구성

### 🔹 Module 1: 카페인 권장량 예측
- **Endpoint**: `/internal/ai/predict_limit`
- **입력 데이터**: 사용자의 신체 정보
- **사용 모델**: LightGBM Regressor
- **구성**
  - `caffeine_limit`: 신체정보 기반 권장량 예측
  - `caffeine_limit_logic`: 권장량 계산 및 백분율 반환

---

### 🔹 Module 2: 실시간 커피 권장
- **Endpoint**: `/internal/ai/can_intake_caffeine`
- **입력 데이터**: 사용자 상태 데이터
- **사용 모델**: LightGBM Classifier
- **구성**
  - `real_time_coffee`: 현재 상태에서 섭취 가능 여부 판단
  - `real_time_coffee_logic`: 판단 이유와 함께 결과 반환

---

### 🔹 Module 3: 입력 검열 모듈
- **Endpoint**: `/internal/ai/toxicity_detect`
- **입력 데이터**: 사용자 입력 텍스트 (게시글, 채팅 등)
- **사용 모델**: fastText
- **구성**
  - `input_moderation`: 유해 표현 탐지
  - `input_moderation_logic`: 유해성 판단 및 차단 여부 결정

---

### 🔹 Module 4: 주간 리포트 생성 (GPU 서버)
- **Endpoint**: `/internal/ai/caffeine_weekly_report`
- **입력 데이터**: 주간 카페인 섭취 이력
- **사용 기술**: LangChain + GPT-3.5 (RAG 방식)
- **구성**
  - `caffeine_weekly_report`: 사용자 맞춤형 리포트 생성
  - `caffeine_weekly_report_logic`: 생리적 변화 요약 및 제안 제공

---

### 🔹 Module 5: 커피 추천 시스템
- **Endpoint**: `/internal/ai/coffee_recommend`
- **입력 데이터**: 사용자 상태 + 커피 DB
- **사용 모델**: LightGBM Ranker
- **구성**
  - `coffee_recommendation`: 선호 기반 추천
  - `coffee_recommendation_logic`: 유사도 기반 Top-N 추천

---

## 데이터 및 인프라 구성

| 구성 요소        | 설명                                               |
|------------------|----------------------------------------------------|
| **Router**       | API 요청 분기                                      |
| **Response**     | API 응답 구성 (백엔드, 프론트엔드로 전송)          |
| **Database**     | PostgreSQL + Vector DB (사용자 및 카페인 정보 저장) |
| **Batch Server** | Module 4, 5 데이터 주기적 갱신 처리                 |
| **AI Server (GPU)** | Module 4 전용 GPT 기반 연산 수행               |

---

## 활용 예시

| 기능                     | 모델                        | 실현 방식                      |
|--------------------------|-----------------------------|-------------------------------|
| 카페인 권장량 예측       | LightGBM Regressor          | 신체 정보 기반 회귀           |
| 실시간 섭취 가능 여부    | LightGBM Classifier         | 분류 기반 판단                |
| 게시글/채팅 검열         | fastText                    | 텍스트 유해성 필터링          |
| 주간 리포트 생성         | OpenChat 3.5 + LangChain RAG     | 주간 데이터 → 자연어 요약     |
| 커피 추천                | LightGBM Ranker             | 사용자 선호 기반 랭킹         |


## 모듈화 디렉토리 구조 1안 (마크로서비스 기준 형식)
https://developer.nvidia.com/blog/building-a-machine-learning-microservice-with-fastapi/

```
ai_project/
├── config.yml                      # 상수 변수를 정의하는 YAML 파일입니다.
├── pipeline.py                    # 모든 기능 변환과 모델링을 수행하는 파이프라인입니다.
├── train_pipeline.py             #  모델 학습을 수행합니다.
├── predict.py                    # 학습된 모델로 새로운 인스턴스에 대한 예측을 수행합니다.
├── routers/               
│   └── v1/
│       ├── caffeine_limit.py         # 하루 카페인 한도 예측 모듈
│       ├── real_time_coffee.py       # 실시간 커피 추천 모듈
│       ├── input_moderation.py       # 입력 검열 모듈
│       ├── weekly_report.py          # 리포트 생성 모듈
│       └── coffee_recommendation.py  # 커피 추천 모듈

├── VERSION                       
├── __init__.py

├── config/
│   ├── core.py                   # 공통 설정값 관리
│   └── __init__.py

├── data/
│   ├── __init__.py
│   ├── interim/                  # 전처리 중간 저장
│   │   └── __init__.py
│   └── raw/                      # 원시 데이터 저장
│       └── __init__.py

├── models/
│   ├── caffeine_limit.py         # 하루 카페인 한도 예측 모델 정의
│   ├── real_time_coffee.py       # 실시간 커피 추천 모델 정의
│   ├── input_moderation.py       # 입력 검열 모델 정의 (KoBERT 등)
│   ├── weekly_report.py          # 리포트 생성용 모델 or 포맷터
│   └── coffee_recommendation.py  # 커피 추천 모델 (Ranker 등)
│   └── __init__.py

├── processing/
│   ├── data_manager.py           # 유저 데이터 전처리
│   ├── logic_caffeine.py         # 카페인 한도 계산 로직
│   ├── logic_input.py            # 문장 검열 로직
│   ├── logic_recommend.py        # 추천 로직 (실시간 및 개인화)
│   └── validation.py             # 데이터 유효성 검사
│   └── __init__.py

├── service/                      # FastAPI API 모듈 (엔드포인트 정의)
│   ├── main.py                   # FastAPI 진입점
│   ├── caffeine_limit.py         # /predict_limit 엔드포인트
│   ├── real_time_coffee.py       # /recommend_coffee 엔드포인트
│   ├── input_moderation.py       # /moderate_input 엔드포인트
│   ├── weekly_report.py          # /weekly_report 엔드포인트
│   └── coffee_recommendation.py  # /coffee_recommendation 엔드포인트

├── utils/
│   ├── common.py                 # 공통 함수
│   ├── logger.py                 # 로깅 설정
│   └── __init__.py

├── requirements.txt             # 의존성 목록
└── Dockerfile                   # 배포용 컨테이너 설정

```

원래 위치 (왼쪽 구조) | 변환 후 위치 (오른쪽 구조) | 설명
-- | -- | --
models/*/model.py | models/*.py | 모델 정의 파일들로 통합
models/*/logic.py | processing/logic_*.py | 로직 관련 기능 처리
models/*/api.py | service/*.py | FastAPI 엔드포인트 정의
utils/* | utils/ | 동일
main.py | service/main.py | 엔트리포인트로 이동

config.yml : 상수 변수를 정의하는 YAML 파일입니다. <br>
pipeline.py : 모든 기능 변환과 모델링을 수행하는 파이프라인입니다.<br>
predict.py : 학습된 모델로 새로운 인스턴스에 대한 예측을 수행합니다.<br>
train_pipeline.py : 모델 학습을 수행합니다.<br>
버전 : 현재 릴리스.<br>
config/core.py : Python에서 상수 변수에 액세스할 수 있도록 YAML 파일을 구문 분석하는 데 사용되는 모듈입니다. <br>
data/ : 프로젝트에 사용된 모든 데이터.<br>
models/ : 훈련된 직렬화된 모델.<br>
processing/data_manager.py : 데이터 관리를 위한 유틸리티 함수.<br>
processing/features.py : 파이프라인에서 사용할 기능 변환입니다.<br>
processing/validation.py : 데이터 검증 스키마.


## 모듈화 디렉토리 구조 2안 (모듈화 구성)

```
ai_service/
├── main.py                      # FastAPI 진입점
├── models/
│   ├── caffeine_limit/          # 유저 하루 최대 카페인 복용량 계산 모듈
│   │   ├── model.py             # Rule 기반 또는 ML 모델 로딩
│   │   ├── logic.py             # 입력 데이터를 처리하여 카페인 한계량 계산 로직
│   │   └── api.py               # /internal/ai/predict_limit API 엔드포인트 정의
│   │
│   ├── real_time_coffee/        # 실시간 커피 권장 모듈
│   │   ├── model.py             # 실시간 추천에 필요한 ML 모델 로딩
│   │   ├── logic.py             # 입력 데이터 기반 커피 추천 로직
│   │   └── api.py               # /ai/recommend_coffee 실시간 추천 API 엔드포인트
│   │
│   ├── input_moderation/        # 사용자 입력 검열 모듈
│   │   ├── model.py             # NLP 기반 검열(욕설, 부적절 표현 탐지 등)
│   │   ├── logic.py             # 문장 분석 및 검열 여부 판단 로직
│   │   └── api.py               # /ai/moderate_input API 엔드포인트
│   │
│   ├── weekly_caffeine_report/  # 일주일 카페인 리포트 생성 모듈
│   │   ├── report_generator.py  # 주간 데이터를 취합 및 리포트 생성 로직
│   │   ├── logic.py             # 리포트 포맷팅 및 요약 기능
│   │   └── api.py               # /ai/weekly_report API 엔드포인트
│   │
│   └── coffee_recommendation/   # 커피 추천 모듈
│       ├── model.py             # 추천용 ML 모델(예: Collaborative Filtering, Ranker)
│       ├── logic.py             # 유저 데이터를 기반으로 커피 추천 로직
│       └── api.py               # /ai/coffee_recommendation API 엔드포인트
│
├── utils/
│   ├── common.py                # 공통 유틸리티 함수
│   └── logger.py                # 로깅 관련 설정
│
├── requirements.txt             # 의존성 관리
└── Dockerfile                   # 컨테이너 배포 스크립트
```

