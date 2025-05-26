PDF 처리(`pdf_router`)와 주간 리포트 생성(`weekly_report_router`) 기능에 대한 기술적인 특징

**1. PDF 처리 기능 (`pdf_router`)**

*   **기술 스택:** FastAPI 프레임워크를 사용하여 API 엔드포인트를 구현했습니다.
*   **의존성 주입:** `FastAPI`의 `Depends`를 사용하여 `PDFService` 클래스의 인스턴스를 엔드포인트 함수에 주입받아 사용합니다. 이를 통해 서비스 로직과 라우터 로직을 분리하고 테스트 용이성을 높였습니다.
*   **요청 및 응답 모델:** Pydantic `BaseModel`을 사용하여 요청(`PDFRequest`) 및 응답(`PDFResponse`) 데이터의 구조를 정의하고 데이터 유효성 검사를 수행합니다.
*   **파일 경로 기반 처리:** `PDFRequest` 모델에 `file_path` 사용 : 파일 경로를 입력받아 해당 PDF 파일을 처리하는 방식으로 작동합니다..
*   **서비스 레이어 활용:** 실제 PDF 처리 로직은 `PDFService` 클래스에 위임되어 있습니다. 라우터는 요청을 받아 서비스 메소드를 호출하고 결과를 반환하는 역할만 합니다.
*   **예외 처리:** `try...except` 블록을 사용하여 파일이 없거나 처리 중 오류 발생 시 `HTTPException`을 발생시켜 클라이언트에게 적절한 HTTP 상태 코드 (404, 500)와 함께 오류 메시지를 전달합니다.
*   **로깅:** `logging` 모듈을 사용하여 요청 처리 과정 및 오류 발생 시 로그를 기록합니다.

* 흐름 요약:
사용자 요청 (file_path) -> pdf_router (요청 검증, PDFService 호출) -> PDFService (실제 PDF 처리) -> pdf_router (결과 받아 응답 구성) -> 사용자 응답 (PDFResponse 또는 에러)


**2. 주간 리포트 생성 기능 (`weekly_report_router`)**

*   **기술 스택:**  FastAPI 프레임워크를 사용합니다.
*   **의존성 주입:** `FastAPI`의 `Depends`를 사용하여 `WeeklyReportService` 클래스의 인스턴스를 주입받아 사용합니다.
*   **요청 및 응답 모델:** Pydantic `BaseModel`을 상속하는 여러 스키마(`CaffeineWeeklyReportRequest`, `CaffeineWeeklyReportResponse`, `BatchReportRequest`, `BatchReportResponse`, `ReportData`)를 정의하여 다양한 리포트 관련 요청 및 응답 데이터 구조를 관리합니다.
*   **단일 리포트 생성 엔드포인트 (`/caffeine_weekly_report`):**
    *   사용자의 커피 소비 데이터 (`user_id`, `period` 포함)를 입력받아 주간 카페인 소비 리포트를 생성합니다.
    *   요청 데이터를 딕셔너리로 변환하여 서비스 레이어에 전달합니다.
    *   서비스 메소드 (`generate_weekly_report`)를 호출하고, 결과에 따라 성공 응답 또는 500 HTTP 예외를 반환합니다.
    *   비동기(`async def`)로 구현되어 있어 I/O 바운드 작업(예: 데이터베이스 접근, 외부 API 호출) 중에도 다른 요청을 처리할 수 있습니다.
*   **배치 리포트 생성 엔드포인트 (`/caffeine_weekly_reports`):**
    *   여러 사용자에 대한 리포트 생성을 요청받습니다.
    *   `BackgroundTasks`를 사용하여 실제 리포트 생성 작업을 백그라운드에서 비동기적으로 실행합니다. 이를 통해 클라이언트는 요청을 보낸 즉시 응답을 받고, 리포트 생성 작업이 완료될 때까지 기다릴 필요가 없습니다.
    *   요청 수신 즉시 202 Accepted 상태 코드와 함께 성공 응답을 반환합니다.
    *   배치 작업의 결과는 `report_service.generate_reports_and_callback` 메소드 내에서 처리될 것으로 예상됩니다 (코드에 명시된 콜백 처리).
*   **서비스 레이어 활용:** 리포트 생성의 핵심 로직은 `WeeklyReportService`에 구현되어 있습니다.
*   **로깅:** 요청 처리 시작 시 로그를 기록합니다.
*   **UUID 사용 (주석 처리됨):** 배치 리포트 요청에 대해 `task_id`를 UUID로 생성하는 부분이 주석 처리되어 있습니다. 배치 작업 추적을 위해 활용될 수 있습니다.

* 흐름 요약:
단일 리포트: 사용자 요청 (user_id, period 등) -> weekly_report_router (/caffeine_weekly_report, 요청 검증, WeeklyReportService.generate_weekly_report 호출, 결과 대기) -> WeeklyReportService (리포트 생성 로직) -> weekly_report_router (결과 받아 응답 구성) -> 사용자 응답 (CaffeineWeeklyReportResponse 또는 에러)
배치 리포트: 사용자 요청 (list of users 등) -> weekly_report_router (/caffeine_weekly_reports, 요청 검증, BackgroundTasks에 WeeklyReportService.generate_reports_and_callback 추가) -> 사용자 응답 (HTTP 202, 요청 수신 확인) -> (백그라운드에서) WeeklyReportService (여러 리포트 생성 및 콜백 처리)

