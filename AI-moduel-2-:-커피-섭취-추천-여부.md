커피 추천 기능(`coffee_recommendation` 라우터)의 기술적인 특징

*   **기술 스택:** FastAPI 프레임워크를 사용하여 API 엔드포인트를 구현했습니다.
*   **요청 모델:** `Pydantic`의 `BaseModel`을 사용하여 `CoffeeRecommendationRequest` 요청 데이터 구조를 정의했습니다. 이 모델은 사용자 ID와 함께 성별, 나이, 키, 체중, 흡연 여부, 호르몬 피임약 복용 여부, 카페인 민감도, 현재 카페인 섭취량, 카페인 제한량, 수면 시 잔류 카페인 목표량, 현재 시간, 수면 시간 등 커피 추천 판단에 필요한 다양한 사용자 및 상황 정보를 포함합니다.
*   **응답 처리:** `make_response`라는 사용자 정의 함수를 사용하여 응답을 구성합니다. 이 함수는 상태(`status`), 메시지(`message`), 데이터(`data`), HTTP 상태 코드(`code`)를 인자로 받습니다. `make_response` 함수는 튜플 형태로 `(응답 본문 딕셔너리, 상태 코드)`를 반환하며, 라우터에서는 이 중 응답 본문만(`[0]`) 반환합니다.
*   **모델 활용:** `ai_project.models.coffee_recommendation.CoffeeRecommendationModel` 클래스를 사용하여 커피 추천 판단의 핵심 로직을 수행합니다. 라우터는 요청 데이터를 받아 이 모델의 `predict` 메소드를 호출하고 그 결과를 사용합니다.
*   **추천/판단 엔드포인트:** `/internal/ai/can_intake_caffeine` 엔드포인트 (POST)를 통해 현재 상태에서 추가 커피 섭취가 가능한지 여부를 판단하는 기능을 제공합니다. 원래는 `/coffee-recommendation/predict`로 계획되었을 수 있음을 주석을 통해 알 수 있습니다.
*   **입력 데이터 유효성 수동 체크:** Pydantic 모델에서 자동으로 유효성을 검사하는 것 외에, `request.caffeine_limit is None`과 같이 코드 내에서 특정 필수값 누락을 수동으로 체크하는 로직이 있습니다. 누락 시 HTTP 400 상태 코드와 함께 에러 응답을 반환합니다.
*   **예측 결과 활용:** `CoffeeRecommendationModel.predict` 메소드는 `can_drink`라는 키를 포함한 딕셔너리 형태의 결과를 반환하는 것으로 예상됩니다. 라우터는 이 `can_drink` 값 (True/False)을 기반으로 `caffeine_status`를 "Y" 또는 "N"으로 변환하여 응답 데이터에 포함시킵니다.
*   **예외 처리:** `try...except` 블록을 사용하여 `FileNotFoundError` (모델 파일 등을 찾지 못했을 경우 예상) 및 기타 예외를 처리하고, `make_response` 함수를 통해 클라이언트에게 에러 상태와 메시지를 포함한 응답을 반환합니다. 에러 발생 시 HTTP 500 상태 코드와 함께 특정 에러 코드(`resource_exhausted`)와 상세 메시지를 포함합니다.

요약하자면, 커피 추천 기능은 FastAPI 라우터를 통해 현재 사용자의 다양한 상태 및 과거 데이터, 그리고 카페인 제한량 등을 입력받아, 별도의 `CoffeeRecommendationModel` 클래스에 전달하여 추가 커피 섭취 가능 여부를 판단합니다. 판단 결과 ("Y" 또는 "N")와 사용자 ID를 포함하여 정해진 응답 형식으로 반환합니다. 데이터 유효성 검사 및 모델 호출, 응답 구성, 예외 처리를 라우터에서 담당하며, 특정 필수값에 대한 수동 검증 로직도 포함되어 있습니다.
