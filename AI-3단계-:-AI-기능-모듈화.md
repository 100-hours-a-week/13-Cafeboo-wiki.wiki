# ☕ AI 서비스 모듈화 설계 문서

## 🧩 개요

본 서비스는 다음과 같은 AI 기능을 제공하며, 각 기능을 **모듈화**하여 관리하고, FastAPI 서버를 통해 통합 제공합니다.

- 커피 권장량 추천
- 커피 성향 추천
- 게시글 및 채팅 검열


아래는 커피 추천, 채팅, 콘텐츠 검열 기능을 모듈화한 AI 서비스의 구조를 나타낸 간단한 다이어그램입니다.
![AI Service Module Diagram](./A_2D_digital_diagram_in_the_image_illustrates_a_mo.png)
---

## 📁 디렉토리 구조

```
ai_service/
├── main.py                      # FastAPI 앱 실행
├── models/
│   ├── __init__.py
│   ├── caffeine_recommender/    # 커피 권장량 추천
│   │   ├── model.py
│   │   ├── logic.py
│   │   └── api.py
│   ├── coffee_preference/       # 커피 성향 추천
│   │   ├── model.py
│   │   ├── logic.py
│   │   └── api.py
│   └── content_moderator/       # 게시글/채팅 검열
│       ├── model.py
│       ├── logic.py
│       └── api.py
├── utils/
│   ├── logger.py
│   └── common.py
├── requirements.txt
└── Dockerfile
```

---

## 🧠 기능별 모듈 설명

### ✅ [1] 커피 권장량 추천 모듈 (`models/caffeine_recommender`)

| 파일 | 설명 |
|------|------|
| `model.py` | ML 모델 로딩 (예: XGBoost) |
| `logic.py` | 사용자 입력 기반 권장량 산출 |
| `api.py` | `/recommend/caffeine` API 정의 |

---

### ✅ [2] 커피 성향 추천 모듈 (`models/coffee_preference`)

| 파일 | 설명 |
|------|------|
| `model.py` | 커피 추천 모델 (예: LightGBM Ranker) |
| `logic.py` | flavor profile 기반 추천 |
| `api.py` | `/recommend/coffee` API 정의 |

---

### ✅ [3] 콘텐츠 검열 모듈 (`models/content_moderator`)

| 파일 | 설명 |
|------|------|
| `model.py` | BERT 등 NLP 모델 로딩 |
| `logic.py` | 욕설 필터링, 위험도 판단 |
| `api.py` | `/moderate/text` API 정의 |

---

## 🚀 FastAPI 통합 서버 (`main.py`)

```python
from fastapi import FastAPI
from models.caffeine_recommender.api import router as caffeine_router
from models.coffee_preference.api import router as preference_router
from models.content_moderator.api import router as moderation_router

app = FastAPI()

app.include_router(caffeine_router, prefix="/recommend/caffeine")
app.include_router(preference_router, prefix="/recommend/coffee")
app.include_router(moderation_router, prefix="/moderate/text")
```

---

## 🧱 모듈화 장점

| 항목 | 장점 |
|------|------|
| 독립 개발 | 기능별 분리 개발 가능 |
| 재사용성 | 다른 앱에서도 모듈 단독 사용 가능 |
| 테스트 용이 | 유닛 테스트/디버깅 쉬움 |
| 배포 유연성 | 컨테이너로 독립 배포 가능 |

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
