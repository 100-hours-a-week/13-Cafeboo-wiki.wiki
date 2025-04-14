## ☕ AI 기반 카페인 서비스 API 명세

---

### ✅ 유저 하루 최대 카페인 복용량 계산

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

### ✅ 실시간 기반 간이 커피 리포트 출력

| 항목 | 내용 |
|------|------|
| **메서드** | GET |
| **엔드포인트** | `/internal/ai/caffeine_status?user_id=peter123` |
| **요청 파라미터** | `user_id: String (필수)` |
| **200 응답** | `{ "message": "success", "data": { "caffeine-status": "산미 매니아 노아님, 권장량의 62%를 섭취 중이에요. 지금은 휴식을 추천드려요." } }` |
| **400 응답** | `{ "message": "invalid_request", "data": null }` |
| **500 응답** | `{ "message": "internal_server_error", "data": null }` |

---

### ✅ 사용자 입력 검열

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

### ✅ 일주일 카페인 리포트 생성

| 항목 | 내용 |
|------|------|
| **메서드** | GET |
| **엔드포인트** | `/internal/ai/caffeine_weekly_report?user_id=peter123` |
| **요청 파라미터** | `user_id: String (필수)` |
| **200 응답** | `{ "message": "success", "data": { "report": "이번 주(4월 1일 ~ 4월 7일), 당신의 카페인 루틴은 안정적이고 균형 잡혀 있었어요..." } }` |
| **400 응답** | `{ "message": "invalid_request", "data": null }` |
| **500 응답** | `{ "message": "internal_server_error", "data": null }` |
