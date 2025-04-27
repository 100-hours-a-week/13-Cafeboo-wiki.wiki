# 유저 도메인 테크스펙

<br>

---

# **배경 (Background)**

- 사용자 관리 기능을 명확하게 정의하고, 서비스 내 사용자 정보 저장, 수정, 조회에 대한 일관된 구조를 제공한다.

<br>

---

# **목표가 아닌 것 (Non-goals) (Optional)**

- 로그인 인증 로직 자체는 이 문서의 범위에 포함되지 않음 (별도 인증 도메인 테크스펙 참조)
- 사용자 프로필 이미지 업로드와 같은 파일 저장 기능은 이번 스펙에 포함되지 않음

<br>

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **API 명세 (API Specifications)**

- 목차:
    - [회원가입](#회원가입)
    - [유저 건강 정보 조회](#유저-건강-정보-조회)
    - [유저 건강 정보 저장](#유저-건강-정보-저장)
    - [유저 건강 정보 수정](#유저-건강-정보-수정)
    - [유저 카페인 정보 조회](#유저-카페인-정보-조회)
    - [유저 카페인 정보 저장](#유저-카페인-정보-저장)
    - [유저 카페인 정보 수정](#유저-카페인-정보-수정)
    - [유저 알림 설정 조회](#유저-알림-설정-조회)
    - [유저 알림 설정 저장](#유저-알림-설정-저장)
    - [유저 알림 설정 수정](#유저-알림-설정-수정)
    

---

### 회원가입

- 신규 사용자를 생성 (자체 로그인 기반 또는 OAuth 이후)
- API 명세:
    - `POST /api/users`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/users`
    
- 권한
    - 모든 사용자
    
- 구현 상세:
    - 요청 (Request Body):
    
    ```jsx
    {
      "email": "user@example.com",
      "password": "Password123!",
      "nickname": "카페지기"
    }
    
    ```
    
    | 필드 | 타입 | 필수 | 설명 |
    | --- | --- | --- | --- |
    | email | string | ✅ | 이메일 형식 유효성 검증 필요 |
    | password | string | ✅ | 최소 8자 이상, 복잡도 검사 |
    | nickname | string | ✅ | 중복 불가, 최대 20자 |

- 처리 로직:
    1. **요청 Body 파싱 및 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - `email`, `password`, `nickname` 필드가 필수적으로 포함되어 있는지 확인합니다.
        - 각 필드의 유효성을 검증합니다.
            - **이메일:** 정규 표현식을 사용하여 이메일 형식인지 확인합니다.
            - **비밀번호:** 길이 (최소 8자 이상) 및 문자 조합 (영문, 숫자, 특수문자 포함 여부)을 검사합니다.
            - **닉네임:** 길이 (최대 20자)를 확인하고, 금지어 목록을 필터링합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    2. **중복 체크:**
        - `users` 테이블에서 요청 Body의 `email` 또는 `nickname`과 동일한 값이 존재하는지 확인합니다.
        - 이미 사용 중인 이메일 또는 닉네임이 발견되면 `409 Conflict` 상태 코드와 함께 중복 정보를 담은 응답을 반환합니다.
    3. **비밀번호 해싱:**
        - 안전한 암호화 알고리즘 (예: bcrypt)을 사용하여 요청 Body의 `password`를 해싱합니다.
    4. **사용자 정보 저장:**
        - 트랜잭션을 시작합니다.
        - 해싱된 비밀번호와 함께 요청 Body의 `email`, `nickname` 등의 사용자 정보를 `users` 테이블에 새로운 레코드로 INSERT합니다.
        - 트랜잭션을 커밋합니다.
    5. **성공 응답:**
        - 사용자 정보 생성이 성공적으로 완료되면 `201 Created` 상태 코드와 함께 새로 생성된 사용자의 고유 ID (`userId`)를 응답 Body에 담아 반환합니다.
    6. **오류 처리:**
        - 데이터베이스 오류 등으로 트랜잭션 처리 중 실패하면 트랜잭션을 롤백하고 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    
    - **트랜잭션 관리**
        - 회원 정보 생성은 이메일 중복 체크, 닉네임 중복 체크, 비밀번호 해싱, 데이터베이스 저장 등의 여러 단계를 포함하는 원자적인 작업입니다. 따라서 이 모든 과정은 하나의 트랜잭션으로 묶여 처리되어야 합니다. 오류 발생 시 모든 변경 사항을 롤백하여 데이터의 일관성을 유지해야 합니다.
    - **인덱스**
        - `users` 테이블의 `email` 컬럼과 `nickname` 컬럼에는 **Unique Index**를 설정해야 합니다. 이는 다음과 같은 목적을 가집니다.
            - **데이터 무결성 유지:** 동일한 이메일 주소나 닉네임을 가진 사용자가 실수로 여러 번 등록되는 것을 방지합니다.
            - **중복 조회 성능 향상:** 이메일 또는 닉네임으로 사용자를 검색하는 쿼리의 성능을 최적화합니다.
    - **보안 고려 사항**
        - **비밀번호 암호화:** 강력한 해싱 알고리즘(예: bcrypt, Argon2)을 사용하여 비밀번호를 안전하게 암호화해야 합니다.
        - **입력 유효성 검증:** 서버 측에서도 철저한 입력 유효성 검증을 수행하여 악의적인 데이터 삽입을 방지해야 합니다.
        - **CSRF 방지:** 자체 로그인 방식을 사용하는 경우 CSRF (Cross-Site Request Forgery) 공격을 방지하기 방법을 고려해야 합니다.

---

### 유저 건강 정보 조회 API

- API 명세
    - `GET /api/users/{userId}/health`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/users/{userId}/health`
    - **Path Parameter:**
        - `userId`: (필수) 조회하고자 하는 사용자의 고유 ID
    
- 권한:
    - 인증된 사용자 (본인 정보만 접근 가능)
    
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 쿼리 파라미터: X
    
- 처리 로직
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`가 일치하는지 확인합니다. 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    2. **유저 건강 정보 조회:**
        - URL Path 파라미터 `{userId}`에 해당하는 사용자의 건강 정보를 `userHealthInfo` 테이블에서 조회합니다.
    3. **결과 반환:**
        - 해당 `userId`로 건강 정보가 조회되지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - 건강 정보가 성공적으로 조회되면 `200 OK` 상태 코드와 함께 조회된 건강 정보를 JSON 형식으로 응답 Body에 담아 반환합니다.
    4. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류 발생 시 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
        

---

### 유저 건강 정보 저장

- API 명세
    - `POST /api/users/{userId}/health`
    - Path Parameter:
        - `userId` : 건강 정보를 저장하고자 하는 사용자의 고유 ID

- 권한
    - 인증된 사용자 (본인 정보만 접근 가능)
    
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```jsx
    {
      "gender": "F",
      "age": 24,
      "height": 165,
      "weight": 50.0,
      "isPregnant": "N",
      "isTakingBirthPill": "N",
      "isSmoking": "Y",
      "hasLiverDisease": "N",
      "sleepTime": "22:00",
      "wakeUpTime": "07:00"
    }
    ```
    
- 처리 로직
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`가 일치하는지 확인합니다. 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    2. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - 각 필드의 유효성을 검증합니다.
            - `height`: 100 ~ 250 사이의 정수인지 확인합니다.
            - `weight`: 0보다 큰 실수인지 확인합니다.
            - `sleepTime`: "HH:MM" 형식인지 정규 표현식 등을 사용하여 확인합니다.
            - `wakeUpTime`: "HH:MM" 형식인지 정규 표현식 등을 사용하여 확인합니다.
            - `gender`: "M" 또는 "F" 값인지 확인합니다.
            - `isPregnant`, `isTakingBirthPill`, `isSmoking`, `hasLiverDisease`: "Y" 또는 "N" 값인지 확인합니다.
            - `age`: 0 이상의 정수인지 확인합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    3. **기존 건강 정보 존재 여부 확인:**
        - `userHealthInfo` 테이블에서 URL Path 파라미터 `{userId}`에 해당하는 건강 정보가 이미 존재하는지 조회합니다.
        - 존재한다면 `409 Conflict` 상태 코드를 반환합니다.
    4. **건강 정보 저장:**
        - 유효성 검증을 통과하고, 기존 정보가 없다면 요청 Body의 데이터를 기반으로 `userHealthInfo` 테이블에 새로운 레코드를 INSERT합니다. 이때, URL Path의 `{userId}`를 외래 키로 연결해야 합니다.
    5. **성공 응답:**
        - 건강 정보가 성공적으로 저장되면 `201 Created` 상태 코드와 함께 저장된 `userId`를 응답 Body에 담아 반환합니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 데이터베이스 오류 등으로 저장에 실패하면 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    
    - **데이터베이스 모델 고려 사항**
        - `userHealthInfo`  테이블은 `userId`를 외래 키로 가지며, `users` 테이블과 연결되어야 합니다.
        - `userId` 컬럼에는 Unique 제약 조건을 추가하여 한 명의 사용자당 하나의 건강 정보만 저장할 수 있도록 설계하는 것을 고려해볼 수 있습니다. (현재 API 로직은 존재 시 Conflict를 반환하므로 Unique 제약 조건이 데이터 무결성 유지에 도움이 될 수 있습니다.)
    - **보안 고려 사항**
        - **본인 정보 접근 제한:** 토큰 기반 인증을 통해 요청한 사용자가 자신의 건강 정보에만 저장할 수 있도록 철저히 검증해야 합니다.
        - **민감 정보 보호:** 건강 정보는 민감한 개인 정보에 해당하므로, 전송 시 HTTPS를 사용하여 암호화하고, 서버 측에서도 안전하게 관리해야 합니다.
    

---

### 유저 건강 정보 수정

- API 명세:
    - `PATCH /api/users/{userId}/health`
    - **HTTP Method:** `PATCH`
    - **API Endpoint:** `/api/users/{userId}/health`
    - Path Parameter:
        - `userId` : 수정하고자 하는 사용자의 고유 ID
        
- 권한:
    - 인증된 사용자 (본인 정보만 접근 가능)
    
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```jsx
    {
      "gender": "F",
      "age": 24,
      "height": 165,
      "weight": 50.0,
      "isPregnant": "N",
      "isTakingBirthPill": "N",
      "isSmoking": "Y",
      "hasLiverDisease": "N",
      "sleepTime": "22:00",
      "wakeUpTime": "07:00"
    }
    ```
    
    - 위의 필드 중, 변경이 일어난 필드만 포함
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
        - URL Path 파라미터 `{user_id}`와 토큰에서 추출한 `userId`가 일치하는지 확인합니다. 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    2. **유저 건강 정보 존재 여부 확인:**
        - `user_health` 테이블에서 URL Path 파라미터 `{user_id}`에 해당하는 건강 정보가 존재하는지 조회합니다.
        - 존재하지 않는다면 `404 Not Found` 상태 코드를 반환합니다.
    3. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - 수정이 요청된 필드에 대해 유효성 검증을 수행합니다.
            - `height`: 제공된 경우 100 ~ 250 사이의 정수인지 확인합니다.
            - `weight`: 제공된 경우 0보다 큰 실수인지 확인합니다.
            - `sleepTime`: 제공된 경우 "HH:MM" 형식인지 정규 표현식 등을 사용하여 확인합니다.
            - `wakeUpTime`: 제공된 경우 "HH:MM" 형식인지 정규 표현식 등을 사용하여 확인합니다.
            - `gender`: 제공된 경우 "M" 또는 "F" 값인지 확인합니다.
            - `isPregnant`, `isTakingBirthPill`, `isSmoking`, `hasLiverDisease`: 제공된 경우 "Y" 또는 "N" 값인지 확인합니다.
            - `age`: 제공된 경우 0 이상의 정수인지 확인합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    4. **건강 정보 업데이트:**
        - 유효성 검증을 통과했다면, 요청 Body에 포함된 필드만 사용하여 `userHealthInfo` 테이블에서 해당 `{userId}`의 레코드를 업데이트합니다.
    5. **성공 응답:**
        - 건강 정보가 성공적으로 업데이트되면 `200 OK` 상태 코드를 반환합니다. 응답 Body에는 업데이트된 `userId` 또는 전체 수정된 건강 정보 객체를 포함할 수 있습니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 데이터베이스 오류 등으로 업데이트에 실패하면 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    
    - **데이터베이스 모델 고려 사항**
        - `userHealthInfo` 테이블은 `userId`를 외래 키로 가지며, `users` 테이블과 연결되어야 합니다.
    - **보안 고려 사항**
        - **본인 정보 접근 제한:** 토큰 기반 인증을 통해 요청한 사용자가 자신의 건강 정보만 수정할 수 있도록 철저히 검증해야 합니다.
        - **민감 정보 보호:** 건강 정보는 민감한 개인 정보에 해당하므로, 전송 시 HTTPS를 사용하여 암호화하고, 서버 측에서도 안전하게 관리해야 합니다.
        

---

### 유저 카페인 정보 조회

- API 명세:
    - `GET /api/users/{userId}/caffeine`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/users/{userId}/caffeine`
    - **Path Parameter:**
        - `userId`: (필수) 카페인 정보를 조회할 사용자의 고유 ID
- 권한:
    - 로그인을 통해 인증된 사용자 (본인 정보만 접근 가능)
    - 관리자 권한

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 쿼리 파라미터: X

- 처리 로직:
    1. **사용자 인증 및 권한 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId` 및 사용자 역할 (일반 사용자 또는 관리자) 정보를 추출합니다.
        - URL Path 파라미터 `{userId` `}`와 토큰에서 추출한 `userId`를 비교합니다.
            - 일반 사용자인 경우, 두 `userId`가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
            - 관리자인 경우, `userId` 비교 없이 다음 단계로 진행할 수 있습니다.
    2. **카페인 섭취 기록 조회:**
        - `CaffeineIntake` 테이블에서 URL Path 파라미터 `{userId` `}`와 일치하는 `userId`를 가진 모든 기록을 조회합니다.
    3. **결과 반환:**
        - 조회된 기록이 없으면 `404 Not Found` 상태 코드를 반환합니다.
        - 조회된 기록이 있으면 `200 OK` 상태 코드와 함께 JSON 형식으로 해당 유저의 카페인 섭취 기록 목록을 응답 Body에 담아 반환합니다.
    4. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류 발생 시 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    
    - **데이터베이스 모델 고려 사항**
        - `CaffeineIntake` 테이블은 `userId`를 외래 키로 가지며, `users` 테이블과 연결되어야 합니다.
    - **보안 고려 사항**
        - **본인 정보 접근 제한:** 일반 사용자는 자신의 카페인 섭취 기록만 조회할 수 있도록 철저히 검증해야 합니다.
        - **관리자 권한 관리:** 관리자 권한은 신중하게 관리되어야 하며, 필요한 경우에만 부여해야 합니다.
        - **민감 정보 보호:** 카페인 섭취 기록 자체는 민감 정보가 아닐 수 있지만, 사용자의 활동 기록이므로 안전하게 관리해야 합니다. 전송 시 HTTPS를 사용하는 것이 좋습니다.

---

### 유저 카페인 정보 저장

- API 명세:
    - `POST /api/users/{userId}/caffeine`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/users/{userId}/caffeine`
    - **Path Parameter:**
        - `userId`: (필수) 카페인 정보를 저장할 사용자의 고유 ID
        
- 권한:
    - 로그인을 통해 인증된 사용자 (본인 정보만 접근 가능)
    - 관리자 권한
    
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
        
        ```java
        {
          "caffeineSensitivity": 50,
          "averageDailyCaffeineIntake": 3.5,
          "frequentDrinkTime": "13:00",
          "userFavoriteDrinks": ["아메리카노", "바닐라 라떼"]
        }
        ```
        
    

- 처리 로직:
    1. **사용자 인증 및 권한 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId` 및 사용자 역할 (일반 사용자 또는 관리자) 정보를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`를 비교합니다.
            - 일반 사용자인 경우, 두 `userId`가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
            - 관리자인 경우, `userId` 비교 없이 다음 단계로 진행할 수 있습니다.
    2. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - `caffeineSensitivity`, `averageDailyCaffeineIntake`, `frequentDrinkTime`, `userFavoriteDrinks` 필드가 필수적으로 포함되어 있는지 확인합니다.
        - 각 필드의 유효성을 검증합니다.
            - `caffeineSensitivity`: 0 이상, 100 이하의 숫자인지 확인합니다.
            - `averageDailyCaffeineIntake`: 0 이상의 실수인지 확인합니다.
            - `frequentDrinkTime`: "HH:MM" 형식인지 정규 표현식 등을 사용하여 확인합니다.
            - `userFavoriteDrinks`: 배열이며, 최소 1개의 문자열 요소를 가지고 있는지 확인합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    3. **기존 카페인 정보 존재 여부 확인:**
        - `userCaffeineInfo` 테이블에서 URL Path 파라미터 `{userId}`에 해당하는 정보가 이미 존재하는지 조회합니다.
        - 존재한다면 `409 Conflict` 상태 코드를 반환합니다.
    4. **카페인 정보 저장:**
        - 유효성 검증을 통과하고, 기존 정보가 없다면 요청 Body의 데이터를 기반으로 `userCaffeineInfo` 테이블에 새로운 레코드를 INSERT합니다. 이때, URL Path의 `{userId}`를 외래 키로 연결해야 합니다.
    5. **성공 응답:**
        - 카페인 정보가 성공적으로 저장되면 `201 Created` 상태 코드와 함께 저장된 `userId`를 응답 Body에 담아 반환합니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 데이터베이스 오류 등으로 저장에 실패하면 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    
    - **데이터베이스 모델 고려 사항**
        - 카페인 관련 설정을 저장할 별도의 테이블 (`userCaffeineInfo`)이 필요하며, `userId`를 외래 키로 가져 `users` 테이블과 연결.
        - `userId` 컬럼에는 Unique 제약 조건을 추가하여 한 명의 사용자당 하나의 카페인 정보 설정만 저장.
        
    - **보안 고려 사항**
        - **본인 정보 접근 제한:** 일반 사용자는 자신의 카페인 정보 설정만 저장할 수 있도록 철저히 검증해야 합니다.
        - **관리자 권한 관리:** 관리자 권한은 신중하게 관리되어야 하며, 필요한 경우에만 부여해야 합니다.
        - **데이터 무결성:** 데이터베이스 제약 조건 (예: Unique Key, Not Null, 데이터 타입)을 통해 데이터의 무결성을 유지해야 합니다.

---

### 유저 카페인 정보 수정

- API 명세:
    - `PATCH /api/users/{userId}/caffeine`
    - **HTTP Method:** `PATCH`
    - **API Endpoint:** `/api/users/{userId}/caffeine`
    - **Path Parameter:**
        - `userId`: (필수) 수정할 사용자 카페인 정보의 고유 ID
        - 
- 권한:
    - 로그인을 통해 인증된 사용자 (본인 정보만 접근 가능)
    - 관리자 권한
    
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```java
    {
      "caffeineSensitivity": 50,
      "averageDailyCaffeineIntake": 3.5,
      "frequentDrinkTime": "13:00",
      "userFavoriteDrinks": ["아메리카노", "바닐라 라떼"]
    }
    ```
    
    - 위의 필드 중, 변경이 일어난 필드만 포함
    
- 처리 로직:
    1. **사용자 인증 및 권한 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId` 및 사용자 역할 (일반 사용자 또는 관리자) 정보를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`를 비교합니다.
            - 일반 사용자인 경우, 두 `userId`가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
            - 관리자인 경우, `userId` 비교 없이 다음 단계로 진행할 수 있습니다.
    2. **기존 카페인 정보 존재 여부 확인:**
        - `userCaffeineInfo`  테이블에서 URL Path 파라미터 `{userId}`에 해당하는 정보가 존재하는지 조회합니다.
        - 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - 수정이 요청된 필드에 대해 유효성 검증을 수행합니다.
            - `caffeineSensitivity`: 0 이상, 100 이하의 숫자인지 확인합니다.
            - `averageDailyCaffeineIntake`: 0 이상의 실수인지 확인합니다.
            - `frequentDrinkTime`: "HH:MM" 형식인지 정규 표현식 등을 사용하여 확인합니다.
            - `userFavoriteDrinks`: 배열이며, 최소 1개의 문자열 요소를 가지고 있는지 확인합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    4. **카페인 정보 업데이트:**
        - 유효성 검증을 통과했다면, 요청 Body에 포함된 필드만 사용하여 `userCaffeineInfo` 테이블에서 해당 `{userId}`의 레코드를 업데이트합니다.
    5. **성공 응답:**
        - 카페인 정보가 성공적으로 업데이트되면 `200 OK` 상태 코드를 반환합니다. 응답 Body에는 업데이트된 `userId` 또는 전체 수정된 카페인 정보 객체를 포함할 수 있습니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 데이터베이스 오류 등으로 업데이트에 실패하면 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    
    - **보안 고려 사항**
        - **본인 정보 접근 제한:** 일반 사용자는 자신의 카페인 정보 설정만 수정할 수 있도록 철저히 검증해야 합니다.
        - **관리자 권한 관리:** 관리자 권한은 신중하게 관리되어야 하며, 필요한 경우에만 부여해야 합니다.
        - **데이터 무결성:** 데이터베이스 제약 조건 (예: 데이터 타입)을 통해 데이터의 무결성을 유지해야 합니다.
    

---

### 유저 알림 설정 조회

- API 명세:
    - `GET /api/users/{userId}/alarm`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/users/{userId}/alarm`
    - **Path Parameter:**
        - `userId`: (필수) 조회하고자 하는 사용자의 고유 ID
        
- 권한:
    - 로그인한 사용자 본인
    - 관리자 권한
    
- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        

- 처리 로직:
    1. **사용자 인증 및 권한 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId` 및 사용자 역할 (일반 사용자 또는 관리자) 정보를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`를 비교합니다.
            - 일반 사용자인 경우, 두 `userId`가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
            - 관리자인 경우, `userId` 비교 없이 다음 단계로 진행할 수 있습니다.
    2. **알림 설정 정보 조회:**
        - `userAlarmSettings` 테이블에서 URL Path 파라미터 `{userId}`와 일치하는 `userId`를 가진 레코드를 조회합니다.
    3. **결과 반환:**
        - 조회된 알림 설정 정보가 있으면 `200 OK` 상태 코드와 함께 JSON 형식으로 해당 정보를 응답 Body에 담아 반환합니다.
        - 조회된 정보가 없으면 `404 Not Found` 상태 코드를 반환합니다. (또는 명세에 따라 기본값을 반환하는 로직을 구현할 수도 있습니다.)
    4. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류 발생 시 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
        
    - **보안 고려 사항**
        - **본인 정보 접근 제한:** 일반 사용자는 자신의 알림 설정만 조회할 수 있도록 철저히 검증해야 합니다.
        - **관리자 권한 관리:** 관리자 권한은 신중하게 관리되어야 하며, 필요한 경우에만 부여해야 합니다.
        - **데이터 보안:** 알림 설정 정보에 민감한 정보가 포함될 경우, 적절한 보안 조치를 취해야 합니다.
    

---

### 유저 알림 설정 저장

- API 명세:
    - `POST /api/users/{userId}/alarm`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/users/{userId}/alarm`
    - **Path Parameter:**
        - `userId`: (필수) 알림 설정을 저장할 사용자의 고유 ID
        
- 권한:
    - 로그인한 사용자 본인
    - 관리자 권한
    
- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    
    - 요청 (Request Body):
        
        ```json
        {
        	"dailyCaffeineLimitAlarm": "Y",
        	"beforeSleepAlarm": "N",
        	"chatAlarm": "Y"
        }
        ```
        

- 처리 로직:
    1. **사용자 인증 및 권한 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId` 및 사용자 역할 (일반 사용자 또는 관리자) 정보를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`를 비교합니다.
            - 일반 사용자인 경우, 두 `userId`가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
            - 관리자인 경우, `userId` 비교 없이 다음 단계로 진행할 수 있습니다.
    2. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - `dailyCaffeineLimitAlarm`, `beforeSleepAlarm`, `chatAlarm` 필드가 필수적으로 포함되어 있는지 확인합니다.
            - 각 필드의 값이 "Y" 또는 "N"인지 검증합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    3. **기존 알림 설정 존재 여부 확인:**
        - `userAlarmSettings` 테이블에서 URL Path 파라미터 `{userId}`와 일치하는 `userId`를 가진 레코드를 조회합니다.
        - 조회 결과가 존재하면 `409 Conflict` 상태 코드를 반환합니다.
    4. **알림 설정 저장:**
        - 유효성 검증을 통과하고, 기존 설정이 없다면 요청 Body의 데이터를 기반으로 `userAlarmSettings` 테이블에 새로운 레코드를 INSERT합니다. 이때, URL Path의 `{userId}`를 외래 키로 연결해야 합니다.
    5. **성공 응답:**
        - 알림 설정이 성공적으로 저장되면 `201 Created` 상태 코드와 함께 저장된 `userId`를 응답 Body에 담아 반환합니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 데이터베이스 오류 등으로 저장에 실패하면 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.

---

### 유저 알림 설정 수정

- API 명세:
    - `PATCH /api/users/{user_id}/alarm`
    - **HTTP Method:** `PATCH`
    - **API Endpoint:** `/api/users/{userId}/alarm`
    - **Path Parameter:**
        - `userId`: (필수) 수정할 알림 설정의 사용자 고유 ID
        
- 권한:
    - 로그인한 사용자 본인
    - 관리자 권한
    
- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    
    - 요청 (Request Body):
        
        ```json
        {
        	"dailyCaffeineLimitAlarm": "Y",
        	"beforeSleepAlarm": "N",
        	"chatAlarm": "Y"
        }
        ```
        
        - 위의 필드 중, 실제로 변경이 일어난 필드만 포함
    
- 처리 로직:
    1. **사용자 인증 및 권한 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId` 및 사용자 역할 (일반 사용자 또는 관리자) 정보를 추출합니다.
        - URL Path 파라미터 `{userId}`와 토큰에서 추출한 `userId`를 비교합니다.
            - 일반 사용자인 경우, 두 `userId`가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
            - 관리자인 경우, `userId` 비교 없이 다음 단계로 진행할 수 있습니다.
    2. **기존 알림 설정 정보 조회:**
        - `userAlarmSettings` 테이블에서 URL Path 파라미터 `{userId}`와 일치하는 `userId`를 가진 레코드를 조회합니다.
        - 조회 결과가 없으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - 수정이 요청된 필드 (`dailyCaffeineLimitAlarm`, `beforeSleepAlarm`, `chatAlarm`)에 대해 유효성 검증을 수행합니다. 각 필드의 값이 "Y" 또는 "N"인지 확인합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    4. **알림 설정 정보 업데이트:**
        - 유효성 검증을 통과했다면, 요청 Body에 포함된 필드만 사용하여 `userAlarmSettings` 테이블에서 해당 `{userId}`의 레코드를 업데이트합니다.
    5. **성공 응답:**
        - 알림 설정 정보가 성공적으로 업데이트되면 `200 OK` 상태 코드를 반환합니다. 응답 Body에는 업데이트된 `userId` 또는 전체 수정된 알림 설정 정보 객체를 포함할 수 있습니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 데이터베이스 오류 등으로 업데이트에 실패하면 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.

---

## **사용 기술 (Optional)**

<br>

---

# **이외 고려사항들 (Other Considerations) (Optional)**

<br>

---

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<br>

---

# **용어 정의 (Glossary) (Optional)**

<br>

---