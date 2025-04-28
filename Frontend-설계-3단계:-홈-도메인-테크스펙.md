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

## 📌 페이지 구조

---

### **`/home`**

- **홈 화면 페이지**
- **주요 기능**
    - 일일 섭취량/잔존량 시각화
    - 카페인 등록 버튼 → 카페인 기록 입력
    - 수면 피드백 제출
- **라우팅**
    - `/home` → 추천 커피챗 카드 클릭 → `/coffeechat/{coffeechatId}`
- **데이터 로딩 시점:** 홈 화면 진입시 데이터 로딩
- **주요 컴포넌트: `HeroBanner`, `DailyCaffeineIntakeGraph`, `DailyCaffeineIntakeGraph` , `AddCaffeineButton`, `CaffeineSelectForm`, `CaffeineDetailForm`**

<br>

## 📌 컴포넌트 구조

### **`HeroBanner 컴포넌트`**

- **역할**
    - 여러 개의 이미지와 텍스트를 슬라이드 형태로 자동 롤링하며 표시합니다.
    - 사용자는 슬라이드가 자동으로 전환되는 것 외에도 직접 슬라이드를 넘길 수 있습니다.
    - 슬라이드는 3초마다 자동으로 전환됩니다.
- **Props & Interface**
    
    ```tsx
    interface HeroBannerProps {
      slides: Array<{
        imageUrl: string;  // 슬라이드 이미지 URL
        text: string;      // 슬라이드에 표시할 텍스트
      }>;
      autoSlideInterval?: number;  // 자동 슬라이드 전환 간격 (기본값: 3000ms)
    }
    ```
    
- **기능 요약**
    - 기본적으로 3초마다 슬라이드가 자동으로 전환됩니다. 사용자는 설정된 `autoSlideInterval`에 따라 슬라이드를 자동으로 넘깁니다.
    - 좌측/우측 버튼을 통해 사용자가 슬라이드를 수동으로 넘길 수 있습니다.
    - 각 슬라이드는 이미지와 텍스트로 구성됩니다.
- **스타일링**
    - 화면 크기에 맞게 이미지와 텍스트가 배치되며, 텍스트는 이미지 위에 겹쳐서 표시될 수 있습니다.
    - 부드러운 애니메이션을 적용하여 슬라이드가 자연스럽게 전환되도록 합니다.
    - 슬라이드 개수에 따라 배너 인디케이터가 표시되 직관적인 디자인으로 사용자가 쉽게 인식할 수 있습니다.
- **사용 예시**
    
    ```tsx
    <HeroBanner
      slides={[
        { imageUrl: "image1.jpg", text: "슬라이드 1 텍스트" },
        { imageUrl: "image2.jpg", text: "슬라이드 2 텍스트" },
        { imageUrl: "image3.jpg", text: "슬라이드 3 텍스트" }
      ]}
    />
    ```
    

### **`DailyCaffeineIntakeGraph 컴포넌트`**

- **역할**
    - 사용자의 일일 카페인 섭취량을 원형 그래프로 시각화하여 표시합니다.
    - `dailyCaffeineIntakeMg` 값과 `dailyCaffeineLimit` 값을 바탕으로 섭취된 카페인과 남은 카페인 양을 한눈에 보기 쉽게 보여줍니다.
    - 그래프 상에서 섭취된 카페인의 비율을 직관적으로 표현합니다.
- **Props & Interface**
    
    ```tsx
    interface DailyCaffeineIntakeGraphProps {
      dailyCaffeineIntakeMg: number;  // 오늘의 카페인 섭취량 
      dailyCaffeineLimit: number;     // 오늘의 카페인 권장량 
      intakeGuide: string;            // 카페인 섭취 가이드 텍스트
      nickname: string;               // 사용자 닉네임
    }
    ```
    
- **기능 요약**
    - `dailyCaffeineIntakeMg`와 `dailyCaffeineLimit`을 기반으로 원형 그래프를 그립니다.
    - 그래프의 색상은 섭취된 카페인 비율에 따라 달라지며, `intakeGuide`는 그래프 아래에 표시되어 사용자가 카페인 섭취를 조절할 수 있도록 도와줍니다.
    - 섭취량이 100%에 도달하거나 초과하면 색상이 변하여 사용자에게 경고를 줍니다.
- **스타일링**
    - 카페인 섭취 비율을 나타내는 원형 그래프는 동적으로 색상 변화를 줍니다.
    - 그래프 아래에 `intakeGuide`가 표시되어 카페인 섭취 관련 안내 문구를 전달합니다.
    - 섭취량이 권장량을 초과하면 그래프의 색상이 빨간색으로 변하여 사용자에게 경고를 제공합니다.
- **사용 예시**
    
    ```tsx
    <DailyCaffeineIntakeGraph
      dailyCaffeineIntakeMg={dailyCaffeineData.dailyCaffeineIntakeMg}
      dailyCaffeineLimit={dailyCaffeineData.dailyCaffeineLimit}
      intakeGuide={dailyCaffeineData.intakeGuide}
      nickname={dailyCaffeineData.nickname}
    />
    ```
    

### **`DailyCaffeineRemainingGraph 컴포넌트`**

- **역할**
    - 사용자의 일일 카페인 잔존량을 막대 그래프로 시각화하여 표시합니다.
    - 사용자가 시간별로 잔존하는 카페인 양을 확인할 수 있도록 도와줍니다.
    - `caffeineByHour` 배열을 바탕으로 시간대별 카페인 섭취량과 잔존량을 막대 그래프로 표시합니다.
- **Props & Interface**
    
    ```tsx
    interface DailyCaffeineRemainingGraphProps {
      caffeineByHour: Array<{
        time: string;       
        caffeineMg: number; // 해당 시간대에 섭취한 카페인 양
      }>;
      dailyCaffeineLimit: number; // 오늘의 카페인 권장량
    }
    ```
    
- **기능 요약**
    - `caffeineByHour` 배열을 통해 각 시간대별 섭취한 카페인 양을 표시합니다.
    - 각 막대는 해당 시간대에 섭취된 카페인 양을 나타내며, 섭취된 카페인이 `dailyCaffeineLimit`을 초과하는 경우 색상을 변화시킬 수 있습니다.
    - 사용자에게 각 시간대별로 카페인 잔존량을 시각적으로 제공하며, 이를 통해 섭취 계획을 조정할 수 있습니다.
- **스타일링**
    - 각 시간대별 카페인 섭취량을 막대 형태로 표시합니다. 수면 시간 영역을 다른 색깔로 표시하여 대비를 줍니다.
    - 막대 아래에 시간대 레이블을 표시하여 어떤 시간에 카페인이 섭취되었는지 쉽게 확인할 수 있습니다.
- **사용 예시**
    
    ```tsx
    <**DailyCaffeineRemainingGraph** 
    	DailyCaffeineRemainingBarGraphcaffeineByHour={caffeineData.caffeineByHour}
      dailyCaffeineLimit={caffeineData.dailyCaffeineLimit}
    />
    ```
    

### **`AddCaffeineButton (카페인 등록 버튼 컴포넌트)`**

- **역할**
    - 카페인 기록을 추가할 수 있는 버튼으로, 클릭 시 카페인 등록을 위한 바텀시트를 화면에 슬라이드업 방식으로 표시합니다.
- **Props & Interface**
    
    ```tsx
    interface AddCaffeineButtonProps {
      onClick: () => void;   // 버튼 클릭 시 바텀시트 열기 (필수)
      disabled: boolean;     // 버튼 비활성화 상태 (필수)
    }
    ```
    
- **기능 요약**
    - 카페인 등록 버튼 클릭 시, 바텀시트가 화면 하단에서 슬라이드업하며 표시됩니다.
    - 바텀시트 안에는 카페인 섭취 기록을 입력할 수 있는 폼이 표시되며, 사용자가 음료 종류, 섭취량, 잔 수 등을 입력할 수 있습니다.
    - `onClick` 함수가 호출되며, 해당 함수에서 바텀시트를 열고 카페인 입력 폼을 표시합니다.
- **스타일링**
    - 화면 하단에 고정되어 있으며, 클릭하면 카페인 등록을 위한 바텀시트가 부드럽게 열립니다.
    - 바텀시트는 기본적으로 드래그 가능한 형태로 디자인할 수 있습니다.
- **사용 예시**
    
    ```tsx
    <AddCaffeineButton
      onClick={handleOpenBottomSheet}
      disabled={isButtonDisabled}
    />
    ```
    

### **`CaffeineSelectForm (카페인 음료 선택 폼 컴포넌트)`**

```tsx
<CaffeineAddForm onSubmit={handleAddCaffeineRecord} />
```

- **역할**
    - 공통 `BottomSheet` 안에 표시되는 사용자가 카페인 음료를 선택하거나 검색하여 선택할 수 있는 폼을 제공합니다. 이 폼은 음료 리스트에서 음료를 선택하고, 선택된 음료에 대한 정보 (브랜드, 종류, 사이즈, 카페인 함량 등)를 표시합니다.
    - 선택한 음료에 대한 최근 섭취 기록도 함께 표시하여 사용자가 바로 확인할 수 있게 합니다.
- **Props & Interface**
    
    ```tsx
    interface CaffeineSelectFormProps {
      onSelectDrink: (drink: Drink) => void;    // 선택된 음료를 전달하는 함수 (필수)
      drinkList: Drink[];                        // 음료 리스트 (필수)
      recentRecord?: CaffeineRecord;             // 최근 카페인 섭취 기록 (선택 사항)
    }
    
    interface Drink {
      id: string;                               // 음료 고유 ID
      drinkName: string;                        // 음료 이름
      cafesName: string;                        // 브랜드 이름
      size: string;                             // 사이즈 
      caffeineAmount: number;                   // 카페인 함량
    }
    
    interface CaffeineRecord {
      drinkId: string;                          // 음료 ID
      intakeTime: string;                       // 섭취 시간 (필수)
    }
    ```
    
- **기능 요약**
    - 사용자가 음료를 선택하거나 검색할 수 있도록 제공합니다.
        - 음료 이름, 브랜드, 사이즈, 카페인 함량 등의 정보가 표시됩니다.
        - 최근 섭취한 음료가 있으면, 해당 음료의 섭취 기록이 함께 표시됩니다 ("어제", "지난주" 등의 레이블 표시).
    - 사용자가 음료를 선택하면, 해당 음료의 정보를 상위 컴포넌트로 전달합니다 (`onSelectDrink`).
- **스타일링**
    - 음료 리스트는 리스트 형식으로 표시됩니다.
    - 각 음료 항목은 카페인 함량, 브랜드명, 음료 종류를 한눈에 확인할 수 있도록 설계됩니다.
    - 최근 섭취 기록이 있으면, 해당 음료 정보 옆에 표시하여 사용자가 확인할 수 있도록 합니다.
- **사용 예시**
    
    ```tsx
    <CaffeineSelectForm
      onSelectDrink={(drink: Drink) => {
        // 음료 선택 후 처리
      }}
      drinkList={availableDrinks}  // availableDrinks는 음료 리스트 배열
      recentRecord={lastCaffeineRecord} 
    />
    ```
    

### **`CaffeineDetailForm (카페인 상세 등록 폼 컴포넌트)`**

- **역할**
    - 음료를 선택한 후, 해당 음료에 대한 자세한 정보를 입력할 수 있는 폼을 제공합니다.
    - 해당 폼은 공통 `BottomSheet` 안에 표시됩니다.
    - 사용자는 음료에 대한 잔 수, 카페인 섭취량, 섭취 시간을 입력할 수 있습니다.
- **Props & Interface**
    
    ```tsx
    interface CaffeineDetailFormProps {
    	onSubmit: (data: CaffeineRecord) => void;  // 카페인 섭취 기록 제출 함수 (필수)
      drink: Drink;                              // 선택된 음료 정보 (필수)
    }
    
    interface CaffeineRecord {
      drinkId: string;          // 음료 ID (필수)
      drinkCount: number;       // 잔 수 (필수)
      caffeineAmount: number;   // 카페인 섭취량 (필수)
      intakeTime: string;       // 섭취 시간 (필수)
    }
    
    interface Drink {
      id: string;              // 음료 고유 ID
      drinkName: string;       // 음료 이름
      cafesName: string;       // 브랜드 이름
      sizeOptions: string[];   // 가능한 사이즈 리스트 (예: ['Tall', 'Grande', 'Venti'])
      caffeineAmount: number;  // 카페인 함량 (mg)
    }
    ```
    
- **기능 요약**
    - 사용자가 해당 음료에 대해 섭취한 잔수를 입력할 수 있습니다.
    - 선택한 음료의 카페인 함량을 바탕으로 잔수당 카페인 섭취량을 입력할 수 있습니다.
    - 사용자는 카페인을 섭취한 시간을 지정할 수 있습니다.(기본값: 현재 시각) → 시간 선택 모달이 표시
    - **`onSubmit`**: 입력한 카페인 섭취 정보를 상위 컴포넌트로 전달합니다.
- **스타일링**
    - 각 입력 필드는 명확히 구분되어 있고, 사용자에게 유도되는 레이아웃을 제공합니다.
    - 사이즈 선택과 잔 수, 카페인 섭취량, 섭취 시간 입력 필드가 직관적으로 배치됩니다.
    - 시간 선택할 수 있는 아이콘은 왼쪽 아래 작게 표시됩니다.
- **에러 처리**
    - 카페인 등록 실패 시 등록 실패 메시지 표시
- **사용 예시**
    
    ```tsx
    <CaffeineDetailForm
      onSubmit={(data: CaffeineRecord) => {
        // 카페인 섭취 기록 제출 처리
      }}
      drink={selectedDrink}  // 선택된 음료 정보
    />
    ```
    
<br>

## 📌 **상태 관리 전략**


1. **Local State (React useState)**
    - 히어로 배너의 슬라이드 상태 관리
    - 카페인 섭취량 데이터와 잔존량을 시각화하기 위한 데이터 관리
2. **Global State (Zustand)**
    - 사용자의 닉네임 정보를 글로벌 상태에서 관리
    - 사용자의 카페인 권장량은 전역 상태에서 관리
3. **Server Cache State (TanStack Query)**
    - 일일 카페인 섭취량 데이터 캐싱
    - 일일 카페인 잔존량 데이터 캐싱


<br>

## 📌 API 연동

- **호출할 백엔드 API 목록**
    - `GET /api/v1/reports/daily`: 일일 섭취 현황 조회
    - `POST /api/v1/caffeine-intake`: 카페인 음료 섭취 등록
- **API 호출 처리**
    - axios를 통해 모든 API 요청을 처리합니다.
        - **응답 처리**: 응답이 성공적이면 데이터는 상태로 저장하고, 실패 시 오류 메시지를 사용자에게 표시합니다.
        - **로딩 상태** 관리: 요청이 진행 중일 때 로딩 스피너를 표시합니다.
        - **에러 처리**: API 호출 실패 시, 오류 메시지를 표시하고, 콘솔에 로깅하여 디버깅을 돕습니다.
    - TanStack Query를 사용하여 서버에서 가져온 데이터를 캐싱하고, 중복 호출을 방지합니다.
    - 데이터가 변경되면, **`invalidateQueries`** 을 사용하여 관련 데이터를 새로 고칩니다.