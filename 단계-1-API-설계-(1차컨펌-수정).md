
## 목차
- [유저 하루 최대 카페인 복용량 계산]
- [실시간 커피 권장]
- [사용자 입력 검열]
- [일주일 카페인 리포트 생성]
- [커피 추천]


## 공통 정보
| 항목 | 내용 |
|------|------|
| **엔드포인트 규칙** | 내부 시스템간 호출용 엔드포인트는 /internal/* 로 시작한다|
| **API 호출구조** | 사용자 요청은 Java 백엔드에서 처리되며, 필요시 FastAPI 기반 AI 서버에 내부 요청을 전송해 추론 결과를 받아온다.|
| **통신 흐름** | 사용자 -> Java백엔드(API 요청) -> FastAPI AI 서버(내부 추론 요청) -> Java 백엔드(응답 가공) -> 사용자|


## 유저 하루 최대 카페인 복용량 계산

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/predict_limit` |


### 역할
- 사용자의 신체 정보나 모델 힌트에 따라 **하루 최대 카페인 섭취 허용량을 계산하여 제공함
- `rule` 기반이면 규칙 기반 계산을, 추후 ML 기반이면 모델 기반 추론을 사용 가능

### 연동 관계
- 사용자의 상태정보가 변경될때 호출된다.
- 예: 유저가 몸무게 정보를 변경했을 경우.
 

### 요청 파라미터

#### Rule 기반 계산 시 (MVP 적용 모델)
```json
{
  "user_id": "peter123",
  "gender": "M",
  "age": 27,
  "weight": 75.1,
  "height": 177,
  "is_smoker": 1,
  "take_hormonal_contraceptive": 0,
  "caffeine_sensitivity": 67
}
```
* 25-05-10 update : "model_hint": "rule" 삭제


#### ML 모델 사용 시
```json
{
  "user_id": "peter123",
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
* 25-05-10 update : "model_hint": "ml" 삭제

### 필수 파라미터
- `user_id`: String
- `gender`: String
- `age`: Number(Integer)
- `weight`: Number(Float)
- `height`: Number(Integer)
- `is_smoker`: Number(Integer)
- `take_hormonal_contraceptive`: Number(Integer)
- `caffeine_sensitivity`: Number(Integer)

### 조건부 필수 파라미터 (ML 모델 선택 시)
- `total_caffeine_today`: Number(Integer)
- `caffeine_intake_count`: Number(Integer)
- `first_intake_hour`: Number(Integer)
- `last_intake_hour`: Number(Integer)
- `sleep_duration`: Number(Float)
- `sleep_quality`: String

### 응답

#### 200 OK
```json
{ "status": "success",  
  "message": "유저에게 맞는 최대 카페인량이 계산되었습니다.",
  "data": {
    "user_id": "peter123",
    "max_caffeine_mg": 300
  }
}
```

#### 400 Bad Request
```json
{
  "status": "error",
  "message": "잘못된 요청입니다.",
  "data": {
    "code": "invalid_request",
    "detail": "필수 파라미터 'age'가 누락되었습니다."
  }
}

```

#### 500 Internal Server Error
```json
{
  "status": "error",
  "message": "서버 내부 오류가 발생했습니다.",
  "data": {
    "code": "internal_server_error",
    "detail": "모델을 로드하는 과정에서 오류가 발생했습니다."
  }
}
```

## 실시간 커피 권장

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/can_intake_caffeine` |

### 역할
- 현재 시간과 수면 시간, 기존 카페인 섭취량을 고려하여 **추가 카페인 섭취 가능 여부**를 판단함

### 연동 관계
- 사용자가 음료를 추가 했을때 호출된다.
- 예: 빽다방 아메리카노 s사이즈 추가.
- 사용자가 신체 정보를 변경했을경우 호출된다.
- 예: 임신정보 변경.
- 백엔드 서버에서 응답을 받은뒤 가공을 통해 사용자에게 제공.


### 요청 파라미터
```json
{
  "user_id": "peter123",
  "current_time": 15.5,
  "sleep_time": 21.5,
  "caffeine_limit": 450,
  "current_caffeine": 300,
  "caffeine_sensitivity": 67,
  "caffeine_left": 150,
  "target_residual_at_sleep": 50.0,
  "residual_at_sleep": 38.7,
  "gender": "M",
  "age": 27,
  "weight": 75.1,
  "height": 177,
  "is_smoker": 1,
  "take_hormonal_contraceptive": 0
 
}
```

### 필수 파라미터
- `user_id`: String
- `current_time`: Number(Float)
- `sleep_time`: Number(Float)
- `caffeine_limit`: Number(Integer)
- `current_caffeine`: Number(Integer)
- `caffeine_sensitivity`: Number(Integer)
- `caffeine_left`: Number(Integer)
- `user_id`: String
- `model_hint`: String
- `gender`: String
- `age`: Number(Integer)
- `weight`: Number(Float)
- `height`: Number(Integer)
- `is_smoker`: Number(Integer)
- `take_hormonal_contraceptive`: Number(Integer)
- `caffeine_sensitivity`: Number(Integer)
- `target_residual_at_sleep`: Number(Float),
- `residual_at_sleep`: Number(Float)

* 25-05-10 update : - `planned_caffeine_intake`: Number(Integer) 항목 삭제

### 응답

#### 200 OK
```json

{ "status": "success",  
  "message": "추가 커피 섭취 가능여부가 생성되었습니다.",
  "data": {
    "user_id": "peter123",
    "caffeine_status": "N"
  }
}
```

#### 400 Bad Request
```json
{
  "status": "error",
  "message": "잘못된 요청입니다.",
  "data": {
    "code": "invalid_request",
    "detail": "필수 파라미터 'caffeine_limit'이 누락되었습니다."
  }
}
```

#### 500 Internal Server Error
```json
{
  "status": "error",
  "message": "서버 내부 오류가 발생했습니다.",
  "data": {
    "code": "resource_exhausted",
    "detail": "컴퓨팅 리소스 부족으로 AI 추론을 완료할 수 없었습니다."
  }
}
```


## 사용자 입력 검열

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/toxicity_detect` |

### 역할
- 사용자가 작성한 문장이 **비속어, 혐오 표현, 공격성**을 포함하는지를 판단함
- 커뮤니티/게시판/채팅 등에서 콘텐츠 안전성을 위해 사전 필터링 용도로 사용

### 연동 관계
- 사용자가 채팅 또는 게시글을 작성할 때, 백엔드 서버는 우선 키워드 기반 필터링을 수행한 후 AI 서버에 본 API를 호출한다.
- AI 서버는 문장의 비속어, 공격적 표현, 혐오 표현 정도를 분석하여 백엔드에 반환한다.
- 백엔드는 응답값을 바탕으로 콘텐츠 생성/등록을 허용하거나 차단하며, 서비스 정책에 따라 메시지 안내를 할 수 있다.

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
{ "status": "success",  
  "message": "혐오표현 검열을 완료했습니다.",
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
  "status": "error",
  "message": "잘못된 요청입니다.",
  "data": {
    "code": "invalid_request",
    "detail": "필수 파라미터 'text'가 누락되었습니다."
  }
}
```

#### 500 Internal Server Error
```json
{
  "status": "error",
  "message": "서버 내부 오류가 발생했습니다.",
  "data": {
    "code": "memory_limit_exceeded",
    "detail": "대량의 동시 요청으로 인해 서버 메모리가 부족합니다. 잠시 후 다시 시도해 주세요."
  }
}
```

## 일주일 카페인 리포트 생성

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/caffeine_weekly_report` |


### 역할
- 사용자의 일주일치 카페인 섭취 기록을 기반으로, **리듬/패턴/균형을 요약한 리포트 생성**
- 생성형 메시지를 통해 사용자가 자신의 루틴을 돌아볼 수 있도록 돕는 기능

### 연동 관계
- 사용자의 요청 없이 **백엔드 서버에서 배치 작업으로 주기적으로 호출**된다.
- 백엔드는 각 사용자의 최근 일주일간 카페인 섭취 데이터를 수집하여 AI 서버에 전달한다.
- AI 서버는 해당 데이터를 기반으로 **루틴의 리듬/패턴/균형을 분석하고**, 요약된 자연어 리포트를 생성하여 반환한다.
- 생성된 리포트는 백엔드에서 저장되며, 사용자 홈 또는 리포트 탭을 통해 조회할 수 있다.

### 요청 파라미터
```json
{
  "callback_url": "https://example.com/callback",
  "users": [
    {
      "user_id": "peter123",
      "data": {
        "period": "2025-04-01 ~ 04-07",
        "avg_caffeine_per_day": 170,
        "recommended_daily_limit": 300,
        "percentage_of_limit": 57,
        "highlight_day_high": "Wed",
        "highlight_day_low": "Fri",
        "first_coffee_avg": "09:20",
        "last_coffee_avg": "16:45",
        "late_night_caffeine_days": 4,
        "over_100mg_before_sleep_days": 3
      }
    },
    {
      "user_id": "anna456",
      "data": {
        "period": "2025-04-01 ~ 04-07",
        "avg_caffeine_per_day": 120,
        "recommended_daily_limit": 250,
        "percentage_of_limit": 48,
        "highlight_day_high": "Tue",
        "highlight_day_low": "Sun",
        "first_coffee_avg": "10:00",
        "last_coffee_avg": "15:30",
        "late_night_caffeine_days": 2,
        "over_100mg_before_sleep_days": 1
      }
    }
  ]
}

```

### 필수 파라미터
- `user_id`: String
- `period`: String
- `avg_caffeine_per_day`: Number(Integer)
- `recommended_daily_limit`: Number(Integer)
- `percentage_of_limit`: Number(Integer)
- `highlight_day_high`: String
- `highlight_day_low`: String
- `first_coffee_avg`: String
- `last_coffee_avg`: String
- `late_night_caffeine_day`: Number(Integer)
- `over_100mg_before_sleep_days`: Number(Integer)

### 응답

#### 200 OK
```json
{ "status": "success",  
  "message": "리포트 생성을 완료했습니다.",
  "data": {
    "user_id": "peter123",
    "report": "이번 주(4월 1일 ~ 4월 7일), 당신의 카페인 루틴은 안정적이고 균형 잡혀 있었어요..."
  }
}
```

#### 400 Bad Request
```json
{
  "status": "error",
  "message": "잘못된 요청입니다.",
  "data": {
    "code": "invalid_request",
    "detail": "필수 파라미터 'percentage_of_limit'가 누락되었습니다."
  }
}
```

#### 500 Internal Server Error
```json
{
  "status": "error",                            
  "message": "서버 내부 오류가 발생했습니다.", 
  "data": {
    "code": "resource_exhausted",
    "detail": "컴퓨팅 리소스 부족으로 AI 추론을 완료할 수 없었습니다. 입력된 데이터의 양을 줄이거나 나중에 다시 시도해주세요."
  }
}
```

## 커피 추천

### 기본 정보
| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/coffee_recommend` |


### 역할
- 사용자 특성과 카페인 섭취 패턴을 분석하여 **개인화된 커피 추천** 제공
- 초기 사용자(Cold Start)는 규칙 기반으로, 이후에는 ML 기반 랭킹 모델로 진화

### 연동 관계
- 사용자가 홈 화면에 진입했을 때 추천 커피를 실시간 제공하기 위해, 백엔드에서 필요시에 AI 서버에 요청하여 추천 결과를 미리 생성한다
- 생성된 결과를 db에 미리 저장해두고 사용자 홈 진입시 빠르게 조회된다
- 초반에는 rule기반, 추후에는 클러스터링을 통해 추천을 제공한다(고도화시 Ranker 모델 적용)




### 요청 파라미터

#### Cold Start 단계 (Rule 기반 추천)
```json
{
  "user_id": "peter123",
  "user_features": {
    "caffeine_sensitivity": 80,
    "average_sleep_duration": 5.5,
    "drink_frequency": ["아메리카노", "라떼", "콜드브루"]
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

### 필수 파라미터
Rule기반일때
- `user_id`: String
- `user_features.caffeine_sensitivity`: Number(Integer)
- `user_features.average_sleep_duration`: Number(Float)
- `user_features.drink_frequency`: Array<String>





### 응답

#### 200 OK
```json
{ "status": "success",  
  "message": "커피 추천이 완료되었습니다.",
  "data": {
    "user_id": "peter123",
    "recommend_coffee": [
      "디카페인 아메리카노",
      "콜드브루 디카페인",
      "허브 라떼"
    ]
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "message": "잘못된 요청입니다.",
  "data": {
    "code": "invalid_request",
    "detail": "필수 파라미터 'last_intake_hour'가 누락되었습니다."
  }
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "message": "커피 추천에 실패했습니다.",
  "data": {
    "code": "recommendation_failed",
    "detail": "AI 추천 서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요."
  }
}
```


