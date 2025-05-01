
항목 | Prometheus | Jaeger
-- | -- | --
다루는 데이터 | 메트릭 (시계열 숫자) | 트레이스 (요청의 흐름)
데이터 예시 | CPU 사용률, 파드 상태, HTTP 요청 수 | A 요청이 백엔드 → AI → DB 순으로 1.5초 걸림
목적 | 시스템 리소스/상태 모니터링 | 요청 단위 병목 추적
시각화 도구 | Grafana | Jaeger UI or Grafana Tracing 패널
수집 방식 | pull 방식 (exporter에서 metric 수집) | push 방식 (애플리케이션에서 trace 전송)
예시 질문 | "지금 서버 CPU가 90% 넘었어?" | "이 API 요청이 왜 느리지?"

