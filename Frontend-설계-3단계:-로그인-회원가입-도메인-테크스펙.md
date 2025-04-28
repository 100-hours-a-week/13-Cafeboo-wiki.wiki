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

**`/`** 

- 로고 및 로딩중 UI(스플래시 화면)
- **라우팅(자동 리다이렉트)**
    - 이전 로그인 되어 있음 → `/home`
    - 이전 로그인 안되어 있음 → `/login`
- **주요 컴포넌트**: **`SplashScreen`**

**`/login`**

- **로그인 페이지**
- **주요 기능**
    - 소셜 로그인
    - 이메일 로그인
- **라우팅**
    - `/login` → 회원가입 클릭 → `/signup`
    - `/login` → 첫 소셜 로그인 → `/onboarding`
    - `/login` → 로그인 성공 → `/home`

**`/signup`**

- **회원가입 페이지**
- **주요 기능**
    - 회원가입 폼 입력
    - 닉네임 중복 검사
- **라우팅**
    - `/signup` → 회원가입 버튼클릭 → `/onboarding`
    - `/signup` → 로그인 클릭 → `/login`

**`/onboarding`**

- **온보딩 인터뷰 페이지**
- **주요 기능**
    - 스텝별로 사용자의 건강/카페인 정보 받기, 알림 설정
    - 각 스텝에서 사용자가 선택한 정보를 저장하고, 다음 스텝으로 이동하도록 유도
    - step 1~4이 존재
- **라우팅**
    - `/onboarding` → 네 번째 스텝 완료 버튼 클릭 → `/home`

<br>

## 📌 컴포넌트 구조

### **`SplashScreen (스플래시 화면)`**

```tsx
tsx
복사편집
interface StepProgressProps {
  currentStep: number;  // 현재 스텝 번호
  totalSteps: number;   // 전체 스텝 수
}

```

- **역할**
    - 시작 시 로고와 로딩 화면을 표시하며, 로그인 상태에 따라 자동으로 리다이렉트 (`/home` 또는 `/login`).
    - 초기화가 완료되면 해당 화면을 자동으로 종료하고, 로그인 상태에 맞는 페이지로 리다이렉트합니다.
- **Props & Interface**
    
    ```tsx
    interface SplashScreenProps {
      redirectToHome: boolean;  // 로그인 상태에 따른 리다이렉트 여부
    	checkLoginStatus: () => boolean;  // 로그인 상태를 확인하는 함수
      onRedirect: (redirectToHome: boolean) => void;  // 리다이렉트 처리 함수
    }
    ```
    
- **기능 요약**
    - 로그인 여부에 따라 `/home` 또는 `/login`으로 리다이렉트합니다.
    - 로그인 상태를 확인하고, 로딩 스피너를 표시합니다.
- **스타일링**
    - 화면 중앙에 로고와 로딩 애니메이션을 배치합니다.
    - 로딩 스피너로 로딩 중을 나타냅니다.
- **사용 예시**
    
    ```tsx
     <SplashScreen
            redirectToHome={false} // 기본값은 false, 로그인 여부에 따라 달라짐
            checkLoginStatus={checkLoginStatus}
            onRedirect={onRedirect}
     />
    ```
    

### **`LoginForm (이메일 로그인 폼)`**

- **역할**
    - 사용자가 이메일과 비밀번호를 입력하여 로그인할 수 있는 폼을 제공합니다.
    - 이메일 로그인 후, 로그인 성공 시 `/home`으로 이동합니다.
- **Props & Interface**
    
    ```tsx
    interface LoginFormProps {
      onLogin: (data: LoginFormData) => Promise<void>;  // 로그인 처리 함수
    }
    
    interface LoginFormData {
      email: string;
      password: string;
    }
    ```
    
- **기능 요약**
    - 사용자가 이메일과 비밀번호를 입력할 수 있는 폼을 제공합니다.
    - `React Hook Form`을 사용하여 폼의 입력 값을 관리하고 유효성 검증을 처리합니다.
    - `zod`를 사용하여 이메일과 비밀번호에 대한 유효성 검증 로직을 작성합니다.
    - 이메일과 비밀번호가 입력되면 `onLogin` 함수가 호출되어 로그인 처리를 진행합니다.
    - 로그인 성공 시 사용자 정보를 서버에 전달하여, `/home` 페이지로 리다이렉트합니다.
- **스타일링**
    - 이메일 입력 필드와 비밀번호 입력 필드를 세로로 배치하여 직관적인 폼을 만듭니다.
    - 각 입력 필드에 유효성 검사 메시지를 표시하여 직관적인 피드백을 제공합니다.

### **`SocialLoginButton (소셜 로그인 버튼)`**

- **역할**
    - 소셜 계정으로 로그인할 수 있는 버튼을 제공합니다.
    - 각 소셜 로그인 버튼을 클릭하면 해당 소셜 로그인 API로 인증 절차를 진행합니다.
- **Props & Interface**
    
    ```tsx
    interface SocialLoginProps {
      onSocialLogin: (platform: string) => Promise<void>;  // 소셜 로그인 처리 함수
    }
    ```
    
- **기능 요약**
    - 사용자가 소셜 로그인 버튼을 클릭하면, `onSocialLogin`을 호출하여 선택된 플랫폼으로 로그인 절차를 시작합니다.
    - 각 소셜 로그인 버튼은 플랫폼별로 다르게 표시됩니다.
- **스타일링**
    - 각 소셜 로그인 버튼은 플랫폼의 로고로 표시.
    - 버튼은 원형이나 직사각형 모양으로 디자인할 수 있습니다

### **`SignupForm (회원가입 폼)`**

- **역할**
    - 사용자가 이메일, 비밀번호, 닉네임 등을 입력하여 회원가입을 할 수 있는 폼을 제공합니다.
    - 회원가입 후, 온보딩 페이지(`/onboarding`)로 이동합니다.
- **Props & Interface**
    
    ```tsx
    interface SignupFormProps {
      onSubmit: (data: SignupFormData) => Promise<void>; // 폼 제출 시 호출되는 핸들러
    }
    
    interface SignupFormData {
      email: string;
      password: string;
      nickname: string;
    }
    ```
    
- **기능 요약**
    - 사용자가 이메일, 비밀번호, 닉네임을 입력하고 회원가입을 진행할 수 있습니다.
    - `React Hook Form`을 사용하여 폼의 입력 값을 관리하고 유효성 검증을 처리합니다.
    - `zod`를 사용하여 폼의 유효성 검증 로직을 구현합니다.
    - 회원가입 후, `onSubmit` 함수가 호출되어 회원가입 정보를 처리합니다.
- **스타일링**
    - 입력 필드는 기본적인 텍스트 입력 필드로 구성하고, 제출 버튼은 하단에 배치합니다.
    - 입력 필드에는 포커스를 받을 때 강조 효과를 주어 직관적인 디자인을 제공합니다.

### `NicknameCheckButton 컴포넌트`

- **역할**
    - 사용자 입력을 받아 닉네임 중복을 확인하는 버튼 역할을 합니다.
    - 클릭 시 서버로 요청을 보내고, 중복 여부를 상태로 관리하여 부모 컴포넌트에 결과를 전달합니다.
- **Props & Interface**
    
    ```tsx
    interface NicknameCheckButtonProps {
      nickname: string;
      onCheckNickname: (nickname: string) => Promise<boolean>; // 서버에서 닉네임 중복 여부를 확인하는 함수
      onSetNicknameStatus: (isAvailable: boolean, message: string) => void; // 중복 여부 상태를 설정하는 함수
    }
    ```
    
- **기능 요약**
    - 사용자가 닉네임을 입력한 후 "중복 확인" 버튼을 클릭하면, 해당 버튼은 서버로 요청을 보내 닉네임 중복 여부를 확인합니다.
    - 중복 여부에 따라 버튼은 사용자에게 적절한 메시지를 표시합니다. 예를 들어, 중복된 닉네임일 경우 "이미 사용 중인 닉네임입니다."라는 메시지를 표시하고, 사용 가능한 닉네임이라면 "사용 가능한 닉네임입니다."라는 메시지를 표시합니다.
    - 중복 확인 요청이 진행 중일 때는 버튼을 비활성화하여 불필요한 중복 요청을 방지합니다.
- **스타일링**
    - 버튼을 클릭한 후, 요청이 진행 중일 때는 `확인 중...`으로 텍스트를 변경하고, 중복 여부에 따라 각각 다른 메시지가 표시됩니다.
    - 닉네임 입력 필드가 비어 있거나 요청 중일 경우 버튼은 비활성화됩니다.
- **사용 예시**
    
    ```tsx
    <NicknameCheckButton
            nickname={nickname}
            onCheckNickname={checkNicknameAvailability}
            onSetNicknameStatus={handleSetNicknameStatus}
    />
    ```
    

### **`Step1 (건강 정보 입력)`**

- **역할**: 사용자가 건강과 관련된 정보를 입력하는 화면입니다.
- **Props & Interface**
    
    ```tsx
    interface Step1Props {
      onNextStep: () => void;  // 다음 스텝으로 이동하는 함수
      onSaveData: (data: { gender: string; age: number; height: number; weight: number; pregnancy: boolean; birthControl: boolean; smoking: boolean; liverDisease: boolean }) => void;  // Step1에서 입력된 데이터를 저장하는 함수
    }
    ```
    
- **기능 요약**
    - 사용자가 성별, 나이, 신장, 체중, 임신 여부, 피임약 복용 여부, 흡연 여부, 간 관련 질병 유무를 입력합니다.
    - 선택형 (성별, 흡연 여부, 임신 여부, 피임약 복용 여부, 간 관련 질병 유무), 숫자 입력 (나이, 신장, 체중)
    - 데이터를 `onSaveData`를 통해 저장하고, "다음" 버튼을 클릭하여 `onNextStep`으로 넘어갑니다.
- **스타일링**
    - 입력 필드에 대해 각 항목별로 시각적으로 구분하고, 설명 텍스트나 안내를 제공하여 사용자가 쉽게 이해할 수 있도록 합니다.

### **`Step2 (카페인 섭취 정보 입력)`**

- **역할**: 사용자가 카페인 섭취와 관련된 정보를 입력하는 화면입니다.
- **Props & Interface**
    
    ```tsx
    interface Step2Props {
      onNextStep: () => void;  // 다음 스텝으로 이동하는 함수
      onSaveData: (data: { caffeineSensitivity: number; dailyIntake: number; userFavoriteDrinks: string[] }) => void;  // Step2에서 입력된 데이터를 저장하는 함수
    }
    ```
    
- **기능 요약**
    - 슬라이더로 수치를 조정하여 카페인 민감도를 입력합니다.
    - 입력 필드를 통해 사용자가 하루 평균 섭취량을 입력합니다.
    - 여러 카페인 종류(커피, 에너지 음료 등) 중 선택할 수 있는 태그 선택 방식을 제공합니다.
    - `onSaveData`를 통해 데이터를 저장하고, "다음" 버튼을 클릭하여 `onNextStep`으로 넘어갑니다.
- **스타일링**
    - 슬라이더, 숫자 입력 필드, 드롭다운을 사용하여 직관적으로 정보를 입력할 수 있도록 UI를 구성합니다.

### **`Step3 (섭취 및 수면 시간 입력)`**

- **역할**: 사용자가 섭취 시간과 수면 시간에 대한 정보를 입력하는 화면입니다.
- **Props & Interface**
    
    ```tsx
    interface Step3Props {
      onNextStep: () => void;  // 다음 스텝으로 이동하는 함수
      onSaveData: (data: { caffeineIntakeTime: string; sleepStartTime: string; sleepEndTime: string }) => void;  // Step3에서 입력된 데이터를 저장하는 함수
    }
    ```
    
- **기능 요약**
    - 각 항목에 대해 공통 `BottomSheet` 안의  `시간 선택기` (Time Picker)를 사용하여 카페인 섭취 시간, 수면 시작 시간, 수면 종료 시간을 설정합니다.
    - `onSaveData`를 통해 데이터를 저장하고, "다음" 버튼을 클릭하여 `onNextStep`으로 넘어갑니다.
- **스타일링**
    - 시간 선택 필드는 `BottomSheet`를 사용하여 화면 하단에서 시간 선택 UI를 제공합니다.
    - 사용자가 시간을 선택할 때 직관적이고 편리한 UX/UI를 제공해야 합니다.

### **`Step4 (알람 설정 on/off + 온보딩 인터뷰 종료)`**

- **역할**
    - 사용자가 알람 3개를 설정하는 화면입니다.
    - 알림 설정을 마치면 완료 버튼으로 사용자 건강 정보를 제출할 수 있습니다.
- **Props & Interface**
    
    ```tsx
    interface Step4Props {
      healthInfo: {
        gender: string;
        age: number;
        height: number;
        weight: number;
        pregnant: boolean;
        contraceptive: boolean;
        smoker: boolean;
        liverDisease: boolean;
        sleepTime: string;
        wakeTime: string;
      };
      caffeineInfo: {
        sensitivity: number;
        dailyIntake: number;
        userFavoriteDrinks: string[];
        caffeineIntakeTime: string;
      };
      alarmInfo: {
        alarm1: boolean;
        alarm2: boolean;
        alarm3: boolean;
      };
      onSubmitHealthInfo: (data: Step4Props["healthInfo"]) => Promise<void>;  
      onSubmitCaffeineInfo: (data: Step4Props["caffeineInfo"]) => Promise<void>; 
      onSubmitAlarmInfo: (data: Step4Props["alarmInfo"]) => Promise<void>;
      onGoToHome: () => void;
    }
    ```
    
- **기능 요약**
    - 건강 정보, 카페인 정보, 알람 설정 각각을 제출하는 세 개의 함수(`onSubmitHealthInfo`, `onSubmitCaffeineInfo`, `onSubmitAlarmInfo`)가 필요합니다.
    - 알람 on/off 상태를 컴포넌트 내부에서 관리합니다.
    - 세 API 모두 성공해야만 홈(`/home`)으로 이동합니다.
    
    ### **제출 플로우**
    
- **스타일링**
    - 알람을 설정할 수 있는 간단한 토글 스위치 UI를 제공합니다.
    - "완료" 버튼을 통해 사용자가 설정을 완료할 수 있도록 유도합니다.

### **`StepProgress` (온보딩 진행 상태 표시)**

- **역할**
    - 온보딩의 진행 상태를 표시합니다. 현재 진행 중인 스텝과 전체 스텝을 보여줍니다
- **Props & Interface**
    
    ```tsx
    interface StepProgressProps {
      currentStep: number;  // 현재 스텝 번호
      totalSteps: number;   // 전체 스텝 수
    }
    ```
    
- **기능 요약**
    - 현재 진행 중인 스텝과 전체 스텝 수를 시각적으로 보여줍니다.
    - 진행 중인 스텝을 강조하여 사용자에게 현재 위치를 알려줍니다.
- **스타일링**
    - 온보딩 내용 상단에 고정적으로 표시됩니다.
    - 전체 스텝을 나타내는 바와 진행 중인 스텝을 강조하는 효과를 적용합니다.
- **사용 예시**
    
    ```tsx
    <StepProgress currentStep={2} totalSteps={4} />
    ```
    
<br>


## 📌 상태 관리 전략


1. **Local State (React useState)**

- 로그인/회원가입/온보딩 중 **UI 관련 상태**는 각 컴포넌트 내에서 관리
    - 이메일, 비밀번호, 닉네임 입력값
    - 각 스텝별 폼 입력값
    - 날짜/시간 피커 표시 여부
    - 스텝 진행 중 임시 데이터

2. **Global State (Zustand)**

- 온보딩 전체 과정에서 입력한 사용자 데이터를 전역으로 관리
    - 스텝 간 이동해도 데이터 유지
    - 앱 전역에서 필요할 수 있는 사용자 설정 값 관리
- Global Store에는 다음 기능 필요
    - 스텝별로 부분 업데이트 가능 (Partial 업데이트)
    - 온보딩 완료 후 초기화 가능 (Reset 기능)
- 로그인 상태 및 사용자 인증 정보도 글로벌로 관리
    - 로그인 여부 (isLoggedIn)
    - 액세스 토큰 / 리프레시 토큰
    - 사용자 정보 (아이디, 이메일, 닉네임 등)

3. **Server Cache State (TanStack Query)**

- 서버와 통신하는 모든 데이터는 Server Cache 관리
    - 로그인 API 요청 (mutation)
    - 회원가입 API 요청 (mutation)
    - 자동 로그인 체크 API 요청 (query)
    - 건강 정보 저장 API 요청 (mutation)
    - 알람 설정 저장 API 요청 (mutation)

<br>

## 📌 API 연동

- **호출할 백엔드 API 목록**
    - `POST /api/v1/auth/login`: 자체 로그인
    - `POST /api/v1/auth/oauth?type={type}` : 소셜 로그인
    - `POST /api/v1/auth/refresh`: 토큰 재발급
    - `POST /api/v1/auth/logout` : 로그아웃
    - `POST /api/vi/users` : 회원가입
    - `GET /api/v1/users/email?email={email}` : 유저 이메일 중복 조회
    - `POST /api/v1/users/{userId}/health` : 유저 건강 정보 저장
    - `POST /api/v1/users/caffeine` : 유저 카페인 정보 저장
    - `POST /api/v1/users/alarm` : 유저 알림 설정 저장
- **API 호출 처리**
    - axios를 통해 모든 API 요청을 처리합니다.
        - **응답 처리**: 응답이 성공적이면 데이터는 상태로 저장하고, 실패 시 오류 메시지를 사용자에게 표시합니다.
        - **로딩 상태** 관리: 요청이 진행 중일 때 로딩 스피너를 표시합니다.
        - **에러 처리**: API 호출 실패 시, 오류 메시지를 표시하고, 콘솔에 로깅하여 디버깅을 돕습니다.
    - TanStack Query를 사용하여 서버에서 가져온 데이터를 캐싱하고, 중복 호출을 방지합니다.
    - 데이터가 변경되면, **`invalidateQueries`** 을 사용하여 관련 데이터를 새로 고칩니다.