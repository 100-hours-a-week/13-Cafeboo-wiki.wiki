
항목 | Prometheus | Jaeger
-- | -- | --
다루는 데이터 | 메트릭 (시계열 숫자) | 트레이스 (요청의 흐름)
데이터 예시 | CPU 사용률, 파드 상태, HTTP 요청 수 | A 요청이 백엔드 → AI → DB 순으로 1.5초 걸림
목적 | 시스템 리소스/상태 모니터링 | 요청 단위 병목 추적
시각화 도구 | Grafana | Jaeger UI or Grafana Tracing 패널
수집 방식 | pull 방식 (exporter에서 metric 수집) | push 방식 (애플리케이션에서 trace 전송)
예시 질문 | "지금 서버 CPU가 90% 넘었어?" | "이 API 요청이 왜 느리지?"



요소 | 도구 | 설명
-- | -- | --
쿠버네티스 리소스 | Prometheus | 파드, 컨테이너, 네임스페이스 리소스 등
AWS 자원 (EC2, RDS 등) | CloudWatch | 인프라 상태, 네트워크, 로드밸런서 등
로그 | Loki + FluentBit / CloudWatch Logs | 선택적 로그 집계
알림 | AlertManager / CloudWatch Alarm | 메트릭 기반 경보
시각화 | Grafana (CloudWatch 플러그인 사용) | 둘 다 조회 가능

