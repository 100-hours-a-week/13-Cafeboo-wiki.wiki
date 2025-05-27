# 도메인 별 테크스펙
- 목차:
    - [유저 도메인](#1-유저-도메인-테크스펙)
    - [카페인 다이어리 도메인](#2-카페인-다이어리-도메인-테크스펙)
    - [리포트 도메인](#3-리포트-도메인-테크스펙)
    - [커피챗 도메인](#4-커피챗-도메인-테크스펙)
    - [챌린지 도메인](#5-챌린지-도메인-테크스펙)
    - [웹소켓](#6-웹소켓-테크스펙)



## 1. 유저 도메인 테크스펙

### **배경 (Background)**

- 사용자 관리 기능을 명확하게 정의하고, 서비스 내 사용자 정보 저장, 수정, 조회에 대한 일관된 구조를 제공한다.

<br>

---

### **목표가 아닌 것 (Non-goals) (Optional)**

- 로그인 인증 로직 자체는 이 문서의 범위에 포함되지 않음 (별도 인증 도메인 테크스펙 참조)
- 사용자 프로필 이미지 업로드와 같은 파일 저장 기능은 이번 스펙에 포함되지 않음

<br>

---

### **설계 및 기술 자료 (Architecture and Technical Documentation)**

#### **API 명세 (API Specifications)**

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

#### 회원가입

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

#### 유저 건강 정보 조회 API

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

#### 유저 건강 정보 저장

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

#### 유저 건강 정보 수정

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

#### 유저 카페인 정보 조회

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

#### 유저 카페인 정보 저장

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

#### 유저 카페인 정보 수정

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

#### 유저 알림 설정 조회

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

#### 유저 알림 설정 저장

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

#### 유저 알림 설정 수정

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

### **사용 기술 (Optional)**

<br>

---

### **이외 고려사항들 (Other Considerations) (Optional)**

<br>

---

### **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

<br>

---

### **용어 정의 (Glossary) (Optional)**

<br>

---

---

## 2. 카페인 다이어리 도메인 테크스펙
### **배경 (Background)**

사용자의 일상적인 카페인 섭취 데이터를 기록하고 시각화함으로써, 사용자가 자신의 섭취 패턴을 인식하고 조절할 수 있도록 돕는다. 이 기능은 개인 건강 관리와 수면 품질 향상에 직접적인 도움을 줄 수 있으며, 앱의 핵심 기능 중 하나로 작용한다.

### **목표가 아닌 것 (Non-goals) (Optional)**

- 카페인 기반의 건강 진단 또는 AI 분석 기능은 본 스펙 범위에 포함되지 않음 (리포트 도메인에서 별도로 정의 예정)
- 음료 DB 등록 및 관리자 음료 편집 기능은 포함하지 않음

---

### **설계 및 기술 자료 (Architecture and Technical Documentation)**

---

### **API 명세 (API Specifications)**

- 목차:
    - [카페인 다이어리 일별 조회](#카페인-다이어리-일별-조회)
    - [카페인 다이어리 달력 조회](#카페인-다이어리-달력-조회)
    - [카페인 음료 섭취 내역 등록](#카페인-음료-섭취-내역-등록)
    - [카페인 음료 섭취 내역 삭제](#카페인-음료-섭취-내역-삭제)
    - [카페인 음료 섭취 내역 수정](#카페인-음료-섭취-내역-수정)

---

#### 카페인 다이어리 일별 조회

- API 명세:
    - `GET /api/caffeine-intake`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/caffeine-intake`
    
- 권한:
    - 인증된 사용자
    
- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    - 쿼리 파라미터:
        - `date`: 조회 날짜 (string, "YYYY-MM-DD" 형식).
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
    2. **쿼리 파라미터 처리 및 검증:**
        - `date` 쿼리 파라미터를 파싱하고, "YYYY-MM-DD" 형식인지 검증합니다. 형식이 올바르지 않으면 `400 Bad Request` 상태 코드를 반환합니다.
    3. **데이터 조회:**
        - `CaffeineIntake` 테이블에서 추출한 `userId`와 `date` 쿼리 파라미터와 일치하는 기록을 조회합니다.
    4. **데이터 집계 및 변환:**
        - 조회된 기록을 시간별로 그룹화하여 각 시간별 섭취량, 제품명 등을 포함하는 `hourlyIntake` 배열을 생성합니다.
        - 해당 날짜의 총 섭취량 (`totalIntakeMg`)을 계산합니다.
    5. **응답 생성:**
        - 조회 및 집계된 데이터를 지정된 JSON 형식으로 응답 Body에 담아 `200 OK` 상태 코드와 함께 반환합니다. 해당 날짜에 기록이 없는 경우에도 `200 OK`를 반환하며, `totalIntakeMg`는 0, `hourlyIntake`는 빈 배열로 응답합니다.
        - 잘못된 쿼리 파라미터 형식인 경우 `400 Bad Request` 상태 코드를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드를 반환합니다.
    6. **예외 처리**
        - **잘못된 쿼리 파라미터:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **서버 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.
    

---

#### 카페인 다이어리 달력 조회

- API 명세:
    - `GET /api/v1/caffeine-intake`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/caffeine-intake`
    
- 권한:
    - 인증된 사용자
    
- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    - 쿼리 파라미터:
        - `year`: 조회하고자 하는 연도 (string, "YYYY" 형식).
        - `month`: 조회하고자 하는 월 (string, "M" 형식, 1~12).
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
    2. **쿼리 파라미터 처리 및 검증:**
        - `year` 및 `month` 쿼리 파라미터를 파싱하고, 형식이 올바른지 (예: `year`는 "YYYY", `month`는 "M" 형태의 문자열) 검증합니다. 형식이 올바르지 않으면 `400 Bad Request` 상태 코드를 반환합니다.
    3. **날짜 범위 계산:**
        - 요청된 `year`와 `month`를 기반으로 해당 월의 시작 날짜와 종료 날짜를 계산합니다.
    4. **데이터 조회 및 집계:**
        - `CaffeineIntake` 테이블에서 추출한 `userId`와 계산된 월의 기간 내에 해당하는 모든 섭취 기록을 조회합니다.
        - 조회된 기록을 날짜별로 그룹화하여 각 날짜의 총 카페인 섭취량 (`totalCaffeineMg`)을 계산합니다.
    5. **응답 데이터 구성:**
        - 해당 월의 모든 날짜를 순회하며, 계산된 일별 총 섭취량을 `dailyIntakeList` 배열에 담습니다. 섭취 기록이 없는 날짜는 `totalCaffeineMg`를 0으로 설정합니다. 각 배열 요소는 `date` (날짜)와 `totalCaffeineMg`를 포함하는 객체입니다.
    6. **응답 생성:**
        - 구성된 응답 데이터를 지정된 JSON 형식으로 응답 Body에 담아 `200 OK` 상태 코드와 함께 반환합니다.
        - 잘못된 쿼리 파라미터 형식인 경우 `400 Bad Request` 상태 코드를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드를 반환합니다.
    
    **3. 예외 처리**
    
    - **잘못된 쿼리 파라미터:** `400 Bad Request` 반환.
    - **인증 실패:** `401 Unauthorized` 반환.
    - **서버 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.
    

---

#### 카페인 음료 섭취 내역 등록

- API 명세:
    - `POST /api/caffeine-intake`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/caffeine-intake`
    
- 권한:
    - 인증된 사용자
- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body)
    
    ```json
    {
    	"drinkId": 1,
    	"intakeTime": "2025-04-22T09:00",
      "drinkCount": 2,
      "caffeineAmount": 355.0	
    }
    ```
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
    2. Body에 포함된 `drink_name`, `intakeTime`, `drinkCount` 유효성 검증
        - `drink_name`은 1~30자,  `intakeTime`은 ISO 8601 형식, `drinkCount` > 0 조건 확인. 유효성 불만족 시 front-end에서 helper text 출력.
    3. `CaffeineIntake` 테이블에 레코드 INSERT
    4. 성공 시 `201 Created` , 이 외에는 상황에 맞는 상태 코드와 response 반환

---

#### 카페인 음료 섭취 내역 삭제

- API 명세:
    - `DELETE /api/caffeine-intake/{intakeId}`
    - **HTTP Method:** `DELETE`
    - **API Endpoint:** `/api/caffeine-intake/{intakeId}`
    - **Path Parameter:**
        - `intakeId`: (필수) 삭제하고자 하는 카페인 섭취 기록의 고유 ID
        
- 권한:
    - 인증된 사용자 (본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
    2. **섭취 기록 존재 여부 및 소유권 확인:**
        - URL Path 파라미터 `{intakeId}`를 추출합니다.
        - `CaffeineIntake` 테이블에서 해당 `intakeId`를 가진 레코드를 조회합니다.
        - 레코드가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - 조회된 레코드의 `userId`와 토큰에서 추출한 `userId`를 비교합니다. 두 ID가 일치하지 않으면 해당 섭취 기록을 삭제할 권한이 없으므로 `403 Forbidden` 상태 코드를 반환합니다.
    3. **삭제 처리 (소프트 딜리트):**
        - `intake_id`와 `userId`가 모두 일치하는 레코드에 대해 `delete_at` 에 현재의 timestamp 값을 기록합니다.
    4. **성공 응답:**
        - 삭제가 성공적으로 완료되면 `204 No Content` 상태 코드를 반환합니다 (응답 Body는 없습니다).
    5. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류 발생 시 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    6. **예외 처리**
        - **인증 실패:** `401 Unauthorized` 반환.
        - **삭제 권한 없음:** `403 Forbidden` 반환.
        - **섭취 기록 없음:** `404 Not Found` 반환.
        - **서버 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 카페인 음료 섭취 내역 수정

- API 명세:
    - `PATCH /api/caffeine-intake/{intakeId}`
    - **HTTP Method:** `PATCH`
    - **API Endpoint:** `/api/caffeine-intake/{intakeId}`
    
- 권한:
    - 인증된 사용자
    
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```json
    {
    	"drinkId": 1,
    	"intakeTime": "2025-04-22T09:00",
      "drinkCount": 2,
      "caffeineAmount": 355.0	
    }
    ```
    

- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출합니다.
    2. **섭취 기록 존재 여부 및 소유권 확인:**
        - URL Path 파라미터 `{intakeId}`를 추출합니다.
        - `CaffeineIntake` 테이블에서 해당 `intakeId`를 가진 레코드를 조회합니다.
        - 레코드가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - 조회된 레코드의 `userId`와 토큰에서 추출한 `userId`를 비교합니다. 두 ID가 일치하지 않으면 해당 섭취 기록을 수정할 권한이 없으므로 `403 Forbidden` 상태 코드를 반환합니다.
    3. **요청 Body 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - 수정이 요청된 필드 (`intakeTime`, `drinkCount` 등)에 대해 유효성 검증을 수행합니다. 예를 들어, `intakeTime`은 올바른 timestamp 형식인지, `drinkCount`는 1 이상인지 확인합니다.
        - 유효성 검증에 실패하면 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 담은 응답을 반환합니다.
    4. **데이터베이스 업데이트:**
        - 유효성 검증을 통과한 요청 Body의 필드만 사용하여 `CaffeineIntake` 테이블에서 해당 `intakeId`의 레코드를 업데이트합니다.
    5. **성공 응답:**
        - 업데이트가 성공적으로 완료되면 `200 OK` 상태 코드와 함께 수정된 레코드의 상세 정보를 응답 Body에 담아 반환합니다.
    6. **오류 처리:**
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류 발생 시 `500 Internal Server Error` 상태 코드와 오류 메시지를 반환합니다.
    7. **예외 처리**
        - **유효성 검증 실패:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **수정 권한 없음:** `403 Forbidden` 반환.
        - **섭취 기록 없음:** `404 Not Found` 반환.
        - **서버 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

### **사용 기술 (Optional)**

---

### **이외 고려사항들 (Other Considerations) (Optional)**

---

### **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

---

### **용어 정의 (Glossary) (Optional)**


<br>

---

## 3. 리포트 도메인 테크스펙
### **배경 (Background)**

사용자가 카페인 섭취 패턴을 주기적으로 확인할 수 있도록 리포트를 제공함으로써 자기 관리를 유도하고, 섭취 습관 개선에 도움을 준다. 일/주/월/연 단위 리포트는 사용자의 행동 인식을 유도하고, 알림·분석 등 타 기능의 기반 데이터로도 활용 가능하다.

---

### **목표가 아닌 것 (Non-goals) (Optional)**

- 관리자 또는 운영자 측 통계 리포트는 본 문서 범위에 포함하지 않음

---

### **설계 및 기술 자료 (Architecture and Technical Documentation)**

---

### **API 명세 (API Specifications)**

- 목차:
    - [일일 섭취 현황 조회](#일일-섭취-현황-조회)
    - [주간 섭취 리포트 조회](#주간-섭취-리포트-조회)
    - [월간 섭취 리포트 조회](#월간-섭취-리포트-조회)
    - [연간 섭취 리포트 조회](#연간-섭취-리포트-조회)

---

#### 일일 섭취 현황 조회

- API 명세:
    - `GET /api/v1/reports/daily`
- 권한:
    - 인증된 사용자 (사용자 본인의 데이터만 조회 가능)
- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출하고, 해당 `userId`를 가진 사용자가 존재하는지 데이터베이스에서 확인합니다. 사용자가 존재하지 않으면 `404 Not Found` 상태 코드와 응답 바디를 반환합니다.
    2. **일일 섭취 기록 조회:**
        - `CaffeineIntake` 테이블에서 추출한 `userId`와 오늘 날짜에 해당하는 섭취 기록을 시간 순으로 조회합니다.
    3. **카페인 잔류량 계산:**
        - 조회된 각 섭취 기록에 대해, 섭취 시각과 카페인 양을 기준으로 시간대별 잔류량을 계산합니다. 일반적인 카페인 반감기는 약 5시간으로 가정하고, 필요에 따라 사용자별 설정값을 적용할 수 있습니다.
        - 각 시간대별 잔류량은 이전 시간의 잔류량에서 해당 시간 동안의 감소분을 빼고, 해당 시간에 섭취한 카페인 양을 더하여 계산합니다. 시간은 "HH:MM" 형식으로 표현합니다.
    4. **응답 데이터 생성:**
        - **닉네임 (`nickname`):** 사용자 테이블에서 닉네임을 조회합니다.
        - **일일 카페인 제한량 (`dailyCaffeineLimit`):** 사용자 설정 또는 기본 설정에서 일일 카페인 섭취 제한량을 조회합니다.
        - **하루 누적 섭취량 (`dailyCaffeineIntakeMg`):** 조회된 모든 섭취 기록의 카페인 양을 합산합니다.
        - **일일 카페인 섭취율 (`dailyCaffeineIntakeRate`):** `dailyCaffeineIntakeMg`를 `dailyCaffeineLimit`으로 나누고 100을 곱하여 계산합니다.
        - **섭취 가이드 (`intakeGuide`):** 현재 누적 섭취량, 시간대별 잔류량, 사용자의 수면 민감도 임계값 등을 종합적으로 고려하여 섭취 가이드 문구를 생성합니다.
        - **수면 민감도 임계값 (`sleepSensitiveThreshold`):** 사용자 테이블 또는 별도 설정 테이블에서 수면 민감도 임계값을 조회합니다.
        - **시간대별 잔류 카페인량 배열 (`caffeineByHour`):** 00:00부터 23:00까지 매 시간별로 계산된 잔류 카페인량을 배열 형태로 구성합니다.
    5. **응답:**
        - 생성된 응답 데이터를 지정된 JSON 형식으로 `200 OK` 상태 코드와 함께 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드와 응답 바디를 반환합니다.
        - 사용자 정보가 없으면 `404 Not Found` 상태 코드와 응답 바디를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 응답 바디를 반환합니다.
    
    **3. 예외 처리**
    
    - **인증 실패:** `401 Unauthorized` 반환.
    - **사용자 정보 없음:** `404 Not Found` 반환.
    - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 주간 섭취 리포트 조회

- API 명세:
    - `GET /api/v1/reports/weekly`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/v1/reports/weekly`
- 권한:
    - 인증된 사용자
- 구현 상세:
    - **쿼리 파라미터:**
        - `year`: (필수) 조회하고자 하는 연도 (number, YYYY 형식).
        - `month`: (필수) 조회하고자 하는 월 (number, 1 ~ 12).
        - `week`: (필수) 조회하고자 하는 주 (number, 해당 월의 주차, ISO 8601 기준).
    
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출하고, 해당 `userId`를 가진 사용자가 존재하는지 데이터베이스에서 확인합니다.
    2. **쿼리 파라미터 검증 및 날짜 범위 계산:**
        - `year`, `month`, `week` 쿼리 파라미터의 형식을 검증합니다.
        - 요청된 `year`, `month`, `week` 정보를 기반으로 해당 주차의 시작 날짜 (`startDate`)와 종료 날짜 (`endDate`)를 ISO 8601 기준으로 계산합니다. 또한, ISO 8601 주차 형식 (`isoWeek`)을 생성합니다.
    3. **주간 섭취 기록 조회:**
        - `CaffeineIntake` 테이블에서 추출한 `userId`와 계산된 주간 날짜 범위 내의 모든 섭취 기록을 조회합니다.
    4. **일자별 섭취량 합산 (`dailyIntakeTotals`):**
        - 조회된 섭취 기록들을 날짜별로 그룹화하여 각 날짜의 총 카페인 섭취량 (`caffeineMg`)을 계산하고, `date`와 `caffeineMg`를 담는 배열 형태로 생성합니다.
    5. **주간 총 섭취량 및 평균 계산:**
        - 조회된 모든 섭취 기록의 카페인 양을 합산하여 `weeklyCaffeineTotal`을 계산합니다.
        - `weeklyCaffeineTotal`을 해당 주차의 일수(7일)로 나누어 `dailyCaffeineAvg`를 계산합니다.
    6. **권장 섭취량 초과 여부 판단 (`overLimitDays`):**
        - `dailyIntakeTotals`의 각 일자별 섭취량을 사용자의 일일 권장 섭취량(`dailyCaffeineLimit`)과 비교하여 초과한 날짜의 수를 계산합니다.
    7. **요약 메시지 생성 (`summaryMessage`):**
        - 사용자의 주간 총 섭취량, 일일 평균 섭취량, 권장 섭취량 초과 일수 등을 분석하여 AI와의 통신을 통해 주간 섭취 패턴에 대한 요약 메시지를 생성합니다.
    8. **응답:**
        - 생성된 응답 데이터를 지정된 JSON 형식으로 `200 OK` 상태 코드와 함께 반환합니다.
        - 잘못된 쿼리 파라미터가 제공된 경우 `400 Bad Request` 상태 코드와 오류 정보를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드와 응답 바디를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 응답 바디를 반환합니다.
    9. **예외 처리**
        - **잘못된 쿼리 파라미터:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 월간 섭취 리포트 조회

- API 명세:
    - `GET /api/v1/reports/monthly`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/v1/reports/monthly`
    
- 권한:
    - 인증된 사용자
- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    - 쿼리 파라미터:
        - `year`: (필수) 조회하고자 하는 연도 (string, "YYYY" 형식).
        - `month`: (필수) 조회하고자 하는 월 (string, "M" 형식, 1~12).
        
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출하고, 해당 `userId`를 가진 사용자가 존재하는지 데이터베이스에서 확인합니다.
    2. **쿼리 파라미터 검증 및 날짜 범위 계산:**
        - `year`와 `month` 쿼리 파라미터의 형식을 검증합니다.
        - 요청된 `year`와 `month`를 기준으로 해당 월의 시작 날짜 (`startDate`)와 종료 날짜 (`endDate`)를 계산합니다.
    3. **월간 섭취 기록 조회:**
        - `CaffeineIntake` 테이블에서 추출한 `userId`와 계산된 월간 날짜 범위 내의 모든 섭취 기록을 조회합니다.
    4. **일자별 섭취량 집계 및 주간별 합산 (`weeklyIntakeTotals`):**
        - 조회된 섭취 기록들을 일자별로 그룹화하여 각 날짜의 총 카페인 섭취량을 계산합니다.
        - 계산된 일별 섭취량을 ISO 8601 주차별로 다시 그룹화하여 각 주차의 총 카페인 섭취량 (`totalCaffeineMg`)을 계산하고, `isoWeek`와 `totalCaffeineMg`를 담는 배열 형태로 생성합니다.
    5. **월간 총 섭취량 및 주간 평균 계산:**
        - 조회된 모든 섭취 기록의 카페인 양을 합산하여 `monthlyCaffeineTotal`을 계산합니다.
        - `monthlyCaffeineTotal`을 해당 월의 총 주차 수로 나누어 `weeklyCaffeineAvg`를 계산합니다.
    6. **요약 메시지 생성 (`summaryMessage`):**
        - 사용자의 월간 총 섭취량, 주간 평균 섭취량 등을 분석하여 월간 섭취 패턴에 대한 요약 메시지를 생성합니다. 필요하다면 이전 달의 섭취량과 비교하여 변화율을 포함할 수 있습니다.
    7. **응답:**
        - 생성된 응답 데이터를 지정된 JSON 형식으로 `200 OK` 상태 코드와 함께 반환합니다.
        - 잘못된 쿼리 파라미터가 제공된 경우 `400 Bad Request` 상태 코드와 오류 정보를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드와 응답 바디를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 응답 바디를 반환합니다.
    8. **예외 처리**
        - **잘못된 쿼리 파라미터:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 연간 섭취 리포트 조회

- API 명세:
    - `GET /api/v1/reports/yearly`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/v1/reports/yearly`
    
- 권한:
    - 인증된 사용자 (사용자 본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    - 쿼리 파라미터:
        - `year`: (필수) 조회하고자 하는 연도 (string, "YYYY" 형식).
        
- 처리 로직:
    1. **인증 및 사용자 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 `userId`를 추출하고, 해당 `userId`를 가진 사용자가 존재하는지 데이터베이스에서 확인합니다.
    2. **쿼리 파라미터 검증 및 기간 계산:**
        - `year` 쿼리 파라미터의 형식을 검증합니다.
        - 요청된 `year`를 기준으로 해당 연도의 시작 날짜 (`startDate`, YYYY-01-01)와 종료 날짜 (`endDate`, YYYY-12-31)를 계산합니다.
    3. **연간 섭취 기록 조회:**
        - `CaffeineIntake` 테이블에서 추출한 `userId`와 계산된 연간 날짜 범위 내의 모든 섭취 기록을 조회합니다.
    4. **월별 섭취량 집계 (`monthlyIntakeTotals`):**
        - 조회된 섭취 기록들을 월별로 그룹화하여 각 월의 총 카페인 섭취량 (`totalCaffeineMg`)을 계산하고, `month` (1~12)와 `totalCaffeineMg`를 담는 배열 형태로 생성합니다.
    5. **연간 총 섭취량 및 월 평균 계산:**
        - 조회된 모든 섭취 기록의 카페인 양을 합산하여 `yearlyCaffeineTotal`을 계산합니다.
        - `yearlyCaffeineTotal`을 12 (총 월 수)로 나누어 `monthlyCaffeineAvg`를 계산합니다.
    6. **요약 메시지 생성 (`summaryMessage`):**
        - 사용자의 연간 총 섭취량, 월별 평균 섭취량, 월별 섭취량 변화 추이 등을 분석하여 연간 섭취 패턴에 대한 요약 메시지를 생성합니다.
    7. **응답:**
        - 생성된 응답 데이터를 지정된 JSON 형식으로 `200 OK` 상태 코드와 함께 반환합니다.
        - 잘못된 쿼리 파라미터가 제공된 경우 `400 Bad Request` 상태 코드와 오류 정보를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드와 응답 바디를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 응답 바디를 반환합니다.
    8. **예외 처리**
        - **잘못된 쿼리 파라미터:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

### **사용 기술 (Optional)**

---

### **이외 고려사항들 (Other Considerations) (Optional)**

---

### **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

---

### **용어 정의 (Glossary) (Optional)**


---

## 4. 커피챗 도메인 테크스펙

### **배경 (Background)**

사용자들이 관심사를 기반으로 편안하게 대화를 나눌 수 있는 커피챗 기능을 제공하여 사용자 간의 연결을 증진하고, 정보 공유 및 네트워킹을 활성화하는 것을 목표로 합니다. 사용자는 특정 주제나 관심사를 가진 커피챗 방을 생성하거나 참여하여 텍스트 메시지를 주고받으며 소통할 수 있습니다.

---

### **목표가 아닌 것 (Non-goals) (Optional)**

- **음성/영상 채팅 기능:** 이번 단계에서는 텍스트 기반의 채팅 기능만 제공하며, 음성 또는 영상 채팅 기능은 추후 확장 대상으로 고려합니다.
- **파일 전송 기능:** 메시지 내 파일 첨부 기능은 이번 단계에서는 지원하지 않습니다.
- **채팅방 검색 기능 고도화:** 단순 키워드 검색 외의 상세 필터링 (예: 참여자 수, 생성일 등) 기능은 이번 단계에서는 포함하지 않습니다.
- **외부 캘린더 연동:** 커피챗 일정 관리 및 외부 캘린더 연동 기능은 이번 단계에서는 고려하지 않습니다.

---

### **설계 및 기술 자료 (Architecture and Technical Documentation)**

### **API 명세 (API Specifications)**

- 목차:
    - [커피챗 생성](#커피챗-생성)
    - [커피챗 삭제](#커피챗-삭제)
    - [커피챗 목록 조회](#커피챗-목록-조회)
    - [커피챗 상세 조회](#커피챗-상세-조회)
    - [커피챗 참여](#커피챗-참여)
    - [커피챗 나가기](#커피챗-나가기)
    - [커피챗 대화 내역 조회](#커피챗-대화-내역-조회)
    - [커피챗 후기 작성](#커피챗-후기-작성)
    - [커피챗 후기 조회](#커피챗-후기-조회)

---

#### 커피챗 생성

- API 명세:
    - `POST /api/v1/coffee-chats`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/v1/coffee-chats`
- 권한:
    - 인증된 사용자

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```json
    {
      "title": "좀이따 커피 사러 같이 가실분",
      "content": "다음 쉬는시간에 같이 백다방 가실분 들어오세요~",
      "date": "2025-04-22",
      "time": "10:00",
      "memberCount": 3,
      "tags": ["디카페인", "스터디"],
      "location": {
          "address": "분당구 판교동",
          "latitude": 37.401234,
          "longitude": 127.110987,
          "kakaoPlaceUrl": "https://place.map.kakao.com/12345678",
      }
    }
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`user_id`)를 추출합니다. (현재 명세에는 토큰 내 `user_id`와 요청자 ID 일치 여부 검증 로직이 명시되어 있지 않습니다. 필요한 경우 구현에 추가해야 합니다.)
    2. **요청 Body 파싱 및 유효성 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
        - 각 필드의 존재 여부 및 데이터 타입을 검증합니다.
            - `title`의 길이는 0보다 커야 합니다.
            - `content`의 길이는 0보다 커야 합니다.
            - `memberCount`는 1보다 커야 합니다.
            - `date`와 `time` 정보를 조합하여 약속 시간을 계산하고, 해당 시간이 현재 시간 이후인지 검증합니다.
            - `location` 필드는 `null`이 아니어야 하며, 하위 필드 (`address`, `latitude`, `longitude`)가 모두 존재해야 합니다.
        - 유효성 검증 실패 시 `400 Bad Request` 상태 코드와 함께 구체적인 오류 메시지를 응답합니다.
    3. **커피챗 생성:**
        - 유효성 검증을 통과한 요청 데이터를 기반으로 새로운 커피챗 레코드를 생성하여 `CoffeeChats` 테이블에 INSERT합니다.
        - 생성 시 `creatorId`는 토큰에서 추출한 `userId`로 설정합니다.
    4. **응답:**
        - 커피챗 생성이 성공하면 `201 Created` 상태 코드와 함께 생성된 커피챗의 상세 정보를 응답 Body에 JSON 형태로 담아 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
        - 인증에 실패하면 `401 Unauthorized` 상태 코드를 반환합니다.
    5. **예외 처리**
        - **유효성 검증 실패:** `400 Bad Request`와 상세 오류 메시지 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **접근 권한 없음:** (필요시 구현) `403 Forbidden` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.
    

---

#### 커피챗 삭제

- API 명세:
    - `DELETE /api/v1/coffee-chats/{coffeechatId}`
    - **HTTP Method:** `DELETE`
    - **API Endpoint:** `/api/v1/coffee-chats/{coffeechatId}`
    - Path Parameter:
        - `coffeechatId` : 삭제하려고 하는 coffeechat의 DB 상 id 값
- 권한:
    - 인증된 사용자 (사용자 중 해당 커피챗을 생성한 작성자)

- 구현 상세:
    - 요청 (Request Header):
        
        ```sass
        Authorization: Bearer {ACCESS_TOKEN}
        ```
        
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **커피챗 존재 확인:**
        - URL Path 파라미터 `{coffeechatId}`를 추출합니다.
        - `CoffeeChats` 테이블에서 `coffeechatId`와 일치하는 레코드를 조회합니다.
        - 해당 레코드가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **삭제 권한 확인:**
        - 조회된 커피챗 레코드의 생성자 ID (`creatorId`)와 토큰에서 추출한 `userId`를 비교합니다.
        - 두 ID가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    4. **삭제 처리 (소프트 삭제):**
        - `CoffeeChats` 테이블에서 `coffeechatId`와 일치하는 레코드의 `deleted_at` 필드를 현재 타임스탬프로 업데이트합니다.
    5. **응답:**
        - 삭제 처리가 성공하면 `204 No Content` 상태 코드를 반환합니다 (응답 Body 없음).
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    6. **예외 처리**
        - **인증 실패:** `401 Unauthorized` 반환.
        - **삭제 권한 없음:** `403 Forbidden` 반환.
        - **커피챗 없음:** `404 Not Found` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.
    

---

#### 커피챗 목록 조회

- API 명세:
    - `GET /api/v1/coffee-chats`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/v1/coffee-chats`
    
- 권한:
    - 인증된 사용자

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 쿼리 파라미터
        - `status` : `all`, `joined`, `completed`, `recommend` 등 필터링할 커피챗 상태. 대소문자 구분 없이 처리할 수 있습니다. 유효하지 않은 값은 무시됩니다.
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`user_id`)를 추출합니다. (현재 명세에는 URL path `user_id`와 비교하는 로직은 없습니다.)
    2. **쿼리 파라미터 처리:**
        - `status` 쿼리 파라미터 값을 확인합니다. 제공된 경우, `WAITING`, `ACCEPTED`, `CANCELLED` 중 하나인지 (대소문자 구분 없이) 검증합니다. 유효하지 않은 값은 필터링 조건에 포함하지 않습니다.
    3. **커피챗 목록 조회:**
        - `coffee_chats` 테이블에서 다음 조건을 만족하는 레코드를 조회합니다:
            - `creator_id` = (토큰에서 추출한 `user_id`) OR 참여자 테이블 (예: `coffee_chat_members`)에 `user_id`로 참여하고 있는 커피챗 (데이터 모델링에 따라 실제 테이블 및 컬럼명은 다를 수 있습니다).
            - `is_deleted` = false (소프트 삭제를 적용한 경우).
            - `status` 쿼리 파라미터가 유효한 값으로 제공된 경우, 해당 `status`와 일치하는 레코드.
        - 조회된 결과를 `scheduledAt` 컬럼을 기준으로 오름차순으로 정렬합니다.
        - 필요한 필드 (예: `coffeechatId`, `creatorId`, `title`, `scheduledAt`, `memberCount`, `status`, `location.address`)만 선택하여 응답 배열을 생성합니다.
    4. **응답:**
        - 조회된 커피챗 목록을 JSON 배열 형태로 `200 OK` 상태 코드와 함께 응답합니다.
        - 조건에 맞는 커피챗이 없는 경우, 빈 배열 (`[]`)을 `200 OK` 상태 코드와 함께 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    5. **예외 처리**
        - **인증 실패:** `401 Unauthorized` 반환.
        - **서버 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 커피챗 상세 조회

- API 명세:
    - `GET /api/v1/coffee-chats/{coffeechatId}`
    - **HTTP Method:** `GET`
    - **API Endpoint:** `/api/v1/coffee-chats/{coffeechatId}`
    
- 권한:
    - 인증된 사용자

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
- 처리 로직:
    1. 
    2. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    3. **커피챗 존재 확인:**
        - URL Path 파라미터 `{coffeechatId}`를 추출합니다.
        - `coffeeChats` 테이블에서 `coffeechatId`와 일치하는 레코드를 조회합니다.
        - 해당 레코드가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    4. **접근 권한 확인:**
        - 조회된 커피챗 레코드의 생성자 ID (`creatorId`)와 토큰에서 추출한 `userId`를 비교합니다.
        - 또는, 참여자 테이블 (예: `coffeeChatMembers`)을 조회하여 토큰에서 추출한 `userId`가 해당 `coffeechatId`에 참여하고 있는지 확인합니다.
        - 어느 조건에도 해당하지 않으면 `403 Forbidden` 상태 코드를 반환합니다. (현재 명세의 "본인 소유 여부 확인" 로직을 기반으로 참여 여부 확인을 포함했습니다.)
    5. **응답:**
        - 접근 권한이 확인되면, 조회된 커피챗 레코드에서 필요한 필드 (예: `coffeechatId`, `creatorId`, `title`, `content`, `scheduledAt`, `memberCount`, `tags`, `location`, `status`, `createdAt`)를 매핑하여 JSON 형태의 응답 Body에 담아 `200 OK` 상태 코드를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    6. **예외 처리**
        - **인증 실패:** `401 Unauthorized` 반환.
        - **접근 권한 없음:** `403 Forbidden` 반환.
        - **커피챗 없음:** `404 Not Found` 반환.
        - **서버 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 커피챗 참여

- API 명세:
    - `POST /api/v1/coffee-chats/{coffeechatId}/member`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/v1/coffee-chats/{coffeechatId}/member`
    - Path Variable:
        - `coffeechatId` : 참여하려고 하는 커피챗의 고유 id
    
- 권한:
    - 인증된 사용자

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```json
    {
    	"status": 201, 
    	"code": "COFFEECHAT_JOIN_SUCCESS",
    	"message": "커피챗에 성공적으로 참여하였습니다.",
    	"data": {
    		"memberId": "123",
    	}
    }
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **요청 Body 파싱 및 검증:**
        - 요청 Body를 JSON 형태로 파싱하고 `coffeechatId` 필드가 존재하는지 확인합니다.
        - `coffeechatId`의 형식이 유효한지 검증합니다.
    3. **커피챗 존재 확인:**
        - 요청 Body의 `coffeechatId`에 해당하는 커피챗 레코드를 `coffeeChats` 테이블에서 조회합니다.
        - 해당 레코드가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    4. **참여 권한 검증:**
        - 조회된 커피챗 레코드의 상태(`status`)가 `WAITING`인지 확인합니다. `ACCEPTED`, `CANCELLED`, `ENDED` 상태인 경우 `400 Bad Request` 상태 코드를 반환합니다.
        - (명세에 따라) 현재 사용자 ID (토큰에서 추출)가 해당 커피챗에 아직 참여하지 않았는지 확인합니다. 이미 참여한 경우 `403 Forbidden` 상태 코드를 반환할 수 있습니다.
        - (명세에 따라) 커피챗의 `memberCount` (최대 참여 인원)를 확인하고, 현재 참여 인원이 가득 찼는지 확인합니다. 가득 찬 경우 `403 Forbidden` 상태 코드를 반환할 수 있습니다.
    5. **상태 업데이트 및 참여 정보 저장:**
        - `coffeeChats` 테이블에서 해당 `coffeechatId` 레코드의 `status` 필드를 `ACCEPTED`로 업데이트합니다.
        - 참여 정보를 별도의 참여자 테이블 (예: `coffeeChatMembers`)에 저장합니다. 이 테이블은 `coffeechatId`, `userId`, 참여 시각 등을 포함할 수 있습니다.
    6. **응답:**
        - 커피챗 참여 및 상태 업데이트가 성공하면 `200 OK` 상태 코드와 함께 참여 정보 (참여한 `coffeechatId`, 참여한 `userId`, 업데이트된 `status`, `acceptedAt` 등)를 응답 Body에 JSON 형태로 담아 반환합니다.
        - 유효성 검증 실패 시 `400 Bad Request` 상태 코드와 함께 오류 메시지를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 참여 권한이 없으면 `403 Forbidden` 상태 코드를 반환합니다.
        - 커피챗이 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    7. **예외 처리**
        - **유효성 검증 실패:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **참여 권한 없음:** `403 Forbidden` 반환.
        - **커피챗 없음:** `404 Not Found` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 커피챗 나가기

- API 명세:
    - `DELETE /api/v1/coffee-chats/{coffeechatId}/member/{memberId}`
    - **HTTP Method:** `DELETE`
    - **API Endpoint:** `/api/v1/coffee-chats/{coffeechatId}/member/{memberId}`
    - Path Variable:
        - `coffeechatId` : 참여하려고 하는 커피챗의 고유 id
        - `memberId` : 커피챗에서 나가려고 하는 사용자의 고유 id
- 권한:
    - 인증된 사용자 중 해당 커피챗에 참여한 사용자

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **참여 정보 존재 확인:**
        - URL Path 파라미터 `{memberId}`를 추출합니다.
        - `coffeeChatMembers` 테이블에서 `memberId`와 일치하는 레코드를 조회합니다.
        - 해당 레코드가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **본인 확인:**
        - 조회된 참여 정보 레코드의 `userId`와 토큰에서 추출한 `userId`를 비교합니다.
        - 두 ID가 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    4. **나가기 처리 (소프트 삭제):**
        - `coffeeChatMembers` 테이블에서 `memberId`와 일치하는 레코드의 `deleted_at` 필드를 현재 타임스탬프로 업데이트합니다.
    5. **응답:**
        - 나가기 처리가 성공하면 `204 No Content` 상태 코드를 반환합니다 (응답 Body 없음).
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 권한이 없으면 `403 Forbidden` 상태 코드를 반환합니다.
        - 참여 정보가 없으면 `404 Not Found` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    6. **예외 처리**
        - **인증 실패:** `401 Unauthorized` 반환.
        - **나가기 권한 없음:** `403 Forbidden` 반환.
        - **참여 정보 없음:** `404 Not Found` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 커피챗 대화 내역 조회

- API 명세:
    - `GET /api/v1/coffee-chats/coffeechatId}/messages`
    - 요청: `GET`
    - API Endpoint: `/api/v1/coffee-chats/coffeechatId}/messages`
    - Path Parameter:
        - `coffeechatId`: (필수) 메시지를 전송할 커피챗 방의 고유 ID
- 권한:
    - 인증된 사용자 중 해당 커피챗 방에 참여하고 있는 사용자

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 쿼리 파라미터:
        - `cursor` : 마지막으로 조회된 메시지 ID (Cursor 기반 페이지네이션)
        - `limit` : 조회할 메시지 개수 (기본값: 20개)
        - `order`:  정렬 방향 (`asc`, `desc`) (기본값: `asc`)
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **권한 확인:**
        - URL Path 파라미터 `{coffeechatId}`에 해당하는 커피챗 방 정보를 조회합니다.
        - 해당 커피챗 방의 참여자 목록을 조회하여 토큰에서 추출한 `userId`가 포함되어 있는지 확인합니다. 참여하고 있지 않다면 `403 Forbidden` 상태 코드를 반환합니다.
        - 커피챗 방 자체가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **쿼리 파라미터 처리:**
        - `cursor`, `limit`, `order` 쿼리 파라미터 값을 확인합니다.
        - `limit`의 경우 기본값(20)을 적용하고, 최대 limit 값을 서버 설정에 따라 제한합니다.
        - `order`의 경우 `asc` 또는 `desc` 값만 허용하며, 유효하지 않은 값은 기본값(`asc`)으로 처리하거나 `400 Bad Request`를 반환합니다.
    4. **메시지 목록 조회:**
        - `messages` 테이블에서 `coffeechatId`와 일치하는 메시지를 조회합니다.
        - `cursor`가 제공된 경우, 해당 `messageId`를 기준으로 이전 또는 이후의 메시지를 조회합니다 (정렬 순서에 따라).
        - `limit`에 지정된 개수만큼 메시지를 조회합니다.
        - `order`에 따라 메시지를 정렬합니다 (`createdAt` 기준).
    5. **응답:**
        - 조회된 메시지 목록과 페이징 정보를 JSON 형태로 `200 OK` 상태 코드와 함께 응답합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 권한이 없으면 `403 Forbidden` 상태 코드를 반환합니다.
        - 커피챗 방이 없으면 `404 Not Found` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    6. **예외 처리**
        - **잘못된 쿼리 파라미터:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **접근 권한 없음:** `403 Forbidden` 반환.
        - **커피챗 방 없음:** `404 Not Found` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.
    

---

#### 커피챗 후기 작성

- API 명세:
    - `POST /api/v1/coffee-chats/{coffeechatId}/review`
    - 요청: `POST`
    - API Endpoint: `/api/v1/coffee-chats/coffeechatId}/review`
    - Path Parameter:
        - `coffeechatId`: (필수) 후기를 저장할 커피챗 방의 고유 ID
    
- 권한:
    - 해당 커피챗 방에 참여했던 사용자만 후기를 작성할 수 있습니다.
    - 한 번의 커피챗에 대해 하나의 후기만 작성할 수 있습니다. 이미 후기를 작성한 사용자는 다시 작성할 수 없도록 처리해야 합니다.

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
        
        ```json
        {
          "text": "반가웠습니다! 다음에 또 커피마셔요~",
          "imageUrls": [
            "https://your-cdn.com/reviews/review1.png",
            "https://your-cdn.com/reviews/review2.png"
          ]
        }
        ```
        
        - `text`: (선택) 전송할 텍스트 메시지 내용입니다. 이미지 없이 텍스트만 전송할 수 있습니다.
        - `imageUrls`: (선택) 전송할 이미지 URL 목록입니다. 텍스트 없이 이미지 또는 텍스트와 함께 이미지를 전송할 수 있습니다.
            - 각 URL은 접근 가능한 이미지 파일이어야 합니다.
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 Header의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **권한 확인:**
        - URL Path 파라미터 `{coffeechatId}`에 해당하는 커피챗 방 정보를 조회합니다.
        - 해당 커피챗 방의 참여자 목록을 조회하여 토큰에서 추출한 `userId`가 포함되어 있는지 확인합니다. 참여 기록이 없다면 `403 Forbidden` 상태 코드를 반환합니다.
        - 해당 커피챗에 대해 이미 현재 사용자가 작성한 후기가 있는지 확인합니다. 후기가 이미 존재한다면 `403 Forbidden` 상태 코드를 반환합니다.
        - 커피챗 방 자체가 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **요청 Body 검증:**
        - 요청 Body를 JSON 형태로 파싱합니다.
            - `text` 가 존재하는지 확인합니다. 둘 다 없는 경우 `400 Bad Request` 상태 코드를 반환합니다.
            - `imageUrls`가 제공된 경우, 각 URL의 형식이 유효한지 기본적인 검증을 진행합니다.
    4. **후기 저장:**
        - 유효성 검증을 통과한 요청 데이터를 기반으로 새로운 후기 레코드를 생성하여 후기 테이블 (예: `reviews`)에 INSERT합니다.
        - 저장 시 `coffeechatId`, `userId` (토큰에서 추출), `text`, `imageUrls`, `createdAt` 등의 정보를 저장합니다.
    5. **응답:**
        - 후기 작성이 성공하면 `201 Created` 상태 코드와 함께 생성된 후기의 상세 정보를 응답 Body에 JSON 형태로 담아 반환합니다.
        - 유효성 검증 실패 시 `400 Bad Request` 상태 코드를 반환합니다.
        - 인증 실패 시 `401 Unauthorized` 상태 코드를 반환합니다.
        - 권한이 없으면 `403 Forbidden` 상태 코드를 반환합니다.
        - 커피챗 방이 없으면 `404 Not Found` 상태 코드를 반환합니다.
        - 서버 내부 오류가 발생하면 `500 Internal Server Error` 상태 코드와 함께 오류 메시지를 반환합니다.
    6. **예외 처리**
        - **잘못된 요청:** `400 Bad Request` 반환.
        - **인증 실패:** `401 Unauthorized` 반환.
        - **후기 작성 권한 없음:** `403 Forbidden` 반환.
        - **커피챗 방 없음:** `404 Not Found` 반환.
        - **데이터베이스 오류:** `500 Internal Server Error`와 오류 메시지 로깅 및 반환.

---

#### 커피챗 후기 조회

- API 명세:
    - `GET /api/v1/coffee-chats/{coffeechatId}/review`
    - 요청: `GET`
    - API Endpoint: `/api/v1/coffee-chats/{coffeechatId}/review`
    - Path Parameter:
        - `coffeechatId`: (필수) 후기를 조회할 커피챗 방의 고유 ID
- 권한:
    - 

- 구현 상세:
    - 요청 (Request Header):
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **권한 확인:**
        - URL path의 `{coffeechatId}`에 해당하는 커피챗 방 정보를 조회합니다.
        - 해당 커피챗 방에 토큰에서 추출한 `userId`를 가진 사용자가 참여했었는지 확인합니다.
        - 참여했었던 기록이 없다면 `403 Forbidden` 상태 코드를 반환합니다.
    3. **후기 조회:**
        - `coffeechatId`에 해당하는 커피챗 방의 후기 정보를 데이터베이스에서 조회합니다.
        - 일반적으로 커피챗 당 하나의 후기만 존재한다고 가정할 수 있습니다.
        - 후기가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
    4. **응답 생성:**
        - 조회된 후기 정보를 JSON 형식으로 응답합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    5. 예외 처리
        - **유효하지 않은 `coffeechatId`:** 요청한 `coffeechatId`에 해당하는 커피챗 방이 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **권한 부족:** 해당 커피챗 방에 참여했던 기록이 없는 사용자가 요청한 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **후기 없음:** 해당 `coffeechatId`에 대한 후기 정보가 없는 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 조회 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.

---

### **사용 기술 (Optional)**

---

### **이외 고려사항들 (Other Considerations) (Optional)**

---

### **함께 논의하고 싶은 내용 (Open Questions) (Optional)**
---

### **용어 정의 (Glossary) (Optional)**

---

## 5. 챌린지 도메인 테크스펙
### **배경 (Background)**

사용자들의 건강 증진, 새로운 습관 형성, 또는 특정 목표 달성을 장려하기 위해 챌린지 기능을 도입합니다. 이 기능을 통해 사용자는 다양한 형태의 목표 기반 활동에 참여하고, 서로 동기 부여하며, 소정의 보상을 얻을 수 있습니다.

---

### **목표가 아닌 것 (Non-goals) (Optional)**

- **실시간 알림 기능:** 챌린지 진행 상황 업데이트, 댓글 알림 등의 실시간 알림 기능은 이번 단계에서는 구현하지 않습니다. 추후 확장 대상으로 고려합니다.
- **외부 서비스 연동:** Fitbit, Apple Health 등 외부 건강 관리 플랫폼과의 연동은 이번 단계에서는 고려하지 않습니다.
- **상세 통계 및 분석:** 챌린지 참여율, 완료율 등에 대한 상세 통계 및 분석 기능은 이번 단계에서는 포함하지 않습니다. 관리자 대시보드 기능 확장 시 고려할 수 있습니다.
- **커뮤니티 기능 강화:** 챌린지 내에서의 그룹 활동, 친구 맺기 등의 소셜 기능 강화는 이번 단계에서는 다루지 않습니다.

### **설계 및 기술 자료 (Architecture and Technical Documentation)**

### **API 명세 (API Specifications)**

- 목차:
    - [챌린지 생성](#챌린지-생성)
    - [챌린지 삭제](#챌린지-삭제)
    - [챌린지 목록 조회](#챌린지-목록-조회)
    - [챌린지 상세 조회](#챌린지-상세-조회)
    - [챌린지 댓글 작성](#챌린지-댓글-작성)
    - [챌린지 댓글 전체 조회](#챌린지-댓글-전체-조회)
    - [챌린지 댓글 수정](#챌린지-댓글-수정)
    - [챌린지 댓글 삭제](#챌린지-댓글-삭제)
    - [챌린지 참여](#챌린지-참여)
    - [챌린지 참여 취소](#챌린지-참여-취소)

---

#### 챌린지 생성

- API 명세:
    - `POST /api/v1/challenges`
    
- 권한:
    - 인증된 사용자 (본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body)
    
    ```json
    {
      "title": "하루 한 잔 디카페인 챌린지",
      "goal": "7일간 디카페인 음료 마시기",
      "reward": 30,
      "description": "디카페인 습관을 들이기 위한 7일 간의 도전!",
      "startDate": "2025-05-01",
      "endDate": "2025-05-07",
      "tags": ["디카페인", "건강", "습관"],
      "imageUrl": "https://your-cdn.com/images/challenge001.png"
    }
    
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다. 이 `userId`가 생성되는 챌린지의 `creatorId`가 됩니다.
    2. **요청 본문 검증:**
        - 요청 본문의 JSON 형식이 올바른지 확인합니다.
        - 필수 필드 (`title`, `goal`, `reward`, `startDate`, `endDate`)가 모두 포함되어 있는지 확인합니다.
        - 각 필드의 데이터 타입 및 값의 유효성을 검증합니다.
            - `title`: 비어 있지 않은 문자열이어야 합니다.
            - `goal`: 비어 있지 않은 문자열이어야 합니다.
            - `reward`: 0 이상의 숫자여야 합니다.
            - `startDate`: `endDate` 이전의 유효한 날짜 형식이어야 합니다.
            - `endDate`: `startDate` 이후의 유효한 날짜 형식이어야 합니다.
            - `tags`: 문자열 배열 형식이어야 합니다.
            - `imageUrl`: 유효한 URL 형식인지 기본적인 검증을 수행할 수 있습니다.
        - 유효성 검사에 실패하면 `400 Bad Request` 상태 코드와 함께 오류 메시지를 반환합니다.
    3. **챌린지 저장:**
        - 새로운 챌린지 객체를 생성하고, 추출한 `userId`, 요청 본문의 `title`, `goal`, `reward`, `description`, `startDate`, `endDate`, `tags`, `imageUrl`, 그리고 현재 시각을 저장합니다.
        - 생성된 챌린지 객체를 데이터베이스에 저장하고, 고유한 `challengeId`를 할당합니다.
    4. **응답 생성:**
        - 성공적으로 챌린지를 저장하면 `201 Created` 상태 코드를 반환합니다.
        - 응답 본문에는 생성된 챌린지의 상세 정보 (`challengeId`, `creatorId`, `title`, `goal`, `reward`, `description`, `startDate`, `endDate`, `tags`, `imageUrl`, `createdAt`)를 JSON 형식으로 담아 반환합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    

---

#### 챌린지 삭제

- API 명세:
    - `DELETE /api/v1/challenges/{challengeId}`
    
- 권한:
    - 인증된 사용자로서, **해당 챌린지를 생성한 사용자**만이 챌린지를 삭제할 수 있습니다.

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **권한 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지 정보를 데이터베이스에서 조회합니다.
        - 챌린지가 존재하지 않는 경우 `404 Not Found` 상태 코드를 반환합니다.
        - 조회된 챌린지의 `userId`와 토큰에서 추출한 `userId`가 일치하는지 확인합니다.
        - 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    3. **챌린지 삭제:**
        - `challengeId`에 해당하는 챌린지 정보를 데이터베이스에서 삭제합니다.
        - 관련된 다른 데이터 (예: 해당 챌린지에 참여한 사용자 정보 등)를 cascade 방식으로 삭제합니다.
    4. **응답 생성:**
        - 성공적으로 챌린지를 삭제하면 `204 No Content` 상태 코드를 반환합니다. 응답 본문은 없습니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    5. 예외 처리
        - **유효하지 않은 `challengeId`:** 요청한 `challengeId`에 해당하는 챌린지가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **삭제 권한 없음:** 해당 챌린지를 생성하지 않은 사용자가 삭제를 시도하는 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 삭제 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 목록 조회

- API 명세:
    - `GET /api/v1/challenges`
    
- 권한:
    - 인증된 사용자 (본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 쿼리 파라미터
        - `status`: (선택) 챌린지 상태 필터링 (예: `active`, `upcoming`, `ended`). 정의되지 않은 값은 무시하거나 오류를 반환할 수 있습니다.
        - `keyword`: (선택) 챌린지 제목 또는 설명에 포함된 키워드로 검색합니다.
        - `sort`: (선택) 정렬 기준 (예: `createdAt_desc`, `startDate_asc`, `reward_desc`). 정의되지 않은 값은 기본 정렬 방식을 따릅니다.
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다. (현재는 단순히 인증된 사용자인지만 확인하고, 특정 사용자의 챌린지만을 필터링하지는 않습니다. 필요에 따라 본인의 챌린지만 조회하는 기능을 추가할 수 있습니다.)
    2. **요청 파라미터 처리:**
        - `status` 쿼리 파라미터가 제공된 경우, 해당 상태에 맞는 챌린지만을 필터링합니다. 유효하지 않은 상태 값은 무시하거나 오류를 반환할 수 있습니다.
        - `keyword` 쿼리 파라미터가 제공된 경우, 챌린지 제목이나 설명에 해당 키워드가 포함된 챌린지만을 검색합니다. 대소문자 구분 여부 및 검색 방식 (부분 일치, 완전 일치 등)을 결정해야 합니다.
        - `sort` 쿼리 파라미터가 제공된 경우, 지정된 기준에 따라 챌린지 목록을 정렬합니다. 가능한 정렬 기준 (예: 생성일 내림차순, 시작일 오름차순, 보상 내림차순 등)을 정의하고 구현해야 합니다.
    3. **챌린지 목록 조회:**
        - 데이터베이스에서 조건에 맞는 챌린지 목록을 조회합니다.
        - 페이징 처리를 고려하여 `limit` 및 `offset` 등의 쿼리 파라미터를 추가할 수 있습니다.
    4. **응답 생성:**
        - 조회된 챌린지 목록을 JSON 배열 형태로 응답합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    5. 예외 처리
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **잘못된 쿼리 파라미터:** 유효하지 않은 `status` 값이나 `sort` 값을 전달한 경우 `400 Bad Request` 상태 코드를 반환할 수 있습니다.
        - **서버 오류:** 데이터베이스 조회 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 상세 조회

- API 명세:
    - `GET /api/v1/challenges/{challengeId}`
    
- 권한:
    - 인증된 사용자 (본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **챌린지 조회:**
        - URL path의 `{challengeId}`에 해당하는 챌린지 정보를 데이터베이스에서 조회합니다.
        - 챌린지가 존재하지 않는 경우 `404 Not Found` 상태 코드를 반환합니다.
    3. **응답 생성:**
        - 조회된 챌린지 상세 정보를 JSON 형식으로 응답합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    4. 예외 처리
        - **유효하지 않은 `challengeId`:** 요청한 `challengeId`에 해당하는 챌린지가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **접근 권한 없음 (선택 사항):** 필요에 따라 특정 조건의 사용자에게만 상세 조회 권한을 부여하고, 그렇지 않은 경우 `403 Forbidden` 상태 코드를 반환할 수 있습니다. (현재 명세에서는 모든 인증된 사용자에게 접근 권한이 있다고 가정합니다.)
        - **서버 오류:** 데이터베이스 조회 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 댓글 작성

- API 명세:
    - `POST /api/v1/challenges/{challengeId}/comments`
    
- 권한:
    - 인증된 사용자로서, **해당 챌린지에 참여하고 있는 사용자**만이 댓글을 작성할 수 있습니다.

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```json
    {
    	"contents": "정말 기대되요!"
    }
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다. 이 `userId`가 생성되는 댓글의 `userId`가 됩니다.
    2. **권한 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지 정보를 데이터베이스에서 조회합니다.
        - 챌린지가 존재하지 않는 경우 `404 Not Found` 상태 코드를 반환합니다.
        - 토큰에서 추출한 `userId`를 가진 사용자가 해당 챌린지에 참여하고 있는지 확인합니다. 참여하고 있지 않다면 `403 Forbidden` 상태 코드를 반환합니다.
    3. **요청 본문 검증:**
        - 요청 본문의 JSON 형식이 올바른지 확인합니다.
        - 필수 필드인 `contents`가 포함되어 있는지 확인하고, 내용이 비어 있지 않은지 검증합니다.
        - 필요에 따라 댓글 내용의 길이 제한 등을 검증할 수 있습니다.
        - 유효성 검사에 실패하면 `400 Bad Request` 상태 코드와 함께 오류 메시지를 반환합니다.
    4. **댓글 저장:**
        - 새로운 댓글 객체를 생성하고, path 파라미터의 `challengeId`, 토큰에서 추출한 `userId`, 요청 본문의 `contents`, 그리고 현재 시각을 저장합니다.
        - 생성된 댓글 객체를 데이터베이스에 저장하고, 고유한 `commentId`를 할당합니다.
    5. **응답 생성:**
        - 성공적으로 댓글을 저장하면 `201 Created` 상태 코드를 반환합니다.
        - 응답 본문에는 생성된 댓글의 상세 정보 (`commentId`, `challengeId`, `userId`, `contents`, `createdAt`)를 JSON 형식으로 담아 반환합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    6. 예외 처리
        - **유효하지 않은 `challengeId`:** 요청한 `challengeId`에 해당하는 챌린지가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **댓글 작성 권한 없음:** 해당 챌린지에 참여하고 있지 않은 사용자가 댓글 작성을 시도하는 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **잘못된 요청 본문:** 요청 본문의 JSON 형식이 잘못되었거나, 필수 필드 (`contents`)가 누락되었거나 비어 있는 경우 `400 Bad Request` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 저장 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 댓글 전체 조회

- API 명세:
    - `GET /api/v1/challenges/{challengeId}/comments`
    
- 권한:
    - 인증된 사용자 (본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **권한 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지 정보를 데이터베이스에서 조회합니다.
        - 챌린지가 존재하지 않는 경우 `404 Not Found` 상태 코드를 반환합니다.
        - 토큰에서 추출한 `userId`를 가진 사용자가 해당 챌린지에 참여하고 있는지 확인합니다. 참여하고 있지 않다면 `403 Forbidden` 상태 코드를 반환합니다.
    3. **댓글 목록 조회:**
        - `challengeId`에 해당하는 챌린지의 댓글 목록을 데이터베이스에서 조회합니다.
    4. **응답 생성:**
        - 조회된 댓글 목록을 `comments` 필드에 담아 응답합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    5. 예외 처리
        - **유효하지 않은 `challengeId`:** 요청한 챌린지가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **댓글 조회 권한 없음:** 해당 챌린지에 참여하고 있지 않은 사용자가 댓글 목록 조회를 시도하는 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 조회 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 댓글 수정

- API 명세:
    - `PATCH /api/v1/challenges/{challengeId}/comments/{commentId}`
    
- 권한:
    - 인증된 사용자로서, **본인이 작성한 댓글**만 수정할 수 있습니다.

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body):
    
    ```json
    {
    	"contents": "정말 기대되요ㅎㅎ"
    }
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **객체 존재 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지가 존재하는지 확인합니다. 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - URL path의 `{commentId}`에 해당하는 댓글이 존재하는지 확인합니다. 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **수정 권한 확인:**
        - 조회된 댓글의 `userId`와 토큰에서 추출한 `user_id`가 일치하는지 확인합니다. 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    4. **요청 본문 검증:**
        - 요청 본문의 JSON 형식이 올바른지 확인합니다.
        - 필수 필드인 `contents`가 포함되어 있는지 확인하고, 내용이 비어 있지 않은지 검증합니다.
        - 필요에 따라 댓글 내용의 길이 제한 등을 검증할 수 있습니다.
        - 유효성 검사에 실패하면 `400 Bad Request` 상태 코드와 함께 오류 메시지를 반환합니다.
    5. **댓글 수정:**
        - `{commentId}`에 해당하는 댓글의 `contents`를 요청 본문의 값으로 업데이트하고, `updatedAt` 필드를 현재 시각으로 업데이트합니다.
        - 업데이트된 댓글 정보를 데이터베이스에 저장합니다.
    6. **응답 생성:**
        - 성공적으로 댓글을 수정하면 `200 OK` 상태 코드를 반환합니다.
        - 응답 본문에는 수정된 댓글의 상세 정보 (`commentId`, `challengeId`, `userId`, `contents`, `createdAt`, `updatedAt`)를 JSON 형식으로 담아 반환합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    7. 예외 처리
        - **유효하지 않은 `challengeId`:** 요청한 `challengeId`에 해당하는 챌린지가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **댓글 작성 권한 없음:** 해당 챌린지에 참여하고 있지 않은 사용자가 댓글 작성을 시도하는 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **잘못된 요청 본문:** 요청 본문의 JSON 형식이 잘못되었거나, 필수 필드 (`contents`)가 누락되었거나 비어 있는 경우 `400 Bad Request` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 저장 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 댓글 삭제

- API 명세:
    - `DELETE /api/v1/challenges/{challengeId}/comments/{commentId}`
    
- 권한:
    - 인증된 사용자로서, **본인이 작성한 댓글**만 삭제할 수 있습니다.

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **객체 존재 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지가 존재하는지 확인합니다. 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - URL path의 `{commentId}`에 해당하는 댓글이 존재하는지 확인합니다. 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **삭제 권한 확인:**
        - 조회된 댓글의 `userId`와 토큰에서 추출한 `userId`가 일치하는지 확인합니다. 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    4. **댓글 삭제:**
        - `{commentId}`에 해당하는 댓글 정보를 데이터베이스에서 삭제합니다.
    5. **응답 생성:**
        - 성공적으로 댓글을 삭제하면 `204 No Content` 상태 코드를 반환합니다. 응답 본문은 없습니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    6. 예외 처리
        - **유효하지 않은 `challengeId` 또는 `commentId`:** 요청한 챌린지 또는 댓글이 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **삭제 권한 없음:** 본인이 작성하지 않은 댓글을 삭제하려고 시도하는 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 삭제 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.

---

#### 챌린지 참여

- API 명세:
    - `POST /api/v1/challenges/{challengeId}/member`
    - **HTTP Method:** `POST`
    - **API Endpoint:** `/api/v1/challenges/{challengeId}/member`
    - **Path Parameter:**
        - `challengeId`: (필수) 참여하고자 하는 챌린지의 고유 ID
- 권한:
    - 인증된 사용자 (본인의 데이터에만 접근 가능)

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
    - 요청 (Request Body): X
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다. 이 `userId`가 참여하는 사용자의 ID가 됩니다.
    2. **챌린지 존재 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지 정보를 데이터베이스에서 조회합니다.
        - 챌린지가 존재하지 않는 경우 `404 Not Found` 상태 코드를 반환합니다.
    3. **참여 가능 여부 확인:**
        - 해당 챌린지가 현재 참여 가능한 상태인지 확인합니다. (예: 챌린지 시작일 이전이거나 종료일 이후가 아닌지)
        - 토큰에서 추출한 `userId`가 이미 해당 챌린지에 참여하고 있는지 확인합니다. 이미 참여하고 있다면 `403 Forbidden` 상태 코드를 반환합니다.
        - 필요에 따라 챌린지 참여 인원 제한 등을 확인할 수 있습니다.
    4. **챌린지 참여 정보 저장:**
        - 새로운 챌린지 참여 정보를 생성하고, path 파라미터의 `challengeId`, 토큰에서 추출한 `userId`, 그리고 현재 날짜를 저장합니다.
        - 생성된 참여 정보를 데이터베이스에 저장합니다.
    5. **응답 생성:**
        - 성공적으로 챌린지에 참여하면 `201 Created` 상태 코드를 반환합니다.
        - 응답 본문에는 참여한 챌린지 ID, 사용자 ID, 참여 날짜를 JSON 형식으로 담아 반환합니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    6. 예외 처리
        - **유효하지 않은 `challengeId`:** 참여하려는 챌린지가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **참여 권한 없음:**
            - 이미 참여한 챌린지에 다시 참여하려고 시도하는 경우 `403 Forbidden` 상태 코드를 반환합니다.
            - 챌린지 기간이 아니거나 참여가 불가능한 상태인 경우 `403 Forbidden` 상태 코드를 반환할 수 있습니다.
        - **서버 오류:** 데이터베이스 저장 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

#### 챌린지 참여 취소

- API 명세:
    - `DELETE /api/v1/challenges/{challengeId}/member/{memberId}`
    
- 권한:
    - 인증된 사용자로서, **본인의 참여 기록**만 취소할 수 있습니다. 즉, 토큰에서 추출한 `user_id`와 path 파라미터의 `{memberId}`가 일치해야 합니다.

- 구현 상세:
    - 요청 (Request Header)
    
    ```sass
    Authorization: Bearer {ACCESS_TOKEN}
    ```
    
- 처리 로직:
    1. **인증 확인:**
        - 요청 헤더의 `Authorization` 필드에서 Bearer 토큰을 추출합니다.
        - 추출된 토큰의 유효성을 검증합니다.
        - 토큰에서 사용자 식별 정보 (`userId`)를 추출합니다.
    2. **객체 존재 확인:**
        - URL path의 `{challengeId}`에 해당하는 챌린지가 존재하는지 확인합니다. 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
        - URL path의 `{memberId}`에 해당하는 사용자 정보가 존재하는지 확인합니다. 존재하지 않으면 `404 Not Found` 상태 코드를 반환합니다.
    3. **취소 권한 확인:**
        - 토큰에서 추출한 `userId`와 URL path의 `{memberId}`가 일치하는지 확인합니다. 일치하지 않으면 `403 Forbidden` 상태 코드를 반환합니다.
    4. **챌린지 참여 취소:**
        - `{challengeId}`와 `{memberId}`에 해당하는 챌린지 참여 정보를 데이터베이스에서 삭제합니다.
    5. **응답 생성:**
        - 성공적으로 챌린지 참여를 취소하면 `204 No Content` 상태 코드를 반환합니다. 응답 본문은 없습니다.
        - 오류가 발생한 경우, 적절한 HTTP 상태 코드와 오류 메시지를 담아 응답합니다.
    6. 예외 처리
        - **유효하지 않은 `challengeId` 또는 `memberId`:** 참여 취소를 요청한 챌린지 또는 사용자 정보가 존재하지 않을 경우 `404 Not Found` 상태 코드를 반환합니다.
        - **인증 실패:** 유효하지 않거나 누락된 `Authorization` 헤더의 경우 `401 Unauthorized` 상태 코드를 반환합니다.
        - **취소 권한 없음:** 토큰의 `user_id`와 `{memberId}`가 일치하지 않는 경우 `403 Forbidden` 상태 코드를 반환합니다.
        - **서버 오류:** 데이터베이스 삭제 실패 등 서버 내부 오류가 발생한 경우 `500 Internal Server Error` 상태 코드를 반환합니다.
    

---

### **사용 기술 (Optional)**

---

### **이외 고려사항들 (Other Considerations) (Optional)**

---

### **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

---

### **용어 정의 (Glossary) (Optional)**

---

## 6. 웹소켓 테크스펙
### **배경 (Background)**

작성 배경 및 목적

- 저희 팀에서 제공하는 `Cafeboo` 서비스의 V2에 들어가게 될 채팅 서비스 구현에 사용하게 될 WebSocket 및 STOMP 프로토콜의 구현 방안을 정의합니다.

주요 내용

- WebSocket 및 STOMP 기반의 채팅 시스템 아키텍처, 메시지 프로토콜, 보안, 확장성 및 운영 방안을 다룹니다.

---

### **목표가 아닌 것 (Non-goals) (Optional)**

- **실시간 알림 기능:** 챌린지 진행 상황 업데이트, 댓글 알림 등의 실시간 알림 기능은 이번 단계에서는 구현하지 않습니다. 추후 확장 대상으로 고려합니다.
- **외부 서비스 연동:** Fitbit, Apple Health 등 외부 건강 관리 플랫폼과의 연동은 이번 단계에서는 고려하지 않습니다.
- **상세 통계 및 분석:** 챌린지 참여율, 완료율 등에 대한 상세 통계 및 분석 기능은 이번 단계에서는 포함하지 않습니다. 관리자 대시보드 기능 확장 시 고려할 수 있습니다.
- **커뮤니티 기능 강화:** 챌린지 내에서의 그룹 활동, 친구 맺기 등의 소셜 기능 강화는 이번 단계에서는 다루지 않습니다.

---

### **설계 및 기술 자료 (Architecture and Technical Documentation)**
#### 선정 기술

- `WebSocket`
    
    정의: 웹 브라우저와 서버 간의 전이중(full-duplex) 통신 채널을 제공하는 프로토콜.
    
- `STOMP`
    
    정의: WebSocket 위에서 동작하는 메시징 프로토콜. Pub/Sub 모델을 쉽게 구현할 수 있도록 지원.
    

#### 기술 선택 배경

채팅 서비스를 구현하기 위해 실시간 통신을 할 수 있는 방법이 필요하다고 생각했고, 최종적으로 WebSocket 및 STOMP 프로토콜을 활용해 구현하기로 결정했습니다. 실시간 통신을 구현할 수 있는 다른 기술적 대안들이 존재하지만 서비스의 요구사항과 특성을 고려했을 때 WebSocket이 가장 적합하다고 판단했습니다.

`WebSocket` 

웹소켓은 기존 HTTP 통신의 한계로 제시된 대안입니다. Web Socket (WS)라는 프로토콜 규약에서 사용되며HTTP나 HTTPS가 TCP 3-way handshake를 통해 접속한 이후, 웹소켓 이용 시 HTTP Upgrade header를 사용해 HTTP나 HTTPS에서 Web Socket 프로토콜로 전환시킵니다. 

그러므로 Web Socket 프로토콜은 HTTP 프로토콜을 대체하는 개념은 아니고 상호보완하는 개념에 가깝습니다.

WebSocket 및 STOMP 선정의 정당성

채팅 서비스 구현에 사용할 기술 선정에 있어서 고려한 기준은 `양방향성` , `낮은 지연 시간`, `효율적 자원 사용` 이라는 기준을 만족하는가 입니다. 

- 양방향성
    - WebSocket은 한 번의 핸드셰이크 이후 클라이언트와 서버 간에 **지속적인 양방향 통신 채널**을 제공합니다. 즉, 데이터는 클라이언트에서 서버로, 그리고 그 반대로 독립적이고 동시에 전송될 수 있으며 여러 요청이 필요하거나 응답을 기다릴 필요가 없습니다.
    - 간단한 구현 방식인 `Long Polling` 으로도 구현할 수 있지만 Long Polling 방식의 성능은 난이도에 반비례합니다. WebSocket의 경우 한 번의 요청으로 형성된 통신 채널을 재활용하지만 Long Polling 방식의 경우 매 요청 - 응답마다 새로운 연결이 요청되어야 합니다. 새로운 연결을 기다리고, 생성하는 데 오버헤드가 발생해 일반적으로 실시간성이 중요한 채팅 기능에 이용 시 UX 측면에서 부정적일 것으로 판단했습니다.
    - `Server-Sent Events (SSE)` 방식을 이용할 경우 서버에 이벤트 발생 시 클라이언트에게 데이터를 송신할 수 있습니다. 해당 방식의 경우 연결을 기다리고, 생성하는 데 발생하는 오버헤드는 없지만 서버 → 클라이언트가 아닌 클라이언트 → 서버로의 메시지를 보내는 채팅 서비스의 본질적인 요구사항을 직접적으로 만족시키지 못합니다. 또한, SSE의 경우 클라이언트의 메시지 전송을 위해서는 별도의 HTTP 요청 채널이 필요하며 개발 기간을 고려했을 때 구현이 다소 복잡할 수도 있겠다고 판단했습니다.
    
- 낮은 지연 시간 및 효율적 자원 사용
    - `웹소켓 연결`은 HTTP를 통해 클라이언트와 서버 간에 일련의 핸드쉐이크 과정이 발생합니다. 핸드쉐이크 이후 연결이 지속적으로 유지되며 이벤트 기반의 메시지를 클라이언트 또는 서버에서 보내고, 상대방은 이에 응답할 수 있습니다. 메시지는 HTTP 헤더가 없는 데이터 프레임의 형태로 주고 받으며 요청/응답 과정이 필요하지 않기에 `데이터 전송에 발생하는 오버헤드가 적다`는 장점을 가집니다.
    - **`Long Polling`**은 각 메시지 교환마다 새로운 HTTP 요청/응답이 발생하므로, 연결 설정 및 해제에 따른 **잦은 오버헤드**가 발생하여 지연 시간이 길어지고 서버 자원 소모가 큽니다.

STOMP

- 메시지 구조 및 표준화된 형식 제공
    - WebSocket 만으로 채팅에 들어가는 기능들을 구현하는 것에는 많은 시간이 소요될 것입니다. WebSocket은 단순히 텍스트 또는 바이너리 메시지를 전송할 뿐으로 "채팅 메시지"인지, "구독 요청"인지, "에러 메시지"인지 등을 구분하기 위해서는 개발자가 직접 내용을 정의할 필요성이 있습니다.
    - STOMP는 WebSocket을 통해 전송되는 메시지에 대해 공통 구조를 적용해 어떤 유형의 메시지인지 쉽게 식별하도록 도와줍니다. HTTP에서 전송되는 데이터 구조와 유사하게 `command`, `header`, `body`의 구조로 데이터를 구조화하며 메시지의 정보를 쉽게 이해할 수 있도록 도와줍니다.
    - 이는 클라이언트와 서버가 서로의 메시지를 **쉽게 이해하고 파싱**할 수 있게 하여 개발 복잡성을 크게 줄여줍니다. 마치 HTTP가 웹 통신을 표준화했듯이, STOMP는 WebSocket을 통한 메시징을 표준화하는 역할을 합니다.
    
- 발행-구독 (Publish-Subscribe) 모델의 용이성:
    - `Cafeboo` 서비스의 기획하며 생각했던 채팅은 실시간 채팅 서비스에 가깝습니다. 그렇기에 "채팅방"이나 "주제(Topic)"에 메시지를 발행하고, 해당 주제를 구독한 여러 클라이언트에게 메시지를 전달하는 `발행-구독(Pub/Sub) 모델` 의 필요성을 느꼈습니다.
    - STOMP에서는 **Destination(목적지)** 개념을 통해 Pub/Sub 모델을 직관적으로 구현할 수 있습니다. 특정 Destination을 `SUBSCRIBE`하여 가입한 채팅방에서 발생하는 메시지를 받고, `SEND` 프레임을 통해 해당 Destination으로 메시지를 보내는 것으로 같은 채팅방 내의 인원들을 대상으로 하는 채팅을 전송할 수 있습니다.
    - raw WebSocket으로 Pub/Sub 기능을 구현하는 것도 가능하지만 장점에 비해 단점이 더욱 많다고 판단했습니다. 개발자가 직접 개발하기에 STOMP에 비해 일부분에서 더 높은 유연성을 가집니다. 하지만, 서버에서 각 클라이언트가 어떤 메시지를 받을지 직접 관리하고 메시지를 수동으로 브로드캐스팅하는 복잡한 로직을 개발해야 하기 때문에 trade-off가 크다고 생각합니다. STOMP는 이러한 부분을 추상화하여 개발자가 비즈니스 로직에 더 집중할 수 있게 도와주므로 현재 단계에서 조금 더 적합해 보입니다.
    
- 메시지 라우팅 및 처리의 용이성
    - 비즈니스 로직에 더 집중할 수 있는 장점 중 일부로 현재 BE에서 사용하는 Spring Boot에서는 STOMP를 활용하기 위한 지원이 준비되어 있습니다. `@MessageMapping` 어노테이션 등을 통해 특정 Destination으로 들어오는 메시지를 손쉽게 특정 핸들러 메서드에 매핑할 수 있습니다.
    - `destination` 헤더를 통해 메시지를 특정 컨트롤러나 메시지 브로커로 효율적으로 라우팅할 수 있습니다.

---

### **API 명세 (API Specifications)**

- 목차:
    - [WebSocket Endpoint](#챌린지-생성)
    - [STOMP `CONNECT` Frame](#STOMP-CONNECT-Frame)
    - [STOMP `SUBSCRIBE` Frame](#STOMP-SUBSCRIBE-Frame)
    - [STOMP `UNSUBSCRIBE` Frame](#STOMP-UNSUBSCRIBE-Frame)
    - [STOMP SEND Frame (Client to Server)](#stomp-send-frame-클라이언트---서버)

---

#### WebSocket Endpoint

- 엔드포인트 명세:
    - URL: `wss://cafeboo.com/ws`
    - 설명: 클라이언트가 WebSocket 연결을 수립하기 위한 기본 엔드포인트입니다.
    

---

#### STOMP `CONNECT` Frame

- 목적: STOMP 브로커와의 연결을 시작합니다.
- 전송:
    
    ```sass
    CONNECT
    accept-version:1.1,1.2
    heart-beat:10000,10000
    Authorization: Bearer <JWT_TOKEN>
    
    ^@
    ```
    
    - 헤더
        - `accept-version` : 클라이언트가 지원하는 STOMP 버전
        - `heart-beat` : 클라이언트 송/수신 하트비트 간격, ms
        - `Authorization`: `Bearer <JWT_TOKEN>` (사용자 인증을 위한 JWT 토큰. WebSocket 핸드셰이크 시 HTTP 헤더로 전달될 수도 있음)
    - 바디
        - X
- 응답
    - `CONNECTED`
        
        ```sass
        CONNECTED
        version:1.2
        heart-beat:0,0
        session:<session-id>
        
        ^@
        ```
        
    - `ERROR`
        - 인증 실패, 프로토콜 오류 등 발생 시 `ERROR` 프레임으로 응답하고 연결이 종료될 수 있습니다.

---

#### STOMP `SUBSCRIBE` Frame

- **목적:** 특정 Destination(채팅방, 개인 큐 등)의 메시지를 수신하기 위해 구독합니다.
- 전송
    
    ```sass
    SUBSCRIBE
    id:sub-123  // 클라이언트가 생성한 고유한 구독 ID
    destination:/topic/chatrooms/ROOM_ID  // 채팅방 구독 예시
    ack:auto  // 메시지 수신 확인 모드 (auto, client, client-individual)
    
    ^@
    ```
    
- 헤더
    - `id`: `string` (필수) - 클라이언트가 구독을 식별하기 위한 고유 ID. `UNSUBSCRIBE` 시 사용.
    - `destination`: `string` (필수) - 구독할 메시지의 목적지.
        - `/topic/chatrooms/{roomId}`: 특정 `roomId`의 채팅방 메시지.
        - `/user/queue/messages`: 현재 접속한 사용자에게만 전송되는 개인 메시지 큐.
    - `ack`: `string` (선택) - 메시지 수신 확인 모드.
        - `auto`: 브로커가 메시지를 보낸 즉시 ACK 처리. (기본값, 가장 흔함)
        - `client`: 클라이언트가 명시적으로 `ACK` 프레임을 보낼 때 ACK 처리.
        - `client-individual`: `client`와 유사하나, 각 메시지마다 개별적으로 ACK 처리
    
- **본문:** 없음
- **응답:** 구독 성공 시 별도의 `CONNECTED` 프레임은 없으며, 해당 `destination`으로 메시지가 도착하면 `MESSAGE` 프레임으로 수신됩니다. 실패 시 `ERROR` 프레임 응답

---

#### STOMP `UNSUBSCRIBE` Frame

- **목적:** 이전에 구독했던 Destination에서 메시지 수신을 중단합니다.
- **클라이언트가 전송:**
    
    ```sass
    UNSUBSCRIBE
    id:sub-123  // 구독 해지할 구독 ID
    
    ^@
    ```
    
- **헤더:**
    - `id`: `string` (필수) - 구독 해지할 구독의 `id`. `SUBSCRIBE` 프레임에서 사용된 `id`와 일치해야 합니다.
- **본문:** 없음
- **응답:** 성공 시 별도 응답 없음.

---

#### STOMP `SEND` Frame (클라이언트 -> 서버)

- **목적:** 특정 Destination으로 메시지를 전송합니다.
- **클라이언트가 전송:**
    - **채팅방 메시지 전송:**
        
        ```sass
        SEND
        destination:/app/chatrooms/ROOM_ID // 서버의 @MessageMapping으로 라우팅
        content-type:application/json
        receipt:MESSAGE_RECEIPT_ID // (선택) 전송 성공 확인을 위한 Receipt ID
        
        {
            "senderId": "user123",
            "message": "안녕하세요, 채팅방입니다!",
            "type": "TALK" // ENUM: ENTER, TALK, LEAVE
        }^@
        ```
        
    
- **헤더:**
    - `destination`: `string` (필수) - 메시지를 보낼 목적지.
        - `/app/chatrooms/{roomId}`: Spring `Controller`의 `@MessageMapping`으로 매핑됩니다.
        - `/app/private-message/{userId}`: 특정 사용자에게 개인 메시지를 보내기 위한 목적지.
    - `content-type`: `string` (선택) - 본문의 데이터 타입 (예: `application/json`).
    - `receipt`: `string` (선택) - 이 메시지가 서버에서 성공적으로 처리되었을 때 `RECEIPT` 프레임을 받기 위한 고유 ID.
- **본문:** `JSON String` (필수) - 실제 전송할 메시지 데이터. 각 Destination에 맞는 데이터 구조를 정의합니다.
    - **`ChatMessage` (채팅방 메시지/개인 메시지 공통):**JSON
        
        ```json
        {
            "senderId": "string",  // 발신자 ID 
            "roomId": "string",    // 채팅방 ID 
            "message": "string",   // 메시지 내용
            "type": "string",      // 메시지 타입 (ENUM: ENTER, TALK, LEAVE, etc.)
            "timestamp": "string"    // 메시지 발송 시간 (Unix timestamp ms)
        }
        ```
        
- **성공 응답:**
    - `receipt` 헤더를 포함했을 경우, 서버는 `RECEIPT` 프레임을 전송합니다.
    - 메시지 전송 성공 시, 구독 중인 클라이언트들은 해당 `destination`으로 `MESSAGE` 프레임을 수신합니다.
- **실패 응답:** `ERROR` 프레임.

---

### **사용 기술 (Optional)**

---

### **이외 고려사항들 (Other Considerations) (Optional)**

---

### **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

#### 로깅

- 연결/세션 관련 로깅
    - **WebSocket 연결 수립:**
        - `INFO` 사용자 ID, 세션 ID, 연결 시각, 클라이언트 IP 주소.
        - 예: `[INFO] [WS_CONN] User 'user123' connected. Session ID: 'abcd-1234'. IP: '192.168.1.10'`
    - **WebSocket 연결 해제:**
        - `INFO` 사용자 ID, 세션 ID, 해제 시각, 해제 사유 (예: 정상 종료, 타임아웃, 네트워크 오류).
        - 예: `[INFO] [WS_DCONN] User 'user123' disconnected. Session ID: 'abcd-1234'. Reason: 'Normal Closure'`
    - **STOMP `CONNECT` / `DISCONNECT`:**
        - `INFO` 사용자 ID, 세션 ID.
        - 예: `[INFO] [STOMP_CON] User 'user123' STOMP CONNECTed. Session ID: 'abcd-1234'`
    - **재연결 시도:**
        - `WARN` 또는 `INFO` 사용자 ID, 세션 ID, 재연결 시도 횟수. 너무 빈번하면 문제.
        - 예: `[WARN] [WS_RECONN] User 'user123' (Session ID: 'abcd-1234') attempting reconnect. Attempt #3`
- 메시지 처리 관련 로깅
    - **메시지 수신 (클라이언트 -> 서버):**
        - `INFO` 발신자 ID, 대상 Destination, 메시지 ID (클라이언트에서 생성), 메시지 타입 (채팅, 입장/퇴장 등).
        - **본문 내용은 `DEBUG` 레벨로 제한!** (민감 정보 및 불필요한 데이터 방지)
        - 예: `[INFO] [MSG_RECV] Sender 'user123' to '/app/chatrooms/roomA'. Msg ID: 'client-msg-001'. Type: 'TALK'`
    - **메시지 전송 (서버 -> 클라이언트):**
        - `INFO` 대상 Destination, 메시지 ID (서버에서 생성), 수신자 ID (개인 메시지 경우).
        - **본문 내용은 `DEBUG` 레벨로 제한!**
        - 예: `[INFO] [MSG_SENT] Msg ID: 'server-msg-005' to '/topic/chatrooms/roomA'. Recipients: 5.`
    - **STOMP `RECEIPT` 수신/전송:**
        - `INFO` receipt ID, 관련 메시지 ID.
        - 예: `[INFO] [STOMP_RCV] Receipt 'rcpt-001' received for msg 'client-msg-001'.`
    - **메시지 저장 (데이터베이스):**
        - `INFO` 메시지 ID, 저장 성공 여부, 소요 시간.
        - 예: `[INFO] [DB_SAVE] Msg 'server-msg-005' successfully saved. Took 15ms.`

---

### **용어 정의 (Glossary) (Optional)**

---