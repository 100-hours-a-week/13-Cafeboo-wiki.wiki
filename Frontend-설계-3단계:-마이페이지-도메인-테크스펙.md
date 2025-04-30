## 📌 **배경 (Background)**

**프로젝트 목표**

본 프로젝트는 사용자가 카페인 루틴을 기록하는 과정을 바탕으로, 개인화된 피드백을 제공하고, 일상 루틴과 감정을 기록하며 사람들과의 연결을 돕는 ‘카페인 기반 라이프로그 플랫폼’을 목표로 합니다. 이를 위해 사용자 경험(UX)을 개선하고, 효율적인 개발을 위한 프론트엔드 구조를 설계하고 구현하는 데 중점을 둡니다.

<br>

## 📌 **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용**

- **커피 구매 기능:** 카페인 관리와 기록이 주 목적으로 직접 커피를 구매할 수 있는 기능은 프로젝트 방향성에 맞지 않아 포함되지 않습니다.
- **커피챗 플랫폼의 대대적인 기능 확장:** 커피챗의 매칭 기능과 기본적인 채팅 기능은 제공되지만, 이번 프로젝트에서는 커피챗 내에서의 고급 기능(예: 화상 회의, 정산 등)은 포함되지 않습니다. 이러한 기능들은 향후 확장할 수 있는 부분으로 남겨두고, 기본적인 소통 기능에 집중합니다.
- **카페 제휴 프로그램 통합:** 특정 카페 브랜드와의 제휴를 통한 할인이나 특별 혜택 제공 기능은 이번 프로젝트의 범위에 포함되지 않습니다.

<br>


## 📌 **아키텍처 개요 (Architecture Overview)**


- **프레임워크/라이브러리:** React (v18) + Vite
    - 빠른 빌드 및 핫 리로딩을 위한 Vite 사용합니다.
- **상태 관리 (State Management):** Zustand
    - 간단하고 가벼운 상태 관리, 글로벌 상태와 로컬 상태 모두 관리할 수 있으며, React Context API보다 높은 성능과 간편한 사용성 제공합니다.
- **UI 컴포넌트:** Tailwind CSS (디자인 시스템 기반) + shadcn/ui
    - 반응형 디자인을 고려하여 taildwind css로 스타일을 적용하고 shadcn/ui로 UI 구성요소의 일관성과 재사용성을 높입니다.
- **스타일링:** Tailwind CSS( + styled-components)
    - 반응형 웹과 모바일 화면을 최적화하는 스타일링을 위해 Tailwind CSS를 기본으로 사용합니다.
    - 복잡한 UI 컴포넌트나 스타일링이 어려운 부분은 styled-components를 사용하여 컴포넌트 기반 스타일링을 프로젝트 필요에 맞춰 적용할 수 있습니다.
- **폼(Form) 관리:** React Hook Form
    - 폼 상태 관리 및 유효성 검증을 간소화하고, 성능 최적화 측면에서 유리합니다.
- **데이터 페칭(Data Fetching):** Tanstack Query
    - 데이터 요청 및 캐싱, 상태 관리를 효율적으로 처리하며, API 요청에 대한 오류 처리 및 재시도를 자동화할 수 있습니다.

<br>

## 📌 페이지 구조

### **`/mypage`**

- **마이 페이지 페이지**
- **주요 기능**
    - 내 정보(닉네임, 권장량, 커피콩 개수, 챌린지 참여 횟수) 확인
    - 다크모드 토글
    - 로그아웃/회원탈퇴
- **라우팅**
    - `/mypage` **→** 내 정보 수정 우측 버튼 클릭 → `/mypage/edit`
    - `/mypage` → 알림 설정 우측 버튼 클릭 → `/mypage/notification`
- **주요 컴포넌트**
    - `ProfileCard`: 사용자 프로필 정보 표시
    - `SettingsMenu`: 설정 메뉴 리스트

### **`/mypage/edit`**

- **내 건강 정보 수정 페이지**
- **주요 기능**
    - 내 건강 정보 수정
- **라우팅**
    - `/mypage/edit` **→** 뒤로 가기 버튼 클릭 → `/mypage`
- 주요 컴포넌트
    - `HealthInfoEditor`

<br>

## 📌 컴포넌트 구조


### `ProfileCard`

- **역할**
    
    사용자 프로필(프로필 이미지, 닉네임, "내 정보 수정" 버튼)과 통계 정보(일일 권장 섭취량, 커피콩, 챌린지 참여 횟수)를 하나의 카드 컴포넌트로 표시합니다.
    
- **Props & Interface**
    
    ```tsx
    interface ProfileCardProps {
      nickname: string;
      profileImageUrl: string;
      caffeineLimit: number; 
      beanCount: number;
      challengeCount: number;
      onEditClick: () => void;
    }
    ```
    
- **기능 요약**
    - 프로필 영역 (이미지 + 닉네임 + 내 정보 수정 버튼) 표시
    - 통계 수치 영역(3개) 한 줄로 표시
    - 클릭 시 `/mypage/edit`으로 이동
- **스타일링**
    - 전체 카드 형태 (라운드 + 그림자)
    - 상단: 좌측 원형 프로필 이미지, 닉네임 (굵게), 우측 ">" 아이콘
    - 하단: 통계 3개-단위 포함 (`mg`, `개`, `회`)

### `SettingsMenu`

- **역할**
    
    알림 설정, 다크모드 전환, 로그아웃, 회원탈퇴 등의 설정 메뉴를 제공합니다.
    
- **Props & Interface**
    
    ```tsx
    interface SettingsMenuProps {
      darkMode: boolean;
      onToggleDarkMode: () => void;
      onNavigateNotification: () => void;
      onLogout: () => void;
      onDeleteAccount: () => void;
    }
    ```
    
- **기능 요약**
    - 메뉴 항목은 리스트 형식으로 렌더링됨
    - 각 항목별 동작:
        1. **다크 모드**: 토글 스위치 (on/off 표시)
        2. **알림 설정**: 오른쪽 화살표 버튼, `/mypage/notification` 등으로 이동
        3. **로그아웃**: 클릭 시 로그아웃 실행
        4. **회원 탈퇴**: 클릭 시 탈퇴 절차 실행
- **스타일링**
    - 항목 전체는 좌측 정렬 텍스트와 우측 컨트롤로 구성
    - 각 항목은 동일한 높이와 패딩 유지
    - `다크 모드`: 우측에 스위치 컴포넌트
    - 나머지 항목: 우측에 ">" 아이콘 (또는 클릭 액션 표시)
    - 리스트 사이에 구분선(선택) 또는 충분한 마진으로 구분

### `HealthInfoEditor`

- **역할**
    
    마이페이지에서 사용자 건강 정보 및 카페인 관련 설정을 한 페이지에서 수정할 수 있는 컴포넌트입니다.
    
- **Props & Interface**
    
    ```tsx
    interface HealthInfoEditorProps {
      onSave: (data: {
        gender: string;
        age: number;
        height: number;
        weight: number;
        pregnancy: boolean;
        birthControl: boolean;
        smoking: boolean;
        liverDisease: boolean;
        caffeineSensitivity: number;
        dailyIntake: number;
        userFavoriteDrinks: string[];
        usualIntakeTimes: string[];
        sleepStartTime: string;
        sleepEndTime: string;
      }) => Promise<void>;
    }
    ```
    
- **기능 요약**
    - 사용자 건강정보를 가져와 표시
    - 수정하기 버튼 클릭 시 `onSave`를 통해 Promise로 저장 요청
- **스타일링**
    - 입력 항목들은 구분되는 박스 및 타이틀로 시각적으로 나뉨
    - 각 라벨 및 입력값은 세로 정렬
    - 태그 선택 영역은 가로 스크롤 또는 자동 줄바꿈
    - 자주 마시는 시간대는 +버튼으로 항목 추가 가능
    - 수정 버튼은 페이지 하단에 고정 or 충분한 여백 아래 배치

<br>

## 📌 상태 관리 전략

1. **Local State (React useState)**

- **UI 조작 중심의 상태**는 각 컴포넌트에서 로컬 상태로 관리합니다.
    - 사용자 프로필 정보
    - 사용자 입력값 (키, 몸무게, 성별, 생년월일 등)
    - 버튼 클릭 시 발생하는 메시지 또는 인터랙션 처리

2. **Server Cache State (TanStack Query)**

- 서버와 통신하는 모든 데이터는 Server Cache 관리
    - 사용자 정보 조회
    - 사용자 정보 수정

<br>

## 📌 API 연동

- **호출할 백엔드 API 목록**
    - `POST /api/v1/auth/logout` : 로그아웃
    - `GET /api/v1/users/{userId}/health` : 유저 건강 정보 조회
    - `PATCH /api/v1/users/{userId}/health` : 유저 건강 정보 수정
    - `GET /api/v1/users/caffeine` : 유저 카페인 정보 조회
    - `PATCH /api/v1/users/caffeine` : 유저 카페인 정보 조회
- **API 호출 처리**
    - axios를 통해 모든 API 요청을 처리합니다.
        - **응답 처리**: 응답이 성공적이면 데이터는 상태로 저장하고, 실패 시 오류 메시지를 사용자에게 표시합니다.
        - **로딩 상태** 관리: 요청이 진행 중일 때 로딩 스피너를 표시합니다.
        - **에러 처리**: API 호출 실패 시, 오류 메시지를 표시하고, 콘솔에 로깅하여 디버깅을 돕습니다.
    - TanStack Query를 사용하여 서버에서 가져온 데이터를 캐싱하고, 중복 호출을 방지합니다.
    - 데이터가 변경되면, **`invalidateQueries`** 을 사용하여 관련 데이터를 새로 고칩니다.