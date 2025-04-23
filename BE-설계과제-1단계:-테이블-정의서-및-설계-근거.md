# 테이블 정의서

## User 도메인

### **테이블 정의**

- Users 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK, Auto_increment | 고유 식별자 |
    | email | VARCHAR(30) | Not null | 로그인 시 사용하는 이메일 정보 |
    | login_type | VARCHAR(10) | Not null | 로그인 유형 <br> - 값: `KAKAO`, `BASIC` |
    | password | VARCHAR(255) | Null | 회원가입 시 설정한 비밀번호.<br> - Null 제약 조건을 붙인 이유: 카카오 OAuth 회원가입 시 비밀번호 정보 공백 |
    | nickname | VARCHAR(10) | Not null | 서비스 이용 간 사용할 닉네임 정보<br> - OAuth 로그인의 경우 기본값으로 연동된 이름으로 설정 |
    | role | VARCHAR(10) | Not null | 유저 권한 설정<br> - 기본값: `ROLE_USER` |
    | dark_mode | BOOLEAN | Not null | 유저 다크모드 설정<br> - 기본값: `False` (OFF) |
    | coffee_bean | INTEGER | Not null | 서비스 이용 간 획득한 커피콩 수량 |
    | created_at | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `Users` 테이블은 사용자의 서비스 이용 시 생성되는 계정의 기본 정보를 저장하는 의도로 설계되었습니다. 서비스 내 인증/식별의 기준이 되며, 이메일, 로그인 방식, 탈퇴 여부 등의 **계정 정보**를 포함합니다.
    
    - 한 유저의 건강, 카페인 패턴, 알람 설정 등의 부가 정보를 관리하기 위해 `UserHealthInfo`, `UserCaffeineInfo`, `UserAlarmSettings` 테이블과 1:1 매핑
    - 한 유저는 단위별 통계 기록을 다수 가지므로, `DailyStatistics`, `WeeklyStatistics`, `MonthlyStatistics`, `AnnualStatistics` 테이블과 1:N 매핑
    - 한 유저는 시간대별 카페인 잔존량 기록을 다수 가지므로, `CaffeineResiduals` 테이블과 1:N 매핑
    - 한 유저는 다수의 커피챗을 개설할 수 있고 커피챗 멤버로써도 참여할 수 있기 때문에, `ChatRooms` 테이블과 1:N 매핑, `ChatRoomMember` 테이블과 1:N 매핑
    - 한 유저는 다수의 커피챗 후기를 남길 수 있으므로, `ChatEvaluations` 테이블과 1:N 매핑
    - 한 유저는 다수의 챌린지를 개설할 수 있고 챌린지 멤버로써도 참여할 수 있기 때문에, `Challenge` 테이블과 1:N 매핑, `ChallengeMember` 테이블과 1:N 매핑
    - 한 유저는 다수의 챌린지에 북마크하고 댓글을 남길 수 있으므로, `ChallengeComments`, `ChallengeBookMarks` 테이블과 1:N 매핑
    

- UserCaffeineInfo 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | user_id | BIGINT | PK, FK | 고유 식별자, User 외래키 |
    | caffeine_sensitivity | INTEGER | Not null | 카페인 민감도<br> - 기본값: `0` <br>   - 범위 : `0` ~ `100` |
    | average_daily_caffeine_intake | FLOAT | Not null | 일평균 카페인 음료 섭취 잔 수<br>- 기본값: `0.0` <br>- 단위: 잔 <br>- 범위: `0.0` ~ `15.0` |
    | frequent_drink_time | TIME | Null | 주로 마시는 시간대 |
    | daily_caffeine_limit_mg | FLOAT | Null | 일일 최대 카페인 섭취 권장량 |
    | sleep_sensitive_threshold_mg | FLOAT | Not Null | 수면 영향 임계 카페인 잔존량<br>    - 기본값: `100` <br>   - 단위: mg |
    
    기능적 역할
    
    `UserCaffeineInfo` 테이블은 사용자의 카페인 섭취와 관련된 정보를 저장하고 관리하는 기능을 합니다. 
    **카페인 민감도, 일평균 카페인 음료 섭취 잔 수, 주로 마시는 시간대**는 서비스 최초 실행 시의 설문을 통해 정보를 입력받으며, 사용자가 설문을 건너뛰기 한 경우, 기본값 혹은 Null으로 설정됩니다.
    **수면 영향 임계 카페인 잔존량**은 수면에 영향을 끼칠 수 있는 카페인 잔존량 설정값으로, 기본값은 100입니다. 추후 유저 피드백 기능 구현 시, 업데이트 될 수 있습니다.
    
    - `Users` 테이블과 1:1 매핑

- UserHealthInfo 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | user_id | BIGINT | PK, FK | 고유 식별자, User 외래키 |
    | gender | CHAR(1) | Not null | 성별<br>    - 값: `M`, `F`  |
    | age | INTEGER | Not null | 나이 <br>    - 범위: `1` ~ `123` |
    | height | DECIMAL | Null | 키  <br>   - 단위: cm<br>   - 범위: `63` ~ `251` |
    | weight | DECIMAL | Not null | 몸무게 <br>    - 단위: kg<br>   - 범위: `6.5` ~ `635` |
    | is_pregnant | BOOLEAN | Not null | 임신 여부 |
    | is_taking_birth_pill | BOOLEAN | Not null | 피임약 복용 여부  |
    | is_smoking | BOOLEAN | Not null | 흡연 여부 정보 |
    | has_liver_disease | BOOLEAN | Not null | 간 질병 보유 여부 |
    | sleep_time | TIME | Not null | 취침 시각 정보 |
    | wake_up_time | TIME | Not null | 기상 시각 정보 |
    
    기능적 역할
    
    `UserHealthInfo` 테이블은 사용자의 신체 건강과 관련된 정보를 저장하고 관리하는 기능을 합니다. 
    모든 데이터는 서비스 최초 실행 시의 설문을 통해 정보를 입력받으며, 사용자가 설문을 건너뛰기 한 경우, 해당 테이블은 생성되지 않습니다.
    
    - `Users` 테이블과 1:1 매핑
    

- UserAlarmSettings
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | user_id | BIGINT | PK, FK | 고유 식별자, User 외래키 |
    | alarm_when_exceeded_intake | BOOL | Not null | 권장 섭취량 근접 시 알람 여부<br> - 기본값: `False` (OFF) |
    | alarm_before_sleep | BOOL | Not null | 수면 전 알람 여부<br>    - 기본값: `False` (OFF) |
    | alarm_for_chat | BOOL | Not null | 커피챗 참여 알람 여부<br>    - 기본값: `False` (OFF) |
    
    기능적 역할
    
    `UserAlarmSettings` 테이블은 사용자의 서비스 알람 설정 정보를 저장하고 관리하는 기능을 합니다. 
    모든 데이터는 서비스 최초 실행 시의 설문을 통해 정보를 입력받으며, 사용자가 설문을 건너뛰기 한 경우, 기본값으로 설정됩니다.
    
    - `Users` 테이블과 1:1 매핑
    

### **설계 근거 및 향후 확장성**

Users 테이블을 중심으로 한 1:1 테이블 분리 전략

**설계 근거**

1. 단일 테이블 과밀화 방지
    
    사용자의 식별/권한/로그인 방식과 같은 계정에 필수적인 데이터와, 건강/카페인 섭취/알람 설정과 같은 정보는 하나의 테이블에 저장해도 문제는 없습니다. 하지만 이렇게 하는 경우 특정 테이블의 컬럼 수가 시간이 지남에 따라 점점 증가하게 되고, 이는 향후 가독성과 유지보수성 측면에서 좋지 않을 것이라 판단했습니다.
    
2. 관심사 분리
    
    `UserHealthInfo`, `UserCaffeineInfo`, `UserAlarmSettings` 에 저장되는 데이터는 서로 다른 관심사에 대한 정보를 저장하고 있습니다. 객체 지향 프로그래밍 5원칙에서 단일 책임 원칙이 ‘***하나의 객체는 반드시 하나의 동작만의 책임을 갖는다는 원칙’* 을 강조하듯, 테이블 설계 과정에서도 하나의 테이블이 하나의 관심사만을 관리하도록 하는 것으로 문제 발생 시 책임 소재를 빠르게 찾을 수 있겠다고 판단했습니다**
    
3. 특정 테이블의 생성 여부를 선택적으로 제어
    
    `Users` 테이블에 모든 데이터를 한 번에 저장하게 되는 경우, 특정 컬럼이 NULL 값을 가지게 될 가능성이 존재합니다. 설계적 관점에서 불가피한 경우 NULL을 허용하는 것은 가능하지만 일반적인 상황에서 NULL은 쿼리 최적화와 관련되어 악영향을 주는 요소이기 때문에 최대한 지양하는 편이 좋습니다.
    
    현재 기획 상, 부가적 정보에 해당되는 건강/카페인 섭취/알람 설정과 같은 부분에 대해 ‘건너뛰기’ 버튼을 통해 입력을 받지 않고 넘어갈 수 있는 동작이 존재합니다. 그렇기 때문에 하나의 테이블로 관리하게 되면 NULL 값을 피할 수가 없는 상황이었고, 장기적으로 봤을 때 최적화 관점에서 좋지 않은 영향을 줄 수 있겠다고 판단했습니다.
    
    현재 테이블 구조에서는 관심사 별로 테이블을 나눠두었기 때문에 ‘건너뛰기’ 동작이 실행된 경우 특정 테이블을 생성하지 않는 것으로 **데이터 정합성을 침해하지 않으면서 선택적 데이터 수집**이 가능하기 때문에 현재와 같은 테이블 구조를 채용했습니다.
    

**향후 확장성**

1. 카카오 소셜 로그인 외 다른 소셜 로그인 추가
    
    `Users` 테이블에 데이터를 저장하며 login_type에 대한 데이터를 같이 저장하도록 설정했습니다. 향후 서비스 자체 회원가입 기능을 추가하거나 다른 소셜 서비스의 OAuth 기반 로그인으로의 확장 여지를 남겨두었습니다.
    
2. 관심사 분리를 통한 추천, 제한, 피드백 기능과 자연스럽게 연결 가능성
    
    관심사를 분리하여 데이터를 저장하기 때문에 더 상세한 내용에 대한 데이터를 수집하고 싶은 경우 어렵지 않게 데이터를 추가할 수 있을 것입니다.
    

---

## Statistics 도메인

### **테이블 정의**

- DailyStatistics


    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | weekly_statistics_id | BIGINT | FK, Not null | 상위 주간 통계 |
    | date | DATE | Not null | 날짜 |
    | total_caffeine | FLOAT | Not null | 일일 총 섭취량 (mg) |
    | created_at  | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |

    기능적 역할

    `DailyStatistics` 테이블은 사용자의 **일일 섭취량 통계 정보**를 저장합니다. 

    - `Users` 테이블과 N:1 매핑


- WeeklyStatistics


    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | user_id | BIGINT | FK, Not null | 유저  |
    | monthly_statistics_id | BIGINT | FK, Not null | 상위 월간 통계 |
    | year | INTEGER | Not null | 연<br>    - 범위: `2025` ~ |
    | month | INTEGER | Not null | 월<br>    - 범위: `1` ~ `12` |
    | week_index | INTEGER | Not null | 주<br>    - 범위: `1` ~ `6` |
    | total_caffeine | FLOAT | Not null | 주 총 섭취량 (mg) |
    | daily_caffeine_avg | FLOAT | Not null | 일평균 섭취량(mg) |
    | over_intake_days | INTEGER | Not null | 초과 섭취일 수 |
    | ai_message | TEXT | Null | AI 생성 메세지 |
    | created_at  | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |

    기능적 역할

    `WeeklyStatistics` 테이블은 사용자의 **주간 섭취량 통계 정보**(일별 섭취량 및 평균, 초과 섭취일수)를 저장합니다. 카페인 리포트 화면에서 **주간 그래프**를 빠르게 제공하기 위해 설계되었습니다.

    - `Users` 테이블과 N:1 매핑
    - 주간 통계는 다수의 일일 통계로 구성된 상위 요소이므로, `DailyStatistics` 과 1:N 매핑

- MonthlyStatistics


    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | user_id | BIGINT | FK, Not null | 유저  |
    | annual_statistics_id | BIGINT | FK, Not null | 유저  |
    | year | INTEGER | Not null | 연<br>    - 범위: `2020` ~ 현재 연도 |
    | month | INTEGER | Not null | 월<br>    - 범위: `1` ~ `12` |
    | total_caffeine | FLOAT | Not null | 월 총 섭취량 |
    | weekly_caffeine_avg | FLOAT | Not null | 주평균 섭취량(mg) |
    | ai_message | TEXT | Null | AI 생성 메세지 |
    | created_at  | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |

    기능적 역할

    `MonthlyStatistics` 테이블은 사용자의 **월간 섭취량 통계 정보**(주별 섭취량 및 평균)를 저장합니다. 사용자의 월별 카페인 섭취 패턴을 분석하고, 카페인 리포트 화면에서 **월간 그래프**를 빠르게 제공하기 위해 설계되었습니다.

    - `Users` 테이블과 N:1 매핑
    - 월간 통계는 다수의 주간 통계로 구성된 상위 요소이므로, `MonthlyStatistics` 과 1:N 매핑

- AnnualStatistics


    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | user_id | BIGINT | FK, Not null | 유저  |
    | year | INTEGER | Not null | 연<br>    - 범위: `2020` ~ 현재 연도 |
    | total_caffeine | FLOAT | Not null | 연 총 섭취량 |
    | monthly_caffeine_avg | FLOAT | Not null | 연평균 섭취량(mg) |
    | jan_caffeine<br>feb_caffeine<br>mar_caffeine<br>apr_caffeine<br> may_caffeine<br> jun_caffeine<br>jul_caffeine<br>aug_caffeine<br>seb_caffeine<br>oct_caffeine<br>nov_caffeine<br>dec_caffeine | FLOAT | Not null | 월별 섭취량
    (1~12월 까지) |
    | ai_message | TEXT | Null | AI 생성 메세지 |
    | created_at  | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |

    기능적 역할

    `AnnualStatistics` 테이블은 사용자의 **연간 섭취량 통계 정보**(주별 섭취량 및 평균)를 저장합니다. 사용자의 연도별 개선 추세를 파악하고, 카페인 리포트 화면에서 **월간 그래프**를 빠르게 제공하기 위해 설계되었습니다. 사용자에게 연말 리포트를 제공하는데 추가적으로 활용할 예정입니다.

    - `Users` 테이블과 N:1 매핑

### **설계 근거 및 향후 확장성**

**설계 근거**

1. 계층별 통계 구조 설계

    현재 예상되는 기능으로는 실시간 추적 목적의 일별 리포트와 장기적 습관 및 피드백 목적의 주별, 월별, 연별 리포트 기능이 있습니다. 이러한 기능을 제공함에 있어 “일 단위”로 저장되는 데이터 만으로는 사용자에게 의미 있게 다가오는 시각화 자료로서의 구성이 어렵다고 판단했습니다.

    특정 시간 단위의 통계는 목적에 따라서 시각화 방식이 다릅니다. 그렇기 때문에 이러한 데이터를 단일 테이블로 관리하게 된다면 컬럼 수 증가, Null 컬럼 수 증가로 인한 성능 저하가 발생할 것이라 예상합니다. 이에 테이블을 `Daily`, `Weekly`, `Monthly`, `Annual`로 나눠 목적에 맞는 데이터를 저장하고자 했습니다.

2. 실시간 계산 vs 통계 테이블

    **a. 타입별 통계 테이블 구성 + 미리 계산**

    - 장점
        - 리포트 타입(연간/주간 등)에 맞는 데이터가 미리 계산되어 저장되어 있으므로, 단순히 조회하여 반환할 수 있음
        - 관심사 분리의 장점
            - 구성방식이 다른 리포트를 더욱 명확하게 설계가능 → 유지보수성 증가
            - 책임분리
        - 각 테이블 별로 성능 최적화 전략을 다르게 가져갈 수 있음
    - 단점
        - 섭취기록 수정 시, 리포트 종류별 테이블이 모두 업데이트 되어야함
        - 리포트 유형을 추가할 때 어려움 존재. 부가적인 테이블의 설계 및 테이블 범위에 맞는 데이터를 가져와야 함
        - 중복되는 필드와 로직이 테이블 간 반복

    **b. 통계-섭취기록 간의 매핑 테이블 + 실시간 계산**

    - 장점
        - 연결된 섭취기록으로부터 통계를 실시간 계산 가능
        → 섭취기록 수정 시에도, 별다른 업데이트 없음
        - 통계 범위를 유연하게 조합하여, 새로운 유형의 리포트를 추가할 수 있음
            - ex) 분기별 리포트
    - 단점
        - 리포트를 조회할 때마다, 리포트 타입(연간/주간 등)에 맞는 데이터 계산 로직이 수행됨 → 조회 성능 저하
        - 리포트 타입별 조건 분기로 인해 쿼리 복잡성이 증가할 수 있다
        - 유형별로 다른 성능 최적화 전략을 가져갈 수 없음
        - 테이블의 컬럼 중 NULL을 허용하는 컬럼이 많아질 수 있음

    **→ 조회 성능과 단순성, 관심사 분리의 장점을 기반으로, 
    타입별 통계 테이블 구성 + 미리 계산 방식을 채택하였습니다**  
    추가적으로, 그래프 로딩 속도를 최적화 하고 데이터를 재사용하기 위한 목적으로도, 통계 테이블 별도로 생성하기로 하였습니다.


3. 인덱싱 전략
- **월간 통계,** **주간 통계, 일일 통계**에 인덱싱 적용
    
    월간 통계
    
    ```java
    // 유저 아이디 기반 조회
    CREATE INDEX idx_user_year_month 
    ON monthly_statistics (user_id, year, month); 
    
    // 상위 테이블 (연간) 기반 조회
    CREATE INDEX idx_monthly_annual
    ON monthly_statistics (annual_statistics_id);
    ```
    
    주간 통계
    
    ```java
    // 유저 아이디 기반 조회
    CREATE INDEX idx_user_year_month_week
    ON weekly_statistics (user_id, year, month, week_num);
    
    // 상위 테이블 (월간) 기반 조회
    CREATE INDEX idx_weekly_monthly
    ON weekly_statistics (monthly_statistics_id);
    ```
    
    일일 통계
    
    ```java
    CREATE INDEX idx_daily_weekly
    ON daily_statistics (weekly_statistics_id);
    ```
    
    - 일일 통계는 단건 조회나 날짜 필터를 사용하지 않고, 항상 특정 주간 통계에 연관된 리스트를 조회하는 방식으로만 사용하므로, user_id 기반 인덱싱은 불필요
    
- 연간 통계에는 인덱싱 적용하지 않음
    - 연간 통계 테이블은 다른 통계 테이블에 비해 데이터가 매우 적음
    (월간 통계는 연간 통계의 12배)
    
    → 운영 중 `slow query log` 등의 도구를 통해 쿼리 성능 저하가 확인되면, 추후 확장 고려

**향후 확장성**

1. 카페인 섭취 외 다른 영양소의 섭취 관리 기능 추가

    `DrinkSizeNutritions` 테이블을 통해 크기 별 성분을 관리하고 있습니다. 해당 테이블에는 카페인 뿐만 아니라 추가적으로 음료의 6대 영양소와 같은 정보를 추가하는 것이 가능합니다. 향후, 이러한 특징을 활용하여 Statistics 도메인과의 연결을 통해 카페인 관리 정보만 제공하는 선에서 그치지 않고 건강 관리 기능으로의 확장 여지를 남겼습니다.

---

## Drinks 도메인

### **테이블 정의**

- Cafes 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | name | VARCHAR(20) | NOT NULL | 이름<br>- 예: `BASIC`, `STARBUCKS` |
    | created_at | TIMESTAMP | NOT NULL | 생성 시각 |
    | updated_at | TIMESTAMP | NOT NULL | 수정 시각 |
    | deleted_at | TIMESTAMP | NULL | 삭제 시각 |
    
    기능적 역할
    
    `Cafes` 테이블은 서비스에서 등록할 수 있는 음료의 **브랜드** 정보를 저장합니다. 
    사전에 정의한 카페 브랜드 목록으로, 서비스 내에서 유저가 직접 등록할 수 없습니다.
    브랜드별 실제 카페인 성분을 기준으로, 유저에게 **더욱 정확한 섭취 추적**을 제공할 수 있습니다.
    
    - 하나의 카페에 다수의 음료가 속할 수 있으므로 `Drinks` 테이블과 1:N 매핑
    

- Drinks 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | cafe_id | BIGINT | FK, Not null | 카페 |
    | name | VARCHAR(20) | Not null | 이름 |
    | type | VARCHAR(20) | Not null | 종류 |
    | created_at | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `Drinks` 테이블은 서비스에서 등록할 수 있는 **음료** 정보를 저장합니다. 
    사전에 정의한 음료 목록으로, 서비스 내에서 유저가 직접 등록할 수 없습니다.
    브랜드와 크기에 맞는 실제 카페인 성분을 기준으로, 유저에게 **더욱 정확한 섭취 추적**을 제공할 수 있습니다.
    
    - 하나의 카페에 다수의 음료가 속할 수 있으므로 `Cafes` 테이블과 N:1 매핑
    - 음료를 여러 사이즈로 구분할 수 있고, 사이즈별 세부 영양 정보를 가질 수 있으므로, `DrinkSizeNutritions` 테이블과 1:N 매핑
    

- DrinkSizeNutritions 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | dirnk_id | BIGINT | FK | 음료 고유 식별자 | 
    | size | VARCHAR(15) | NOT NULL | 크기<br> - 값: `small`, `medium`, `large`, `extra large` |
    | capacity_ml | INTEGER | NOT NULL | 용량 |
    | caffeine_mg | FLOAT | NOT NULL | 카페인 함량 |
    
    기능적 역할
    
    `DrinkSizeNutritions` 테이블은 음료의 사이즈별 용량과 카페인 함량 정보를 관리합니다.
    동일 음료라도 사이즈 (Tall, Grande, Venti 등)에 따라 카페인 함량이 달라지므로, 별도 테이블을 두었습니다. 사이즈별 실제 카페인 성분을 기준으로, 유저에게 **더욱 정확한 섭취 추적**을 제공할 수 있습니다.
    
    추후 칼로리(calories), 당분(sugar_g), 지방(fat_g) 등 추가적인 영양 성분 정보와 커스텀 옵션(시럽 추가, 샷 추가 등)에 따른 카페인 변화량 관리 시스템으로 확장 가능성이 있습니다
    

- UserFavoriteDrinks
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 유저 선호 음료 고유 식별자 |
    | user_id | BIGINT | FK | 유저 고유 식별자 |
    | drink_id | BIGINT | FK | 음료 고유 식별자  |
    
    기능적 역할
    
    `UserFavoriteDrinks` 테이블은 유저가 선호하는 음료를 저장합니다.
    사용자의 취향 기반 음료 추천과 자주 마시는 음료 자동 기록 기능을 구현하기 위해 생성하였습니다. 
    복합 PK: (user_id, drink_id)로 중복 등록을 방지하도록 설계하였습니다.
    
    - 유저와 음료의 M:N 관계를 위한 조인 테이블
    - 한 유저는 다수의 선호 음료를 저장할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 음료는 다수의 유저가 선호할 수 있으므로, `Drinks` 테이블과 N:1 매핑
    

### **설계 근거 및 확장 가능성**

Drinks 테이블을 중심으로 한 테이블 분리 전략

설계 근거

1. 관심사 분리
    
    음료와 관련되어 있는 정보 중, 카페 브랜드, 음료, 음료 성분에 대한 데이터를 각각 `Cafes`, `Drinks`, `DrinkSizeNutritions` 테이블로 나눠서 저장하도록 설계했습니다.
    
2. 카페 별 동일 이름의 음료, 다른 영양 정보를 가지는 상황에 대응
    
    카페 별로 제공되는 음료의 목록은 같을 수 있으나 사용하는 원두에 따라 카페인 함유량과 용량이 달라질 수 있습니다. 서비스에서 제공할 예정인 카페인 리포트 관련 기능에서는 해당 데이터를 보다 정확하게 관리해야 할 필요성이 있다고 생각했고 이에 `DrinkSizeNutritions` 테이블을 별도로 생성해서 관리하는 것이 음료의 데이터 중복을 최소화 하면서도 데이터 수정 시 유연성을 가져갈 수 있다고 판단했습니다.
    

향후 확장성

1. 개인 맞춤형 추천 기능으로의 확장 여지
    
    현재 관심사에 따라 테이블이 분리되어 있는 구조입니다. 그렇기에 향후 맞춤형 추천 기능을 도입하게 된다면 테이블에 관련 데이터 컬럼을 추가하는 것이 어렵지 않을 것으로 예상됩니다.
    
    이를 활용해 카페 별 특징 데이터를 추가해 유저의 선호도 기반으로 맞춤형 카페 추천을 진행한다거나 음료 테이블에 음료 별 태그 등을 추가해 좋아할만한 비슷한 음료를 추천하는 기능으로의 확장이 가능할 것으로 예상됩니다.
    
2. 개인 데이터 근거 리포트 관련 기능 추가
    
    현재 기획에서는 섭취 기록을 바탕으로 카페인 잔존량 그래프, 개인별 권장 카페인 수치 등을 제공하는 것을 목표로 하고 있습니다. 현재의 테이블 구조에서는 유저의 섭취 내역에 따른 통계 수치를 계산하는 것이 용이하고, 이를 바탕으로 추가적인 분석이 가능할 것으로 예상됩니다. 이러한 특징을 활용해 유저의 음료 섭취 패턴을 바탕으로 어느 시간대에 먹으면 좋을지 추천하는 기능으로의 확장이 가능할 것 같습니다.
    

---

## Caffeine **도메인**

### **테이블 정의**

- CaffeineIntakeInfo 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | user_id | BIGINT | FK, Not Null | 유저 |
    | drink_id | BIGINT | FK, Not Null | 섭취 음료 |
    | intake_time | TIMESTAMP | Not Null | 섭취 시각 |
    | drink_count | INTEGER | Not Null | 섭취 잔 수 |
    | caffeine_amount_mg | FLOAT | Not Null | 섭취 카페인량 |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | updated_at | TIMESTAMP | Not Null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `CaffeineIntakeInfo` 테이블은 사용자의 **카페인 섭취 기록**을 저장하는 이력 관리 목적으로 설계하였습니다. 사용자가 어떤 음료를 언제, 얼마나, 섭취했는 지와 그에 따른 카페인 총량을 기록합니다
    해당 테이블에 저장되는 카페인 섭취 데이터에 따라, 사용자의 **하루 카페인 잔존량 그래프**와 **일일/주간/월간 섭취 통계 리포트**를 제공합니다.
    
    - 한 유저는 다수의 섭취 이력을 가질 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 음료는 다수의 섭취 이력에 저장될 수 있으므로, `Drinks` 테이블과 N:1 매핑

- CaffeineResiduals 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | user_id | BIGINT | PK, FK | 유저 고유 식별자 |
    | target_date | DATE | Not Null | 기준 날짜 |
    | hour | INTEGER | Not Null | 시각 |
    | residue_amount_mg | FLOAT | Not Null | 잔존량 |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | updated_at | TIMESTAMP | Not Null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `CaffeineResiduals` 테이블은 사용자 체내에 남아있는 카페인 잔여량을 추적하고 관리하는 목적으로 설계하였습니다. 특정 날짜(target_date)의 특정 시간(hour)에 사용자 체내에 예상되는 **카페인 잔존량**을 저장합니다. 
    사용자에게 현재 체내 카페인 수준과 예상 소멸 시간에 대한 정보를 제공하는 기반이 되며, 추가 카페인 섭취 권장 여부 등의 사용자 가이드를 위한 데이터로 사용됩니다.
    
    - 한 유저는 날짜와 시간에 따른 다수의 카페인 잔존량을 가지므로, `Users`테이블과 N:1 매핑

### **설계 근거 및 확장 가능성**

**설계 근거**

1. 기능별 테이블 분리
    
    `CaffeineIntakeInfo`는 사용자 행동과 같은 로그를 저장하고, `CaffeineResiduals`는 로그를 기반으로 연산된 결과를 저장하는 의도로 설계했습니다.
    
    `CaffeineResiduals` 에 저장되는 데이터의 경우 실시간으로 계산을 진행할 수도 있습니다. 하지만, 리포트 조회나 데이터 추가 간 성능 저하가 우려되었고 그렇기 때문에 프론트엔드에서 처리하는 것이 아닌 백엔드에서 사전에 계산된 값을 저장하고 활용하기 위해 테이블을 추가적으로 정의했습니다.
    

**향후 확장성**

1. IoT 장비와 같이 부가적인 사용자의 생체 기반 정보를 추가해 더욱 개인 맞춤형 서비스로의 확장 가능성
2. 그룹 단위 사용자 패턴 대응
    
    현재는 단일 사용자의 카페인 섭취 이력/잔존량을 전제로 설계되어 있습니다. 하지만, 추후 기능 추가를 통해 organization 단위로 소속된 인원들의 카페인 섭취 이력/잔존량을 관리하도록 기능 확장이 가능할 것 같습니다. 이 경우, 유저 정보 조회에 있어 `user_id`를 기준으로 인덱싱을 하게 된다면 성능 저하 없이 특정 그룹에 속한 유저 정보를 조회할 수 있을 것이라 기대합니다.
    
3. 카페인 이외 성분 추적을 위한 확장 가능성

---

## Chattin**g 도메인**

### **테이블 정의**

- ChatRooms 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK, Auto_increment | 고유 식별자 |
    | user_id | BIGINT | FK, Not Null | 생성자 |
    | expired_at | TIMESTAMP | Not null | 유효 시각 |
    | max_member_count | INTEGER | Not null | 최대 참여 인원 수<br>- 범위: `2` ~ `30` |
    | current_member_count | INTEGER | Null | 현재 참여 인원 수<br>- 기본값: `1` |
    | created_at | TIMESTAMP | Not null | 생성 시각 |
    | updated_at | TIMESTAMP | Not null | 수정 시각 |
    | deleted_at | TIMESTAMP | Not null | 삭제 시각 |
    
    기능적 역할
    
    `ChatRooms` 테이블은 제공되는 서비스의 기능 중, **커피챗의 메타 정보**를 저장합니다.
    커피챗 화면에 직접 노출되는 제목, 설명, 참여 인원수 등의 정보를 포함하며, 
    `ChatRoomMember`, `ChatEvaluations`, `ChatRoomTag` 테이블과의 관계를 통해 참여자 정보, 후기 데이터, 태그 등 부가적인 정보은 JOIN 연산으로 조회할 수 있도록 설계되었습니다.
    
    - 한 유저는 다수의 커피챗을 개설할 수 있으므로, `Users` 테이블과 N:1 매핑
    - 한 커피챗에 다수의 유저가 참여할 수 있으므로, `ChatRoomMember` 와 1:N 매핑
    - 한 커피챗에 다수의 메세지가 포함될 수 있으므로, `Messages` 와 1:N 매핑
    - 한 커피챗에 다수의 태그가 포함될 수 있으므로, `ChatRoomTag` 와 1:N 매핑
    - 한 커피챗에 다수의 사용자별 후기를 작성할 수 있으므로, `ChatEvaluations` 와 1:N 매핑

- ChatRoomMember 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | room_id | BIGINT | PK, FK → ChatRoom | 채팅방 고유 식별자 |
    | user_id | BIGINT | PK, FK → User | 유저 고유 식별자 |
    | is_evaluated | BOOL | Not Null | 후기 작성 여부<br>- 기본값: `false` |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `ChatRoomMember` 테이블은 채팅방에 참여한 유저 정보를 저장합니다.
    커피챗이 끝난 이후의 후기 작성 여부를 함께 기록 합니다.
    복합 PK: (user_id, room_id)로 중복 등록을 방지하도록 설계하였습니다.
    
    - 채팅방과 사용자간의 다대다 (M:N) 관계를 위한 조인 테이블
    - 한 유저는 다수의 커피챗에 참여할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 커피챗은 다수의 유저가 참여할 수 있으므로, `ChatRooms` 테이블과 N:1 매핑

- ChatEvaluations 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별키 |
    | room_id | BIGINT | FK → ChatRoom | 채팅방 |
    | user_id | BIGINT | FK → User | 작성자 |
    | content_text | TEXT | Not Null | 후기 내용 |
    | content_img_url | VARCHAR(255) | Null | 이미지 URL (선택 업로드용) |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `ChatEvaluations` 테이블은 커피챗 종료 후, 사용자가 작성한 후기 작성을 저장하고 관리합니다.
    텍스트와 이미지 기반으로 후기를 작성할 수 있도록 설계하였습니다.
    
    - 한 유저는 다수의 커피챗 후기를 작성할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 커피챗은 다수의 사용자별 커피챗 후기를 포함할 수 있으므로, `ChatRooms` 테이블과 N:1 매핑

- Messages 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별키 |
    | room_id | BIGINT | FK → ChatRoom | 채팅방 |
    | user_id | BIGINT | FK → User | 작성자 |
    | content_text | VARCHAR(300) | Not Null | 내용 |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `Messages` 테이블은 사용자가 커피챗에 전송한 메세지 텍스트를 저장합니다.
    
    - 한 유저는 다수의 메세지를 작성할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 커피챗은 다수의 메세지를 포함할 수 있으므로, `ChatRooms` 테이블과 N:1 매핑

### **설계 근거 및 확장 가능성**

**설계 근거**

1. 관심사 분리
    
    커피챗 기능의 구현에는 채팅방, 채팅에 참여한 참가자, 채팅 내역을 저장할 필요가 있고, 저희가 제공할 서비스에서는 부가적으로 해당 경험에 대한 후기를 작성하는 기능을 추가할 예정입니다.
    
    이러한 기능을 제공함에 있어 하나의 테이블 만으로는 데이터를 세분화하여 관리하기 까다롭고 기능 구현에 있어 어려움이 따를 것으로 예상했습니다.
    
    그렇기에 정규화를 통해 관심사를 나눠서 관리할 수 있도록 했습니다. `ChatRooms` 테이블의 경우 화면 상 에 드러나는 채팅방의 필수 구성 요소를 관리하도록 했습니다.
    
    `ChatRoomMember` 테이블의 경우 해당 커피챗에 참여했던 인원 정보를 관리하고, `is_evaluated` 컬럼의 추가를 통해 해당 인원의 후기 작성 여부를 판단할 수 있도록 했습니다.
    
    `ChatEvaluations` 테이블에는 커피챗 경험에 대해 유저가 남긴 후기에 대한 정보를 관리하도록 했습니다.
    

**향후 확장성**

1. AI를 활용한 검열 기능 도입
    
    채팅 이용 간 부적절한 언어나 표현을 사용하는 경우가 발생할 수 있습니다. 이러한 경우, 특정 유저의 제재 처리나 채팅을 보내기에 앞서 AI를 활용한 검열을 진행해 부적절한 언어나 표현이 포함되어 있는 경우 해당 메시지가 전송되지 않는 기능으로의 확장 여지를 남겼습니다.
    
2. AI를 활용한 태그 기반 커피챗 추천 기능 도입
    
    채팅방 참여에 앞서 채팅방의 구성 인원들이 가진 관심사가 본인의 관심사와 동떨어져 있는 경우가 발생할 수 있습니다. 어색한 분위기를 방지하고자 채팅방 별로 도입되는 태그를 활용하여 AI가 분석한 사용자 성향과 비슷한 부류의 채팅방을 추천하는 기능을 추가할 수 있을 것 같습니다.
    

---

## Challenges 도메인

### **테이블 정의**

- Challenges 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK  | 고유 식별자 |
    | user_id | BIGINT | FK, Not Null | 생성자 |
    | name | VARCHAR(25) | Not Null | 이름 |
    | goal | VARCHAR(50) | Not Null | 목표 |
    | reward | INTEGER | Not Null | 리워드 커피콩<br>- 기본값: `0` |
    | content_detail | VARCHAR(500) | Not Null | 상세내용 |
    | start_date | DATE | Not Null | 시작일 |
    | end_date | DATE | Not Null | 마감일 |
    | representatative_image_url | VARCHAR(255) | Null | 대표 이미지 |
    | current_member_count | INTEGER | Not Null | 현재 참여 인원수<br>- 기본값:`0` |
    | bookmark_count | INTEGER | Not Null | 북마크 수<br>- 기본값: `0` |
    | created_at | TIMESTAMP | Not Null | 생성시각 |
    | updated_at | TIMESTAMP | Not Null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `Challenges` 테이블은 사용자가 생성했거나 참여할 수 있는 챌린지의 기본 정보를 관리합니다.
    챌린지의 이름, 목표, 보상, 상세 설명 등 핵심 데이터를 담고 있으며, 참여 인원 및 북마크 수와 같은 통계 데이터도 함께 관리합니다.
    `ChallengeMember`, `ChallengeBookMarks`, `ChallengeTag` 테이블과의 관계를 통해 참여자 정보, 북마크, 태그 등 부가적인 정보은 JOIN 연산으로 조회할 수 있도록 설계되었습니다.
    
    - 한 유저는 다수의 챌린지을 개설할 수 있으므로, `Users` 테이블과 N:1 매핑
    - 한 챌린지에 다수의 유저가 참여할 수 있으므로, `ChallengeMember` 와 1:N 매핑
    - 한 챌린지에 다수의 댓글이 포함될 수 있으므로, `ChallengeComments` 와 1:N 매핑
    - 한 챌린지에 다수의 태그가 포함될 수 있으므로, `ChallengeTag` 와 1:N 매핑
    - 한 챌린지에 다수의 사용자별 북마크가 포함될 수 있으므로, `ChallengeBookMarks` 와 1:N 매핑

- ChallengeMember 테이블
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | challenge_id | BIGINT | FK → Challenge | 챌린지 고유 식별자 |
    | user_id | BIGINT | FK → User | 유저 고유 식별자 |
    | progress_rate | FLOAT | Not Null | 챌린지 진행도<br>- 기본값: `0` |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `ChallengeMember` 테이블은 챌린지에 참여한 유저 정보를 저장합니다.
    참여 시점과 진행률을 함께 관리하여 챌린지 진행상황을 추적하는 역할을 합니다.
    복합 PK: (user_id, challenge_id)로 중복 등록을 방지하도록 설계하였습니다.
    
    - 챌린지와 사용자간의 다대다 (M:N) 관계를 위한 조인 테이블
    - 한 유저는 다수의 챌린지에 참여할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 챌린지는 다수의 유저가 참여할 수 있으므로, `Challenges` 테이블과 N:1 매핑

- ChallengeComments
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | challenge_id | BIGINT | FK, Not Null | 챌린지 |
    | user_id | BIGINT | FK, Not Null | 작성자 |
    | content | VARCHAR(100) | Not Null | 내용 |
    | created_at | TIMESTAMP | Not Null | 생성 시각 |
    | updated_at | TIMESTAMP | Not Null | 수정 시각 |
    | deleted_at | TIMESTAMP | Null | 삭제 시각 |
    
    기능적 역할
    
    `ChallengeComments` 테이블은 유저가 챌린지 상세 페이지에 작성한 댓글을 저장합니다.
    
    - 한 유저는 다수의 댓글를 작성할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 챌린지은 다수의 댓글을 가질 수 있으므로, `Challenges` 테이블과 N:1 매핑

- ChallengeBookMarks
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | user_id | BIGINT | PK, FK | 북마크한 유저 식별자 |
    | challenge_id | BIGINT | PK, FK | 북마크된 챌린지 식별자 |
    
    기능적 역할
    
    `ChallengeBookMarks` 테이블은 사용자가 관심 있는 챌린지를 북마크한 내역을 관리하며, 즐겨찾기 목록 제공, 인기 챌린지 통계, 개인화 추천 등에 활용할 목적으로 설계되었습니다.
    복합 PK: (user_id, challenge_id)로 중복 등록을 방지하도록 설계하였습니다.
    
    - 한 유저는 다수의 챌린지를 북마크 할 수 있으므로, `Users`테이블과 N:1 매핑
    - 한 챌린지은 다수의 유저가 북마크 할 수 있으므로, `Callenges` 테이블과 N:1 매핑

### **설계 근거 및 확장 가능성**

**설계 근거**

1. 관심사 분리
    
    하나의 챌린지를 기준으로 북마크만 하고 참여는 안 함, 참여했고 진행률은 80%, 참여 후 탈퇴했으며 댓글을 남김과 같은 상태를 관리함에 있어 단일 테이블 구성으로는 한계가 명확하다고 판단했습니다. 이에 데이터의 관심사에 따라 `ChallengeBookMarks`, `ChallengeMember`, `ChallengeComments` 와 같은 부가적인 테이블로 나눠 `Challenges` 테이블과 관계를 형성하도록 했습니다.
    
    각 관심사가 독립적인 테이블로 구성되어 있기 때문에 기회 간 요구사항이 추가되거나 변경되는 경우, 해당 관심사를 관리하는 테이블에만 수정을 진행하면 되기에 유지보수 측면에서 이점이 있을 것이라 판단했습니다.
    

**향후 확장성**

1. 챌린지 완수 이후 지급되는 커피콩 리워드를 활용한 교환 기능 추가

챌린지 완료 시 `reward` 필드를 통해 커피콩을 리워드로 지급하고, 이 커피콩을 누적하여 사용자가 다양한 상품(굿즈) 혹은 서비스 혜택과 교환할 수 있도록 커피콩 마켓 기능으로 확장할 수 있습니다.

---

## Tags 도**메인**

### **테이블 정의**

- Tags
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | name | VARCHAR(20) | UNIQUE,<br>Not Null | 이름 <br>- 예: "운동", "새벽형", "집중" |
    
    기능적 역할
    `Tags` 테이블은 챌린지, 커피챗에 주제나 특성을 부여하여 분류하기 위해 설계되었습니다.
    사용자 탐색 및 추천 기능에서 필터링 기준으로 활용됩니다.
    
    - 한 태그가 다수의 커피챗에 포함될 수 있으므로, `ChatRoomTag` 와 1:N 매핑
    - 한 태그가 다수의 챌린지에 포함될 수 있으므로, `ChallengeTag` 와 1:N 매핑

<br>

- ChatRoomTag
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | tag_id | BIGINT | FK | 태그 고유 식별자 |
    | chat_id | BIGINT | FK | 채팅방 고유 식별자 |
    
    기능적 역할
    
    `ChatRoomTag` 테이블은 커피챗에 달린 태그 정보를 저장합니다.
    복합 PK: (tag_id, chat_id)로 중복 등록을 방지하도록 설계하였습니다.
    
    - 태그와 챌린지간의 다대다 (M:N) 관계를 위한 조인 테이블

- ChallengeTag
    
    
    | 컬럼명 | 타입 | 제약조건 | 설명 |
    | --- | --- | --- | --- |
    | id | BIGINT | PK | 고유 식별자 |
    | tag_id | BIGINT | PK, FK | 태그 고유 식별자 |
    | challenge_id | BIGINT | PK, FK | 챌린지 고유 식별자 |
    
    기능적 역할
    
    `ChallengeTag` 테이블은 챌린지에 달린 태그 정보를 저장합니다.
    복합 PK: (tag_id, challenge_id)로 중복 등록을 방지하도록 설계하였습니다.
    
    - 태그와 챌린지간의 다대다 (M:N) 관계를 위한 조인 테이블

### **설계 근거 및 확장 가능성**

**설계 근거**

태그는 챌린지와 커피챗 등 다양한 콘텐츠에 주제성을 부여하고, 탐색 및 추천 기능에서 공통된 분류 기준으로 활용되기 때문에 별도 테이블로 분리하여 관리합니다. 이를 통해 콘텐츠와 태그 간 다대다 관계를 유연하게 표현할 수 있습니다.

**향후 확장성**

태그 기반으로 사용자 관심 주제를 분석하거나, 인기 태그 순위 제공, 유사 태그 자동 추천 등 개인화된 탐색 및 추천 시스템으로 확장할 수 있습니다.


