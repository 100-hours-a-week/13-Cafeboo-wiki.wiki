## ☕ AI 기반 카페인 서비스 API 명세

---

###  유저 하루 최대 카페인 복용량 계산

| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/max_amount` |
| **요청 예시** | `{ "user_id": "peter123", "model_hint": "rule" }` |
| **요청 파라미터** | `user_id: String (필수)`<br>`model_hint: String (필수)` |
| **200 응답** | `{ "message": "success", "data": { "max_caffeine_mg": 300 } }` |
| **400 응답** | `{ "message": "invalid_request", "data": null }` |
| **500 응답** | `{ "message": "internal_server_error", "data": null }` |

---

###  실시간 기반 간이 커피 리포트 출력

| 항목 | 내용 |
|------|------|
| **메서드** | GET |
| **엔드포인트** | `/internal/ai/caffeine_status?user_id=peter123` |
| **요청 파라미터** | `user_id: String (필수)` |
| **200 응답** | `{ "message": "success", "data": { "caffeine-status": "산미 매니아 노아님, 권장량의 62%를 섭취 중이에요. 지금은 휴식을 추천드려요." } }` |
| **400 응답** | `{ "message": "invalid_request", "data": null }` |
| **500 응답** | `{ "message": "internal_server_error", "data": null }` |

---

###  사용자 입력 검열

| 항목 | 내용 |
|------|------|
| **메서드** | POST |
| **엔드포인트** | `/internal/ai/toxicity_detect` |
| **요청 예시** | `{ "text": "야 넌 진짜 못생겼어." }` |
| **요청 파라미터** | `text: String (필수)` |
| **200 응답** | `{ "message": "success", "data": { "is_toxic": true, "label": "비하", "score": 0.91 } }` |
| **400 응답** | `{ "message": "invalid_request", "data": null }` |
| **500 응답** | `{ "message": "internal_server_error", "data": null }` |

---

###  일주일 카페인 리포트 생성

| 항목 | 내용 |
|------|------|
| **메서드** | GET |
| **엔드포인트** | `/internal/ai/caffeine_weekly_report?user_id=peter123` |
| **요청 파라미터** | `user_id: String (필수)` |
| **200 응답** | `{ "message": "success", "data": { "report": "이번 주(4월 1일 ~ 4월 7일), 당신의 카페인 루틴은 안정적이고 균형 잡혀 있었어요..." } }` |
| **400 응답** | `{ "message": "invalid_request", "data": null }` |
| **500 응답** | `{ "message": "internal_server_error", "data": null }` |


---

##  각 API의 역할 및 연동 관계

---

### `/internal/ai/max_amount`

####  역할
- 사용자의 신체 정보나 모델 힌트에 따라 **하루 최대 카페인 섭취 허용량을 계산**하여 제공함.
- `rule` 기반이면 규칙 기반 계산을, 추후 ML 기반이면 모델 기반 추론을 사용 가능.

####  연동 관계
- **Java 백엔드**에서 FastAPI AI 서버로 요청 전송
- FastAPI는 **Rule 엔진 또는 간단한 수치 모델**을 기반으로 계산 수행
- 결과를 JSON으로 응답 → Java 백엔드 → 사용자에게 전달됨
- (선택적으로 사용자 기준값은 DB 또는 Redis에 저장될 수 있음)

---

### `/internal/ai/caffeine_status`

####  역할
- 유저의 현재 카페인 잔량을 계산하고 **리포트 형식의 텍스트 메시지로 반환**함.
- 퍼센트 기반 분석과 함께 **개성 있는 닉네임 + 메시지로 표현**하는 UI 목적 API.

####  연동 관계
- **Java 백엔드**에서 FastAPI에 호출
- FastAPI는 **Redis에서 현재 시간 기준 카페인 섭취 기록**을 조회
- Rule 또는 내장 계산 로직을 통해 퍼센트 계산
- 자연어 형태의 템플릿 메시지 생성 후 반환
- Java 백엔드가 사용자에게 응답 전송

---

### `/internal/ai/toxicity_detect`

####  역할
- 사용자가 작성한 문장이 **비속어, 혐오 표현, 공격성**을 포함하는지를 판단함.
- 커뮤니티/게시판/채팅 등에서 콘텐츠 안전성을 위해 사전 필터링 용도로 사용

####  연동 관계
- **Java 백엔드**에서 FastAPI로 입력 문장을 POST
- FastAPI는 내부적으로 **KoBERT 또는 사전 학습된 텍스트 분류 모델** 사용
- 분류 결과 (`is_toxic`, `label`, `score`)를 포함한 JSON 응답 생성
- 결과는 Java 백엔드에서 클라이언트로 전달, 차단/허용 여부 판단에 활용

---

### `/internal/ai/caffeine_weekly_report`

####  역할
- 사용자의 일주일치 카페인 섭취 기록을 기반으로, **리듬/패턴/균형을 요약한 리포트 생성**
- 생성형 메시지를 통해 사용자가 자신의 루틴을 돌아볼 수 있도록 돕는 기능

####  연동 관계
- **Java 백엔드**에서 FastAPI 호출
- FastAPI는 **DB 또는 Redis에서 최근 일주일 섭취 이력** 조회
- 일정한 템플릿 혹은 LLM 기반 요약 모델을 통해 리포트 생성
- JSON 응답으로 요약 텍스트 제공 → Java → 유저에게 출력

---
