# 인증/인가 설계 문서

# **배경 (Background)**

- **사용자 인증 및 권한 부여 방식을 명시적으로 정의하여,** 시스템 보안을 체계화합니다.
- **팀원간 인증/인가 흐름을 명확히 공유하여,** 개발 방향성을 통일합니다.
- **설계 방식과 근거를 문서화함으로써,** 유지보수와 추후 기능 확장에 대비합니다.

---

# **목표가 아닌 것 (Non-goals)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

1. 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
2. 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

- **타 소셜 로그인 연동**
    
    구글/네이버/애플 등 카카오 외의 OAuth2 소셜 로그인 연동은 포함되지 않습니다.
    
- **사용자 정보 변경 시 카카오와의 양방향 동기화**
    
    유저의 닉네임/프로필 이미지 변경 시 카카오 서버에 반영되거나, 카카오에서 변경된 정보를 자동 반영하는 로직은 포함하지 않습니다.
    

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

1. 프로젝트를 *어떻게* 구현할 것인지 구체적인 기술 계획을 담습니다.
2. API 명세, 데이터베이스 스키마(ERD), 시스템 구조, 사용 기술 등을 명시하여 개발자들이 참조할 수 있도록 합니다.
3. 기술적인 결정과 그 근거를 기록하여 추후 유지보수나 변경 시 참고 자료로 활용됩니다.
</aside>

## 1) 인증/인가 흐름

### **목차**

- [인증](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [인가](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [로그아웃](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [회원탈퇴](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)

### 📌 인**증**

인증이란, 사용자가 누구인지를 확인하는 과정입니다.
본 시스템은 **OAuth 기반 소셜 로그인**과 **자체 이메일/비밀번호 로그인**을 통해 사용자의 신원을 검증하며, 
성공 시 JWT 토큰을 발급하여 이후 요청의 인증 수단으로 활용합니다.

**OAuth 소셜 로그인**

1. **소셜 로그인 인가 코드 발급**
    - 사용자가 "카카오 로그인" 버튼 클릭
    - 프론트엔드에서 백엔드 API `POST /api/v1/auth/oauth?type=KAKAO` 요청
    - 백엔드는 `303 See Other` 응답과 함께 `Location` 헤더에 카카오 인증 URL 반환
    - 프론트는 해당 URL로 리다이렉트 → 사용자는 카카오 로그인 페이지에서 인증
    - 인증 완료 후, 카카오는 인가 코드(`code`)를 포함하여 프론트엔드로 리다이렉트
2. **토큰 발급 및 사용자 처리**
    - 프론트는 인가 코드를 포함해 백엔드 API `POST /api/v1/auth/kakao` 호출
    - 백엔드는 인가 코드를 사용하여 카카오 인증 서버에 인증 요청
        - `code`로 카카오에서 `oauth_access_token`, `oauth_refresh_token` 발급
        - 해당 토큰으로 카카오 사용자 정보(`oauth_id`, 닉네임) 조회
        - `oauth_id` 기준으로 사용자 존재 여부 판단 → 신규 생성 or 기존 사용자 매핑
    - 백엔드는 자체 JWT (`access_token`, `refresh_token`) 발급
        - `access_token`: 응답 바디(JSON)에 포함
        - `refresh_token`: HttpOnly Secure 쿠키에 설정
3. **프론트 저장 및 사용**
    - `access_token`은 Local Storage에 저장
    - 이후 API 요청 시 `Authorization: Bearer {accessToken}` 헤더로 전달

**자체 로그인**

1. **로그인 요청**
    - 사용자가 이메일/비밀번호 입력
    - 프론트엔드 → 백엔드 API `POST /api/v1/auth/login` 요청
2. **사용자 검증 및 토큰 발급**
    - 백엔드에서 이메일 기반 사용자 조회
    - 비밀번호 일치 여부 확인 (BCrypt 등으로 해시 비교)
    - 백엔드는 자체 JWT (`access_token`, `refresh_token`) 발급
        - `accessToken`: 응답 바디(JSON)에 포함
        - `refreshToken`: HttpOnly Secure 쿠키에 설정
    - 프론트엔드는 응답 받은 `access_token`을 Local Storage에 저장하여, 
    이후 API 요청 시, 헤더에 `Authorization: Bearer {accessToken}` 형태로 포함하여 인증 수행
3. **프론트 저장 및 사용**
    - `access_token`은 Local Storage에 저장
    - 이후 API 요청 시 `Authorization: Bearer {accessToken}` 헤더로 전달

### 📌 인가

인가란 인증된 사용자가 특정 리소스에 접근할 수 있는 권한이 있는지를 검증하는 과정입니다.
본 시스템은 JWT 기반의 인증 후, 사용자 권한(Role) 및 소유자 식별(Ownership)을 기준으로 인가를 수행합니다.

1. **JWT 기반 인증 후 SecurityContext에 사용자 정보 저장**
    - JWT 필터에서 토큰 검증 후, `CustomUserDetails`를 기반으로 인증 객체 생성
    - 이후 `@AuthenticationPrincipal`을 통해 컨트롤러에서 로그인된 사용자 정보 추출
2. **Role 기반 권한 검증**
    - `CustomUserDetails#getAuthorities()`에서 `ROLE_{user.role}` 형식의 권한 부여
    - Spring Security 설정에서 필요한 Role에 따른 접근 제어 가능 (`hasRole`, `hasAuthority`)
3. **소유자 기반 인가 검증** 
    - API 접근 시, 요청 경로의 `userId`와 로그인된 사용자의 `userId`를 비교하여 접근 여부 확인
    - 불일치 시 `ACCESS_DENIED` 예외 반환 (HTTP 403 Forbidden)
    - 해당 검증은 `AuthChecker.checkOwnership()` 유틸 메서드를 통해 수행됨

### 📌 로그아웃

로그아웃은 클라이언트와 서버 간 인증 정보를 제거하여, 사용자의 세션을 명시적으로 종료시키는 과정입니다.
본 시스템은 JWT 기반 인증 환경에서 **카카오 로그아웃, refresh token 무효화 및 쿠키 제거**를 함께 수행합니다.

1. **카카오 로그아웃 처리**
    - 서버는 사용자의 `oauth_access_token`을 이용하여, 카카오 인증 서버의 로그아웃 API(`https://kapi.kakao.com/v1/user/logout`)를 호출
    - `oauth_access_token`, `oauth_refresh_token`을 데이터베이스에서 제거
2. **token 무효화**
    1. 사용자의 `refresh_token`을 데이터베이스에서 제거
    2. `access_token`, `refresh_token`을 ****토큰 블랙 리스트 등록
3. **refresh token 쿠키 삭제**
    
    서버는 refreshToken 쿠키의 만료 시간을 즉시(0초)로 설정하여 무효화하고,
    다음과 같은 `Set-Cookie` 헤더를 응답에 포함
    
    ```jsx
    Set-Cookie: refreshToken=; Max-Age=0; Path=/; HttpOnly; Secure; SameSite=Lax
    ```
    
4. **응답 처리**
    - 로그아웃 성공 시, 서버는 `204 No Content` 응답 반환
    - 클라이언트는 `access_token`을 Local Storage에서 삭제하고 인증 상태를 초기화

### 📌 회원탈퇴

회원탈퇴는 사용자 계정을 더 이상 사용하지 않도록 처리하는 절차입니다.
본 시스템은 **카카오 연동 해제**와 **내부 사용자 정보의 소프트 삭제**를 함께 수행합니다.

1. **카카오 연동 해제**
    - 서버는 카카오 Access Token을 이용해 `https://kapi.kakao.com/v1/user/unlink` API 호출
    - 카카오 측에서 연동 해제 완료

2. **token 무효화**

- 사용자의 `refresh_token`을 데이터베이스에서 제거
- `access_token`, `refresh_token`을 ****토큰 블랙 리스트 등록
1. **refresh token 쿠키 삭제**
    
    서버는 refreshToken 쿠키의 만료 시간을 즉시(0초)로 설정하여 무효화하고,
    다음과 같은 `Set-Cookie` 헤더를 응답에 포함
    
    ```jsx
    Set-Cookie: refreshToken=; Max-Age=0; Path=/; HttpOnly; Secure; SameSite=Lax
    ```
    
2. **자체 사용자 정보 비활성화 (Soft Delete)**
    - 서버는 사용자의 `deletedAt` 필드에 현재 시각을 기록하여 논리적 삭제 수행
    - 추후 복구나 감사 기록을 위해 데이터는 실제 삭제하지 않음
    - 클라이언트는 탈퇴 완료 메시지를 수신하고 인증 상태를 초기화
    

## 2) API 명세 **(API Specifications)**

### 목차

- [OAuth 인증 URL 요청](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [소셜 로그인](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [자체 로그인](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [토큰 재발급](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [로그아웃](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)
- [회원탈퇴](https://www.notion.so/1e4b43be904c80da81e8c8a3feee354f?pvs=21)

### **📌 OAuth 인증 URL 요청**

- **API 명세**
    - HTTP Method: `POST`
    - URL: `/api/v1/auth/oauth?type={type}`
    - 설명: 클라이언트에서 소셜 로그인 인증 절차를 시작하기 위해, 각 플랫폼의 OAuth 인증 URL로 리디렉션합니다.
    - API 문서 링크: [[API 링크 - OAuth 인증 URL 요청]](https://www.notion.so/OAuth-URL-1ddb43be904c8084a9baff7cebe6aa56?pvs=21)
- **권한:** 비인증 요청 (Public)
- **구현 상세**
    - **요청 (Query Parameter):**
        - `type`: 소셜 로그인 플랫폼 타입 – 현재는 `kakao`만 지원
    - **처리로직:**
        1. `type` 파라미터가 지원하는 소셜 로그인 타입인지 확인 
        → 지원하지 않는 타입일 경우 `UNSUPPORTED_SOCIAL_LOGIN_TYPE` 에러 발생
        2. `kakaoOauthService.buildKakaoAuthorizationUrl()` 호출로 카카오 인증 URL 생성
            - URL 구성 요소: `client_id`, `redirect_uri`, `response_type=code`, `scope`
        3. 생성된 인증 URL을 `303 See Other` 응답으로 클라이언트에 리디렉션
            - `Location` 헤더에 인증 URL 포함

### **📌 소셜 로그인**

- **API 명세**
    - HTTP Method: `POST`
    - URL: `/api/v1/auth/kakao`
    - 설명: 카카오 인가 코드를 통해 사용자 정보를 조회하고 로그인 또는 회원가입 처리 후 JWT 토큰을 발급합니다.
    - API 문서 링크: [[API 링크 - 소셜 로그인]](https://www.notion.so/1e5b43be904c806fbf54df5f3a8deb71?pvs=21)
- **권한:** 비인증 요청 (Public)
- **구현 상세**
    - **요청 (Request Body):**
        - `code`: 카카오 인가 코드
    - **처리로직:**
        1. `code`를 포함한 [카카오 토큰 받기 API](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#request-token) 호출을 통해 Kakao Oauth 토큰(`oauth_access_token`, `oauth_refresh_token`) 발급
        2. `oauth_access_token`를 포함한 카카오 사용자 정보 조회 API 호출을 통해 사용자 정보 조회
        3. 해당 `oauth_id`로 기존 유저 조회
            - **기존 유저**: 로그인 처리 및 온보딩 여부 확인
            - **신규 유저**: `User` 엔티티 생성 및 저장
        4. JWT 발급
            - `access_token`: Response Body로 전달
            - `refresh_token`: `Set-Cookie` 헤더를 통해 전달
        5. 데이터베이스에 Refresh Token과 Kakao Oauth 토큰 저장 및 갱신
    

### **📌 자체 로그인**

- **API 명세**
    - HTTP Method: `POST`
    - URL: `/api/v1/auth/login`
    - 설명: 사용자의 아이디와 비밀번호로 로그인 처리 후 JWT 토큰을 발급합니다.
    - API 문서 링크: [[API 링크 - 자체 로그인]](https://www.notion.so/1edb43be904c80a99e0ec5468b46cc14?pvs=21)
- **권한:** 비인증 요청 (Public)
- **구현 상세**
    - **요청 (Request Body):**
        - `eamil`: 이메일
        - `password`: 비밀번호
    - **처리로직:**
        1. 요청으로 받은 이메일로 사용자를 조회
        2. 사용자가 존재하지 않거나 비밀번호가 일치하지 않으면 인증 실패 예외 반환
        3. 로그인 성공 시, JWT 발급
            - `access_token`: Response Body로 전달
            - `refresh_token`: `Set-Cookie` 헤더를 통해 전달
        4. 온보딩 여부 확인
        

### **📌 토큰 재발급**

- **API 명세**
    - HTTP Method: `POST`
    - URL: `/api/v1/auth/refresh`
    - 설명: Refresh Token을 통해 새로운 Access Token을 발급받습니다.
    - API 문서 링크: [[API 링크 - 토큰 재발급]](https://www.notion.so/1e3b43be904c8066bb69f7edcc9177d8?pvs=21)
- **권한**
    - 인증 토큰이 만료된 사용자 (Refresh Token 필요)
- **구현 상세**
    - 요청 (Request Header)
        - `Cookie: refreshToken={REFRESH_TOKEN}`
    - **처리로직:**
        1. `refreshToken` 쿠키가 없는 경우: `REFRESH_TOKEN_INVALID` 예외 반환
        2. JWT 제공자의 `validateRefreshToken()`을 통해 토큰 유효성 검사 및 `userId` 추출
        3. 추출한 `userId`로 사용자를 조회
        4. 해당 사용자의 DB에 저장된 Refresh Token과 요청받은 토큰이 일치하는지 검증
            - 일치하지 않으면 `REFRESH_TOKEN_MISMATCH` 예외 발생
        5. 검증에 성공하면 새로운 Access Token 생성

### **📌 로그아웃**

- **API 명세**
    - HTTP Method: `POST`
    - URL: `/api/v1/auth/logout`
    - 설명: 서버에서 Refresh Token을 삭제하고 로그아웃을 처리합니다.
    - API 문서 링크: [[API 링크 - 로그아웃]](https://www.notion.so/1e3b43be904c801aae0dc11e0befe5bc?pvs=21)
- **권한**
    - 인증 정보가 있는 사용자 (Access Token 필요)
- **구현 상세**
    - 요청 (Request Header)
        - `Authorization: Bearer {ACCESS_TOKEN}`
    - **처리로직:**
        1. 인증된 사용자 정보 (`@AuthenticationPrincipal`)를 통해 사용자 ID 추출
        2. 외부 소셜 서비스(카카오)에 로그아웃 요청을 전송합니다.
            - 내부적으로 [카카오 로그아웃 API](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#logout) 호출
            - `oauth_access_token`이 만료되었을 경우 재발급 후 재시도
        3. `Set-Cookie` 헤더에 `refreshToken=; Max-Age=0` 설정하여 쿠키 즉시 만료 처리
        4. 응답으로 `204 No Content` 반환

### **📌 회원탈퇴**

- **API 명세**
    - HTTP Method: `DELETE`
    - URL: `/api/v1/users/{userId}`
    - 설명: 사용자 정보를 삭제하고, 연동된 소셜 계정을 해제한 뒤 탈퇴를 처리합니다.
    - API 문서 링크: [[API 링크 - 회원탈퇴]](https://www.notion.so/1e5b43be904c8027bdc3fa54ec0d9a91?pvs=21)
- **권한**
    - 인증 정보가 있는 사용자 (Access Token 필요)
    - 해당 요청은 본인만 수행 가능하며, 요청자의 ID와 URL 경로의 `userId`가 일치해야 합니다.
- **구현 상세**
    - 요청 (Request Header)
        - `Authorization: Bearer {ACCESS_TOKEN}`
    - **처리로직:**
        1. 인증된 사용자 정보 (`@AuthenticationPrincipal`)를 통해 사용자 ID 추출
        2. 경로 파라미터의 `userId`와 비교하여 본인 확인
        → 일치하지 않을 경우 `FORBIDDEN_RESOURCE_ACCESS` 반환
        3. 소셜 계정 연동 해제를 위해 외부 서비스(카카오)에 탈퇴 요청
            - 내부적으로 [카카오 연결 끊기 API](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#unlink) 호출
            - `oauth_access_token`이 만료되었을 경우 재발급 후 재시도
        4. 사용자 관련 연관 정보를 정리합니다:
            - 건강 정보, 카페인 설정, 알림 설정, 즐겨찾기 음료 등 연관 데이터 삭제 또는 초기화
            - Refresh Token 및 Oauth Token 삭제
        5. 사용자 정보 소프트 삭제 - `deletedAt` 저장
        6. `Set-Cookie` 헤더에 `refreshToken=; Max-Age=0` 설정하여 쿠키 즉시 만료 처리
        7. 응답으로 `204 No Content` 반환

## 3) 예외 처리

### 개요

- 모든 API는 예외 발생 시 **일관된 JSON 응답 포맷**을 사용합니다.
- 예외는 `CustomApiException` 및 전역 예외 핸들러를 통해 통합 처리되며, 클라이언트는 `code` 값을 기반으로 에러를 식별하고 대응할 수 있습니다.

**공통 응답 구조:**

```json
{
  "status": 401,
  "code": "ACCESS_TOKEN_EXPIRED",
  "message": "인증 토큰이 만료되었습니다. 토큰을 재발급 받아주세요.",
  "data": null
}
```

- `status`: HTTP 응답 상태 코드
- `code`: 영문 대문자 스네이크 케이스 형식의 응답 식별자
- `message`: 사용자에게 제공할 설명 메시지
- `data`: 예외 발생 시 항상 `null`

### 예외 분류 및 처리 전략

| **분류** | **주요 원인** | **예외 처리 방식** | **사용 코드** |
| --- | --- | --- | --- |
| 인증 실패 | Access/Refresh Token 없음, 만료 | `401 Unauthorized` | `ACCESS_TOKEN_INVALID`, `REFRESH_TOKEN_EXPIRED` |
| 인가 실패 | 권한 없는 리소스 접근 | `403 Forbidden` | `ACCESS_DENIED` |
| 비즈니스 로직 오류 | 잘못된 요청 파라미터, 지원하지 않는 소셜 타입 등 | `400 Bad Request` | `UNSUPPORTED_SOCIAL_LOGIN_TYPE` |
| 외부 인증 서버 오류 | 카카오 로그아웃/토큰 재발급 실패 | `500 Internal Server Error` | `KAKAO_TOKEN_REFRESH_FAILED` |
| 사용자 데이터 오류 | 존재하지 않는 사용자 or OAuth 토큰 | `404 Not Found` | `USER_NOT_FOUND`, `OAUTH_TOKEN_NOT_FOUND` |

### API별 주요 예외 처리 흐름

✅ **OAuth 인증 URL 요청**

- 지원하지 않는 소셜 로그인 타입
    
    → `UNSUPPORTED_SOCIAL_LOGIN_TYPE (400)`
    

✅ **소셜 로그인 (카카오)**

- 인가 코드 오류 → `KAKAO_AUTH_FAILED (401)`
- 사용자 정보 조회 실패 → `KAKAO_USER_INFO_ERROR (401)`
- DB에 사용자 없음 → 자동 회원가입
- JWT 발급 실패 → `INTERNAL_SERVER_ERROR (500)`

✅ **자체 로그인**

- 사용자 없음 → `USER_NOT_FOUND (404)`
- 비밀번호 불일치 → `INVALID_CREDENTIALS (401)`

✅ **토큰 재발급**

- 쿠키 없음→ `REFRESH_TOKEN_INVALID (401)`
- 만료된 토큰 → `REFRESH_TOKEN_EXPIRED (401)`
- 불일치 토큰 → `REFRESH_TOKEN_MISMATCH (401)`
- 사용자 없음 → `USER_NOT_FOUND (404)`
- 인증 서버 재발급 실패 → `KAKAO_TOKEN_REFRESH_FAILED (500)`

✅ **로그아웃**

- 인증 토큰 없음/만료 → `ACCESS_TOKEN_INVALID`, `ACCESS_TOKEN_EXPIRED (401)`
- 사용자 없음 → `USER_NOT_FOUND (404)`
- Oauth 토큰 없음 → `OAUTH_TOKEN_NOT_FOUND (404)`
- 카카오 로그아웃 실패 → `KAKAO_LOGOUT_FAILED (500)`

✅ **회원탈퇴**

- 사용자 불일치 → `ACCESS_DENIED (403)`
- 사용자 없음 → `USER_NOT_FOUND (404)`
- 카카오 연동 해제 실패 → `KAKAO_UNLINK_FAILED (500)`
- Oauth 토큰 없음 → `OAUTH_TOKEN_NOT_FOUND (404)`

## 4) JWT 발급

- 유효 기간
    - `accessToken`: 1일
    - `refreshToken`: 14일
- Header 구성
    - `alg`: 서명 알고리즘. “HS256”
    - `typ`: 토큰 타입. “JWT”
- Payload 구성:
    - `userId`
    - `loginType`
    - `exp`
    - `role`
- Signature 구성:
    - HMAC-SHA256 알고리즘을 사용하여 서명
    - 구성 방식:
        
        ```makefile
        signature = HMACSHA256(
          base64UrlEncode(header) + "." + base64UrlEncode(payload),
          secretKey
        )
        ```
        
    - secretKey는 서버에서 안전하게 관리하며 외부에는 절대 노출되지 않음
    

**JWT 암호화 알고리즘 선정근거**

본 프로젝트에서는 JWT 서명 알고리즘으로 `HS256`(HMAC + SHA-256)을 채택하였습니다.

그 이유는 다음과 같습니다:

- 현재 **단일 서버 구조**(Spring Boot 단일 API 서버)로 구성되어 있어,
JWT 발급 및 검증을 동일 서버 내에서 처리하기 때문에 공유 비밀키 방식인 `HS256`으로 충분합니다.
- 모든 서비스에서 동일한 비밀키를 안전하게 관리할 수 있다면, MSA 환경에서도 `HS256` 사용은 가능하지만 보안 및 운영 측면에서 관리 리스크가 존재합니다.
- 공개키 기반 알고리즘인 `RS256`은 멀티 서버 구조, 인증/자원 서버 분리 환경에서 필요하지만,
현재 구성에서는 오버엔지니어링이 될 수 있어 사용하지 않았습니다.

향후 MSA로 발전하게 된다면, `RS256`로의 전환을 고려할 수 있습니다.

---

# **사용 기술 (Optional)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

1. 설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.
</aside>

- **Spring Security**
    - 기본적인 인증 및 인가 흐름 구현 (필터 체인, 인증 매니저, 사용자 디테일 처리 등)
    - JWT 기반 인증을 위한 커스터마이징
- **JWT (JSON Web Token)**
    - Access Token 및 Refresh Token 발급 및 검증
    - 사용자 정보(아이디, 로그인 타입, 권한 등)를 Claims에 담아 인증 처리
- **HttpOnly 쿠키**
    - Refresh Token 저장에 사용
    - CSRF 방지 및 보안성 강화를 위해 Secure + SameSite 설정
- **OAuth 2.0 / 카카오 API**
    - 카카오 로그인 및 사용자 정보 조회
    - 인가 코드 → 액세스 토큰 → 사용자 정보 흐름 처리
- **Redis** *(선택 적용 시)*
    - Refresh Token 저장소 또는 토큰 블랙리스트 관리용으로 사용 가능
    - TTL 설정 기반 자동 세션 만료 관리

---

# **이외 고려사항들 (Other Considerations)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

1. 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
2. 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

- **토큰 블랙리스트 기능**
    - 토큰 재발급 시 → 새로운 `accessToken` 발급
    - 로그아웃 시 → DB에 저장된 유저의 `refreshToken` 삭제
    - 회원탈퇴 시 → DB에 저장된 유저의 `refreshToken` 삭제 후 유저는 SoftDelete
    
    위의 상황에서 기존의 `accessToken`은 만료기한 전까지 여전히 유효하기 때문에, 
    해당 토큰을 더 이상 사용하지 못하도록 하기 위해 **블랙리스트 기능**을 도입하고자 합니다.
    

- **카카오 인증 서버 통신 안정성**
    - 카카오 등 외부 OAuth API 호출 실패 시 재시도 로직 설계 (`accessToken` 만료 시 refresh 후 재시도).

---

# **함께 논의하고 싶은 내용 (Open Questions)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**

1. 설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.
2. 협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.
</aside>

- **사용자 프로필 변경(닉네임, 이미지 등)이 카카오에서 바뀌었을 때 매번 업데이트할 것인가?**
    - 소셜 로그인(OAuth2)을 통해 최초 로그인 시 사용자 정보(닉네임, 프로필 이미지 등)를 받아 저장
    - 이후 사용자가 카카오에서 프로필을 변경했을 경우, **우리 시스템은 이를 자동으로 반영할 것인가?**
    - **"매 로그인마다 외부에서 받아온 사용자 프로필 정보(닉네임, 이미지 등)를 매 로그인마다 우리 DB에 업데이트할 것인가?"**
    

---

# **용어 정의 (Glossary)**

<aside>

**🤔 이 섹션은 왜 필요한가요?**
1. 프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.  
2. 팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.
</aside>

| 용어 | 정의 |
| --- | --- |
| login_type | 로그인 방식 구분 (`BASIC`, `KAKAO`) |
| access_token | 서버 리소스 접근용 인증 토큰 (자체 발급) |
| refresh_token | 서버 인증 토큰 재발급용 리프레시 토큰 (자체 발급) |
| code | 인가 서버에서 받은 authorization code |
| redirect_url | OAuth 인증 완료 후 사용자가 이동하게 될 콜백 주소 |
| oauth_id | 외부 서비스의 사용자 고유 식별자 |
| oauth_access_token | 외부 서비스의 리소스 접근용 인증 토큰 (OAuth 인증 후 발급) |
| oauth_refresh_token | OAuth 인증 토큰 재발급용 리프레시 토큰 (OAuth 인증 후 발급) |