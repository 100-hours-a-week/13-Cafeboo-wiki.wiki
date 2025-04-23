# Anthropic MCP(Model Context Protocol) 적용 가능성 평가
Anthropic이 제안한 MCP는 모델이 외부 도구(API, DB, 문서 등)와 안전하게 상호작용하여 컨텍스트를 동적으로 확장하는 **지능적 연동 프로토콜** 서비스 적용 여부 검토

## MCP 적용 조건 (Anthropic 기준)

| 조건 | 설명 |
|------|------|
| 외부 리소스 연동 | API, DB, 문서 등 외부 지식과 안전하게 연결 |
| 장기/동적 컨텍스트 참조 | 사용자 히스토리, 상태 변화 등 기억/참조 |
| 도구 호출 가능 | 검색, 계산, API 호출 등 능동적 행동 유도 |
| 보안 및 제어 가능 | 개인정보 보호 및 호출 범위 제한 지원 |


## 5개 AI 모듈의 MCP 적용 가능성 평가

| 모듈 | 모델 이름 | MCP 적용 가능성 | 이유 |
|------|------------|------------------|------|
| **Module 1** | `caffeine_limit (LightGBM Regressor)` | 낮음 | 단일 회귀 모델, 외부 컨텍스트/DB 연동 불필요 |
| **Module 2** | `real_time_coffee (LightGBM Classifier)` | 중간 | 웨어러블 API, 수면/운동 데이터와 연동 시 확장 가능 |
| **Module 3** | `input_moderation (fastText)` | 낮음 | 문장 기반 단일 분류. 다만 확장 시 대화형 검열 가능 |
| **Module 4** | `caffeine_weekly_report (LangChain + GPT + RAG)` | 매우 높음 | 검색 + 요약 기반 구조. 외부 DB, 사용자 로그 통합 가능 |
| **Module 5** | `coffee_recommendation (LightGBM Ranker)` | 중간 이상 | 벡터 DB, 사용자 피드백, 추천 로그 등 연동 가능 구조로 확장 여지 큼 |

## 적용 가능성 분석
- **MCP 적용에 적합한 모듈**
  - **Module 4: caffeine_weekly_report**
    - 외부 문서 검색 + 사용 이력 반영 + GPT 요약 처리

- **MCP 작용이 가능한 모듈**
  - **Module 5: coffee_recommendation**
    - 추천 시스템과 사용자 행동 로그, 외부 API를 통합하여 고도화된 추천 가능
  - **Module 2: real_time_coffee**
    - 웨어러블, 수면 앱 API 연동 시 현재 컨텍스트에 따라 판단 개선 가능

- **적용 적합도 낮음**
  - **Module 1, 3**
    - 단일 회귀 모델, 고정된 입력 → 예측 구조. 외부 도구 참조 필요성 낮음

## 종합 판단
**- Module 4는 적용 가능성이 있으나 LangChain + RAG 구조를 적용하기로 하여 이번 서비스에서 적용 제외**  <br>
**- Module 5 커피 추천 시스템은 자체 커피 관련 DB를 활용하여 외부 연동과의 필요성 적음**

---

# Module 4에 MCP를 적용해보는 예제
## Module 5 + 외부 음료 정보 기반 MCP 적용 예제

## 목적

사용자의 컨텍스트와 외부 음료 정보 API를 통합하여 더 똑똑한 커피/음료 추천을 제공하는 **Anthropic 스타일 MCP (Model Context Protocol)** 적용 


## 아키텍처 구성

```
[사용자 요청]
   ↓
[Context Manager (MCP)]
   ├─ 사용자 프로필 (PostgreSQL)
   ├─ 최근 음용 기록 (PostgreSQL)
   ├─ 벡터 유사 유저 검색 (Vector DB)
   └─ 외부 지식 연동 (음료 성분/카페인/칼로리 API)
       ↓
[Feature Builder]
   └─ 사용자 + 음료 + 외부 지식 융합 피처 생성
       ↓
[LightGBM Ranker]
       ↓
[Top-N 추천 결과]
```

## 외부 지식 예시 항목
- 브랜드 정보  
- 당도(g), 칼로리(kcal), 카페인(mg)  
- 주 성분 (성분 필터링 가능)  
- 음료 카테고리 (콜드브루, 라떼, 에너지드링크 등)


## 코드 예시
### 1. 외부 음료 정보 API 연동

```python
# external_knowledge.py
def get_beverage_info(beverage_id):
    response = requests.get(f"https://beverage-api.example.com/info?id={beverage_id}")
    if response.status_code == 200:
        return response.json()
    else:
        return {
            "sugar_g": None,
            "ingredients": [],
            "calories": None,
            "brand": "Unknown"
        }
```

### 2. 사용자 컨텍스트 구성

```python
# context_manager.py
def build_context(user_id):
    user_profile = db.get_user_profile(user_id)
    user_logs = db.get_recent_logs(user_id)
    similar_users = vector_db.search_similar_users(user_profile)
    return {
        "profile": user_profile,
        "logs": user_logs,
        "similar_users": similar_users
    }
```

### 3. 피처 구성

```python
# feature_builder.py
def construct_features(context, candidates):
    features = []
    for drink in candidates:
        beverage_info = get_beverage_info(drink["id"])
        features.append({
            "caffeine_mg": drink["caffeine_mg"],
            "sugar_g": beverage_info["sugar_g"],
            "calories": beverage_info["calories"],
            "is_favorite_brand": int(beverage_info["brand"] in context["profile"]["preferred_brands"]),
            "recent_total_caffeine": sum([log["caffeine"] for log in context["logs"]]),
            "similar_user_score": compute_similarity_score(drink, context["similar_users"])
        })
    return features
```

### 4. 추천 실행

```python
# recommendation_service.py
def recommend_beverage(user_id, candidates):
    context = build_context(user_id)
    feature_data = construct_features(context, candidates)
    scores = ranker_model.predict(feature_data)
    ranked = sorted(zip(candidates, scores), key=lambda x: -x[1])
    return [item[0] for item in ranked[:5]]
```

## MCP를 적용했을 때의 장점

- 외부 지식 기반 추천 강화 (카페인, 칼로리, 당분, 브랜드 등)
- 사용자 히스토리와 음료 성분(카페인) 정보를 MCP 구조로 융합
- 대화형 추천 시스템으로 확장 가능


## 적용했을 때의 가능한 기능

- **대화형 추천**: "카페인 높은 음료는 싫어요" → 실시간 필터링 반영  
- **건강 맞춤 추천**: 당뇨 사용자에게 저당 음료 우선 제공  
- **날씨 기반 추천**: 날씨 API 연동 → 여름엔 아이스 음료 우선 추천  
 
