# REST API Best Practices – 실무에서 살아남는 설계 원칙

> “RESTful하다”는 말이 의미 없이 쓰이는 경우가 많습니다. 중요한 건 원칙을 맹신하는 게 아니라, 팀과 시스템의 방향성에 맞는 기준을 정하고 일관되게 유지하는 것입니다.
> 

### 목차

1. REST API 란?
2. REST API의 Best Practice
    1. 리소스 중심의 URL 설계
    2. HTTP 메서드의 의미에 맞는 사용
    3. HTTP 상태 코드의 명확한 사용
    4. 일관된 응답 형식
    5. 버전 관리
    6. 쿼리 파라미터는 필터/정렬/페이지네이션에 사용
    7. 보안 및 인증
3. 적용 사례
4. 참고자료

---

## **REST API란?**

REST(Representational State Transfer)는 **리소스(자원)를 URI로 표현**하고, **HTTP Method를 활용해 행위를 정의**하는 아키텍처 스타일입니다.

✔️ URI는 명사, Method는 동사

✔️ 상태가 아닌 리소스 중심 설계

✔️ 무상태(Stateless)한 통신

---

## **Best Practice 란?**

RESTful한 API를 설계하고 구현할 때 **일관성 있고 확장 가능하며 이해하기 쉬운 방식**으로 만드는 방법론입니다.

### 리소스 중심의 URL 설계

- **명사**를 사용하고 **복수형**으로 작성
- 관계가 있을 경우 중첩 경로 표현
- **동사**는 사용하지 않음

```html
POST /users                         // 사용자 생성

GET /users/{userId}/alarm           // 사용자 알람 설정 정보 조회
```

### HTTP 메서드의 의미에 맞는 사용

| 메서드 | 설명 |
| --- | --- |
| `GET` | 리소스 조회 |
| `POST` | 리소스 생성 |
| `PUT` | 리소스 전체 수정 |
| `PATCH` | 리소스 부분 수정 |
| `DELETE` | 리소스 삭제 |

> 🚫 GET 요청에 Body를 포함하거나, DB 상태를 변경하는 로직은 피해야 합니다.
> 

### HTTP 상태 코드의 명확한 사용

- `200 OK`: 성공
- `201 Created`: 생성 성공
- `204 No Content`: 삭제 성공 (응답 본문 없음)
- `400 Bad Request`: 잘못된 요청
- `401 Unauthorized`: 인증 실패
- `403 Forbidden`: 권한 없음
- `404 Not Found`: 리소스 없음
- `500 Internal Server Error`: 서버 에러

의미에 맞는 상태코드를 사용하고, 명확한 오류 메시지를 함께 반환하는 것이 좋습니다

```json
{
	"code": "INVALID_EMAIL",
	"message": "이메일 형식이 잘못되었습니다."
}
```

### 일관된 응답 형식

```json
{
  "status": 200,
  "code": "USER_FETCH_SUCCESS",
  "message": "사용자 정보를 성공적으로 불러왔습니다.",
  "data": {
    "id": 1,
    "name": "윤주"
  }
}
```

Request/Response Body를 **일관된 JSON 구조**로 작성합니다.
불필요한 중첩은 최대한 지양하지만, 중첩된 객체가 필요한 경우 **DTO를 명확히 분리**하도록 합니다.

### 버전 관리

API는 시간이 지나며 기능이 추가되거나, 기존의 응답 구조나 동작 방식이 변경되는 경우가 발생합니다. 이런 경우 **기존 클라이언트와의 호환성(Backward Compatibility)**을 유지하면서도 새로운 기능을 제공하기 위해 **API 버전 관리**가 필요합니다.

- URL에 버전 명시 (`v1`, `v2` 등)

```json
GET /api/v1/users           // 버전 1
GET /api/v2/users           // 버전 2
```

> 헤더에 명시하는 방법과 쿼리 파라미터를 활용하는 방법도 있지만, 
URL을 활용하는 방법이 가장 일반적입니다.
> 

### 쿼리 파라미터는 필터/정렬/페이지네이션에 사용

```json
GET /posts?author=kim&sort=createdAt&page=2
```

- 여러 조건을 조합한 리소스를 조회로 유연성 증가
- 조건이 추가되거나 바뀌더라도 **API 경로를 변경하지 않고도** 다양한 요청을 처리 가능
- REST 원칙에서는 **리소스를 식별하는 건 URI 경로로**, **리소스의 표현 방식을 조정하는 건 파라미터로** 분리하는 것이 명확한 설계

### 보안 및 인증

REST API는 기본적으로 **무상태(stateless)**하기 때문에, **보안 및 인증/인가 처리**를 별도로 체계적으로 구성해야 합니다.

- HTTPS는 필수적으로 사용
- 인증: JWT 기반 인증 + Refresh Token 전략
- 권한(Role) 기반 접근 제어 (Role-based Access Control)

인증 흐름 예시:

```json
POST /api/auth/login   → JWT 발급
GET /api/user/me       → Access Token으로 인증
POST /api/auth/refresh → Refresh Token으로 재발급
```

---

## 적용 사례

위와 같은 REST 설계 원칙들을 전반적으로 따르며 API를 구현했고, 실무적인 요구사항이나 클라이언트와의 상호작용을 고려해 일부 부분은 개인적인 판단에 따라 보완하거나 확장하여 적용했습니다.

### 응답 형식 통일

Response Body의 형식을 아래와 같이 통일했습니다:

```json
{
	"status": 100, 
	"code": "RESPONSE_MESSAGE",
	"message": "응답 메세지입니다.",
	"data": {}
}
```

- `status`: HTTP 응답 상태 코드 (예: 200, 400, 500 등)
- `code`: 영문 대문자 스네이크 케이스 형식의 응답 식별자
- `message`: 사용자에게 제공할 설명 메시지
- `data`: 응답 데이터 (없을 경우 null)

📍 해당 형식을 구성한 이유

1. 일관된 응답 구조로 프론트엔드에서의 처리 로직을 단순화
2. 명확한 `code`로 디버깅과 문제 식별이 쉬움
    
    → HTTP status만으로는 부족한 경우, `code`를 통해 상황을 세분화해 빠르게 파악할 수 있습니다.
    
3. 문서화 및 다국어 대응에도 유리
    
    → `message`는 사용자에게 보여줄 용도로 사용하고, 다국어 대응 시 `code`만 보고 클라이언트에서 번역 처리 가능
    

### 쿼리 파라미터는 필터/정렬/페이지네이션에 사용

```json
// 챌린지 목록 조회 API
// 요청
GET /api/v1/challenges?status={status}&keyword={keyword}&sort={sort}

// 응답
{
	"status": 200, 
	"code": "CHALLENGE_LIST_LOAD_SUCCESS",
	"message": "커피챗 목록을 성공적으로 조회했습니다.",
	"data": {	
		"filter": {
      "tab": "joined",
      "keyword": "디카페인",
      "sort": "latest"
    },
    ...
	}
}	
```

쿼리 파라미터로 필터, 정렬, 페이지네이션 등을 구현했습니다.

추가적으로 API 응답에 `status`, `keyword`, `sort` 등의 **요청 시 사용된 검색 조건을 포함**시켰습니다. 
이는 다음과 같은 장점을 제공합니다:

1. UI 상태 유지에 유리 - 클라이언트가 응답만으로 현재 어떤 조건으로 필터링됐는지 쉽게 표시 가능
2. 재요청 시 복원 가능 - 동일 조건으로 리스트를 다시 불러오거나, 페이지네이션에서 조건 유지에 도움
3. 디버깅/테스트에도 유리 - API 응답만으로 어떤 조건이 적용됐는지 파악 가능

---

## 참고 자료

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [JSON:API Spec](https://jsonapi.org/)