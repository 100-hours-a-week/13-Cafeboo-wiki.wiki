🔧 RESTful API 설계
1. 모델 기능 설명
입력값: 사용자 이름, 현재 카페인 섭취량, 체중, 시간대, 최근 수면 시간 등

출력값: 현재 섭취 비율 %, 경고 메시지, 추가 섭취 권장 여부

🛠️ API 엔드포인트 정의
📌 POST /api/v1/caffeine/predict
요청 (Request)

###json
POST /api/v1/caffeine/predict
Content-Type: application/json
