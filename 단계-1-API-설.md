🔧 RESTful API 설계
1. 모델 기능 설명
입력값: 사용자 이름, 현재 카페인 섭취량, 체중, 시간대, 최근 수면 시간 등

출력값: 현재 섭취 비율 %, 경고 메시지, 추가 섭취 권장 여부

🛠️ API 엔드포인트 정의
📌 POST /api/v1/caffeine/predict
요청 (Request)

요청

**json

`POST /api/v1/caffeine/predict
Content-Type: application/json`


`  
{
  "user_id": "user_1234",
  "username": "산미 매니아 노아님",
  "caffeine_intake_mg": 247,
  "recommended_max_mg": 400,
  "weight_kg": 60,
  "last_sleep_hours": 5,
  "current_time": "2025-04-13T21:00:00+09:00"
}`


**응답
`{
  "user_id": "user_1234",
  "intake_ratio_percent": 61.75,
  "status_message": "권장량 62%를 섭취 중이에요.",
  "recommendation": "지금 커피를 추가로 마시면 수면에 영향을 줄 수 있어요.",
  "severity_level": "warning",   // info, warning, danger
  "ok_to_drink_more": false
}`

