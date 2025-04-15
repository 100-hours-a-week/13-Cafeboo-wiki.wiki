
## 목차
- [[유저 하루 최대 카페인 복용량 계산](https://claude.ai/chat/b1596dbd-941f-4b38-89af-b25a38e9c6fa#%EC%9C%A0%EC%A0%80-%ED%95%98%EB%A3%A8-%EC%B5%9C%EB%8C%80-%EC%B9%B4%ED%8E%98%EC%9D%B8-%EB%B3%B5%EC%9A%A9%EB%9F%89-%EA%B3%84%EC%82%B0)](#유저-하루-최대-카페인-복용량-계산)
- [[실시간 커피 권장](https://claude.ai/chat/b1596dbd-941f-4b38-89af-b25a38e9c6fa#%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%BB%A4%ED%94%BC-%EA%B6%8C%EC%9E%A5)](#실시간-커피-권장)
- [[사용자 입력 검열](https://claude.ai/chat/b1596dbd-941f-4b38-89af-b25a38e9c6fa#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9E%85%EB%A0%A5-%EA%B2%80%EC%97%B4)](#사용자-입력-검열)
- [[일주일 카페인 리포트 생성](https://claude.ai/chat/b1596dbd-941f-4b38-89af-b25a38e9c6fa#%EC%9D%BC%EC%A3%BC%EC%9D%BC-%EC%B9%B4%ED%8E%98%EC%9D%B8-%EB%A6%AC%ED%8F%AC%ED%8A%B8-%EC%83%9D%EC%84%B1)](#일주일-카페인-리포트-생성)
- [[커피 추천](https://claude.ai/chat/b1596dbd-941f-4b38-89af-b25a38e9c6fa#%EC%BB%A4%ED%94%BC-%EC%B6%94%EC%B2%9C)](#커피-추천)

## 유저 하루 최대 카페인 복용량 계산

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/predict_limit` |

### 요청 파라미터

#### Rule 기반 계산 시
```json
{
  "user_id": "peter123",
  "model_hint": "rule",
  "gender": "M",
  "age": 27,
  "weight": 75.1,
  "height": 177,
  "is_smoker": 1,
  "take_hormonal_contraceptive": 0,
  "caffeine_sensitivity": 67
}
```

#### ML 모델 사용 시
```json
{
  "user_id": "peter123",
  "model_hint": "ml",
  "gender": "M",
  "age": 27, 
  "height": 177,
  "weight": 75.1,
  "is_smoker": 1, 
  "take_hormonal_contraceptive": 0,
  "caffeine_sensitivity": 67,
  "total_caffeine_today": 382,
  "caffeine_intake_count": 3,
  "first_intake_hour": 9,
  "last_intake_hour": 17,
  "sleep_duration": 6.5,
  "sleep_quality": "bad"
}
```

### 필수 파라미터
- `user_id`: String
- `model_hint`: String
- `gender`: String
- `age`: Integer
- `weight`: Float
- `height`: Integer
- `is_smoker`: Integer
- `take_hormonal_contraceptive`: Integer
- `caffeine_sensitivity`: Integer

### 조건부 필수 파라미터 (ML 모델 선택 시)
- `total_caffeine_today`: Integer
- `caffeine_intake_count`: Integer
- `first_intake_hour`: Integer
- `last_intake_hour`: Integer
- `sleep_duration`: Float
- `sleep_quality`: String

### 응답

#### 200 OK
```json
{   
  "user_id": "peter123",
  "message": "success",
  "data": {
    "max_caffeine_mg": 300
  }
}
```

#### 400 Bad Request
```json
{
  "message": "invalid_request",
  "data": null
}
```

#### 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 실시간 커피 권장

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/can_intake_caffeine` |

### 요청 파라미터
```json
{
  "user_id": "peter123",
  "current_time": 15.5,
  "sleep_time": 21.5,
  "caffeine_limit": 450,
  "current_caffeine": 300,
  "caffeine_sensitivity": 67,
  "caffeine_left": 150
}
```

### 필수 파라미터
- `user_id`: String
- `current_time`: Float
- `sleep_time`: Float
- `caffeine_limit`: Integer
- `current_caffeine`: Integer
- `caffeine_sensitivity`: Integer
- `caffeine_left`: Integer

### 응답

#### 200 OK
```json
{   
  "message": "success",
  "data": {
    "caffeine-status": "지금 커피를 추가로 마시면 수면에 영향을 줄 수 있어요."
  }
}
```

#### 400 Bad Request
```json
{
  "message": "invalid_request",
  "data": null
}
```

#### 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 사용자 입력 검열

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/toxicity_detect` |

### 요청 파라미터
```json
{
  "text": "야 넌 진짜 못생겼어."
}
```

### 필수 파라미터
- `text`: String

### 응답

#### 200 OK
```json
{   
  "message": "success",
  "data": {
    "is_toxic": true,
    "label": "비하",
    "score": 0.91
  }
}
```

#### 400 Bad Request
```json
{
  "message": "invalid_request",
  "data": null
}
```

#### 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 일주일 카페인 리포트 생성

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/caffeine_weekly_report` |

### 요청 파라미터
```json
{
  "user_id": "peter123",
  "period": "2025-04-01 ~ 04-07",
  "avg_caffeine_per_day": 170,
  "recommended_daily_limit": 300,
  "percentage_of_limit": 57,
  "highlight_day_high": "수요일 (300mg)",
  "highlight_day_low": "금요일 (0mg)",
  "first_coffee_avg": "09:20",
  "last_coffee_avg": "16:45",
  "late_night_caffeine_days": 4,
  "over_100mg_before_sleep_days": 3
}
```

### 필수 파라미터
- `user_id`: String
- `period`: String
- `avg_caffeine_per_day`: Integer
- `recommended_daily_limit`: Integer
- `percentage_of_limit`: Integer
- `highlight_day_high`: String
- `highlight_day_low`: String
- `first_coffee_avg`: String
- `last_coffee_avg`: String
- `late_night_caffeine_day`: Integer
- `over_100mg_before_sleep_days`: Integer

### 응답

#### 200 OK
```json
{
  "user_id": "peter123",
  "message": "success",
  "data": {
    "user_id": "peter123",
    "report": "이번 주(4월 1일 ~ 4월 7일), 당신의 카페인 루틴은 안정적이고 균형 잡혀 있었어요..."
  }
}
```

#### 400 Bad Request
```json
{
  "message": "invalid_request",
  "data": null
}
```

#### 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 커피 추천

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/coffee_recommand` |

### 요청 파라미터

#### Cold Start 단계 (Rule 기반 추천)
```json
{
  "user_id": "peter123",
  "user_features": {
    "caffeine_sensitivity": 80,
    "average_sleep_duration": 5.5,
    "prefers_decaf": true
  }
}
```

#### LightGBM Ranker 사용 시
```json
{
  "user_id": "peter123",
  "candidate_coffees": [
    {
      "coffee_id": "C001",
      "type": "콜드브루",
      "caffeine_mg": 150,
      "flavor_profile": "산미",
      "is_decaf": false
    },
    {
      "coffee_id": "C002",
      "type": "라떼",
      "caffeine_mg": 120,
      "flavor_profile": "고소함",
      "is_decaf": false
    },
    {
      "coffee_id": "C003",
      "type": "디카페인 아메리카노",
      "caffeine_mg": 5,
      "flavor_profile": "깔끔함",
      "is_decaf": true
    }
  ],
  "user_features": {
    "gender": "M",
    "age": 27,
    "weight": 75.1,
    "is_smoker": 1,
    "caffeine_sensitivity": 67,
    "avg_intake_per_day": 2.5,
    "first_intake_hour": 9,
    "last_intake_hour": 17,
    "decaf_ratio": 0.2
  },
  "top_n": 3
}
```

### 응답

#### 200 OK
```json
{
  "user_id": "peter123",
  "recommend_coffee": [
    "디카페인 아메리카노",
    "콜드브루 디카페인",
    "허브 라떼"
  ]
}
```

### 비고
v2에서는 유저 데이터가 쌓이면 클러스터링을 통해 라벨링한 후, 유저 데이터를 x, 라벨을 y로 두고 모델을 훈련시켜 신규 유저의 데이터를 받아오면 맞는 라벨을 리턴합니다. 그러면 백엔드에서 같은 라벨을 가진 사람들을 조회해 TOP 3~5의 커피를 찾아 추천해줄 수 있습니다.

# 카페인 서비스 API 역할 및 연동 관계

## 유저 하루 최대 카페인 복용량 계산

### 역할
- 사용자의 신체 정보나 모델 힌트에 따라 **하루 최대 카페인 섭취 허용량을 계산**하여 제공함
- `rule` 기반이면 규칙 기반 계산을, 추후 ML 기반이면 모델 기반 추론을 사용 가능

### 연동 관계
- **Java 백엔드**에서 FastAPI AI 서버로 요청 전송
- FastAPI는 **Rule 엔진 또는 간단한 수치 모델**을 기반으로 계산 수행
- 결과를 JSON으로 응답 → Java 백엔드 → 사용자에게 전달됨
- 선택적으로 사용자 기준값은 DB 또는 Redis에 저장될 수 있음

## 실시간 커피 권장

### 역할
- 현재 시간과 수면 시간, 기존 카페인 섭취량을 고려하여 **추가 카페인 섭취 가능 여부**를 판단함
- 시간에 따른 카페인 대사 속도를 고려해 **카페인이 수면에 미치는 영향**을 예측

### 연동 관계
- **Java 백엔드**에서 현재 상태 데이터와 함께 FastAPI로 요청 전송
- FastAPI는 **카페인 대사 모델**을 기반으로 카페인 잔류량 계산
- 수면 시간까지 남은 시간과 카페인 민감도를 고려한 **권장 메시지** 생성
- 결과를 JSON으로 응답 → Java 백엔드 → 사용자에게 전달됨

## 사용자 입력 검열

### 역할
- 사용자가 작성한 문장이 **비속어, 혐오 표현, 공격성**을 포함하는지를 판단함
- 커뮤니티/게시판/채팅 등에서 콘텐츠 안전성을 위해 사전 필터링 용도로 사용

### 연동 관계
- **Java 백엔드**에서 FastAPI로 입력 문장을 POST
- FastAPI는 내부적으로 **KoBERT 또는 사전 학습된 텍스트 분류 모델** 사용
- 분류 결과 (`is_toxic`, `label`, `score`)를 포함한 JSON 응답 생성
- 결과는 Java 백엔드에서 클라이언트로 전달, 차단/허용 여부 판단에 활용

## 일주일 카페인 리포트 생성

### 역할
- 사용자의 일주일치 카페인 섭취 기록을 기반으로, **리듬/패턴/균형을 요약한 리포트 생성**
- 생성형 메시지를 통해 사용자가 자신의 루틴을 돌아볼 수 있도록 돕는 기능

### 연동 관계
- **Java 백엔드**에서 FastAPI 호출
- FastAPI는 **DB 또는 Redis에서 최근 일주일 섭취 이력** 조회
- 일정한 템플릿 혹은 LLM 기반 요약 모델을 통해 리포트 생성
- JSON 응답으로 요약 텍스트 제공 → Java → 유저에게 출력

## 커피 추천

### 역할
- 사용자 특성과 카페인 섭취 패턴을 분석하여 **개인화된 커피 추천** 제공
- 초기 사용자(Cold Start)는 규칙 기반으로, 이후에는 ML 기반 랭킹 모델로 진화

### 연동 관계
- **Java 백엔드**에서 사용자 특성 데이터와 후보 커피 목록 전달
- FastAPI는 방식에 따라:
  - **초기 사용자**: 간단한 규칙 기반 필터링 및 정렬
  - **충분한 데이터 확보 후**: LightGBM 같은 랭킹 모델 사용
- 결과는 추천 커피 리스트로 응답 → Java 백엔드 → 사용자에게 표시
- 추후 버전에서는 유저 클러스터링 통해 협업 필터링 방식 적용 가능