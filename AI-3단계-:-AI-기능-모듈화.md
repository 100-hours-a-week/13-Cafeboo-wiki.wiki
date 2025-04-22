# ☕ AI 서비스 모듈화 설계 
본 서비스는 다음과 같은 AI 기능을 제공하며, 각 기능을 **모듈화**하여 관리하고, FastAPI 서버를 통해 통합 제공합니다.

## 제공 기능
1. **유저 하루 최대 카페인 복용량 계산**
2. **실시간 커피 권장**
3. **사용자 입력 검열**
4. **일주일 카페인 리포트 생성**
5. **커피 추천**



## 마이크로서비스 아키텍처를 사용한 디렉토리 구조 예시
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

config.yml : 상수 변수를 정의하는 YAML 파일입니다.
pipeline.py : 모든 기능 변환과 모델링을 수행하는 파이프라인입니다.
predict.py : 학습된 모델로 새로운 인스턴스에 대한 예측을 수행합니다.
train_pipeline.py : 모델 학습을 수행합니다.
버전 : 현재 릴리스.
config/core.py : Python에서 상수 변수에 액세스할 수 있도록 YAML 파일을 구문 분석하는 데 사용되는 모듈입니다. 
data/ : 프로젝트에 사용된 모든 데이터.
models/ : 훈련된 직렬화된 모델.
processing/data_manager.py : 데이터 관리를 위한 유틸리티 함수.
processing/features.py : 파이프라인에서 사용할 기능 변환입니다.
processing/validation.py : 데이터 검증 스키마.


## 디렉토리 구조 예시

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

---

## 통합 FastAPI 서버 (main.py)

```python
from fastapi import FastAPI
from models.caffeine_limit.api import router as limit_router
from models.real_time_coffee.api import router as realtime_router
from models.input_moderation.api import router as moderation_router
from models.weekly_caffeine_report.api import router as report_router
from models.coffee_recommendation.api import router as recommendation_router

app = FastAPI()

# 유저 하루 최대 카페인 복용량 계산 API
app.include_router(limit_router, prefix="/internal/ai/predict_limit")
# 실시간 커피 권장 API
app.include_router(realtime_router, prefix="/ai/recommend_coffee")
# 사용자 입력 검열 API
app.include_router(moderation_router, prefix="/ai/moderate_input")
# 일주일 카페인 리포트 생성 API
app.include_router(report_router, prefix="/ai/weekly_report")
# 커피 추천 API
app.include_router(recommendation_router, prefix="/ai/coffee_recommendation")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## ☁️ 인프라 구조도 요약

```
[Client App]
     ↓ REST API
[FastAPI Gateway]
     ├── caffeine_recommender
     ├── coffee_preference
     └── content_moderator
   (각각 Dockerized AI 모듈)
     ↔ [MongoDB/PostgreSQL]
     ↔ [Pretrained Models]
```

---
