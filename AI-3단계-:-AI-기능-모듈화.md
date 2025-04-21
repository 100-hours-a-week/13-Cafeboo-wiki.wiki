# ☕ AI 서비스 모듈화 설계 
본 서비스는 다음과 같은 AI 기능을 제공하며, 각 기능을 **모듈화**하여 관리하고, FastAPI 서버를 통해 통합 제공합니다.

## 제공 기능
1. **유저 하루 최대 카페인 복용량 계산**
2. **실시간 커피 권장**
3. **사용자 입력 검열**
4. **일주일 카페인 리포트 생성**
5. **커피 추천**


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
