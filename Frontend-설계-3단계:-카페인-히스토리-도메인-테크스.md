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

### `/diary`

- **카페인 다이어리 화면**
- **주요 기능**
    - 달력으로 날짜 단위 카페인 섭취량 시각화
    - 카페인 등록 버튼 → 카페인 기록 입력
    - 해당 날짜 카페인 기록 확인
- **라우팅**
    - `/diary` → 카페인 기록의 우측 버튼 클릭 → `/diary/edit/{intakeId}`
    - `/diary` → 리포트 보기 버튼 클릭 → `/report`
- **데이터 로딩 시점**
    - 페이지 진입 시 전체 카페인 기록 데이터 로딩(`/api/v1/caffeeine-intake?year={year}&month={month}`)
    - 각 날짜 클릭 시 해당 날짜의 카페인 기록 로딩(`/api/v1/caffeine-intake?date={date}`)
- **주요 컴포넌트: `CaffeineCalendar`,  `CaffeineList`,  `AddCaffeineButton`, `CaffeineSelectForm`, `CaffeineDetailForm`, `ReportButton`**

### `diary/edit/{intakeId}`

- **카페인 기록 수정 페이지**
- **주요 기능**
    - 카페인 음료, 날짜, 시간, 함유량 수정
    - 해당 카페인 기록 삭제
- **라우팅**
    - `/diary/edit/{intakeId}` → 뒤로 가기 버튼 클릭 → 수정 x, `/diary`
    - `/diary/edit/{intakeId}` → 수정하기 버튼 클릭 → `/diary`
    - `/diary/edit/{intakeId}` → 삭제하기 클릭 →  `/diary`
- **데이터 로딩 시점**
    - 페이지 진입 시 해당 날짜 카페인 기록 로딩
- **주요 컴포넌트: `CaffeineSelectForm`, `CaffeineDetailForm`, `EditButton`**

### `/report`

- **카페인 리포트 페이지**
- **주요 기능**
    - 드롭다운으로 원하는 리포트 선택
    - 주별, 월별, 연도별 카페인 섭취량 그래프 표시
    - 섭취 통계 요약 표시
- **라우팅**
    - `/report` → 다이어리 보기 버튼 클릭 → `/diary`
- **데이터 로딩 시점**
    - 드롭다운으로 해당 기간 선택시 리포트 정보 로딩
        - 주간(`/api/v1/reports/weekly?year={year}&month={month}&week={week}`)
        - 월간(`/api/v1/reports/montyly?year={year}&month={month}`)
        - 연간(`/api/v1/reports/yearly?year={year}`)
- **주요 컴포넌트:** **`DropdownSelector`**, **`PeriodFilterSelector`**, **`ReportChart`**, **`ReportSummary`**, **`ReportMessage`**, **`DiaryButton`**

<br>

## 📌 컴포넌트 구조

### **`CaffeineCalendar (달력 컴포넌트)`**

- **역할**
    - 날짜별 카페인 섭취량을 시각적으로 표시하는 달력입니다.
    - 사용자가 연도와 월을 선택하고, 그에 맞는 날짜에 섭취한 카페인 양이 색상으로 표시됩니다. 이 컴포넌트는 사용자가 날짜를 선택할 때마다 그 날짜의 카페인 섭취량 정보를 보여주며, 카페인 섭취 상태를 시각적으로 나타내는 기능을 제공합니다.
- **Props & Interface**
    
    ```tsx
    interface CalendarProps {
      year: number;                      // 연도 (필수)
      month: number;                     // 월 (1~12) (필수)
      selectedDate: string;               // 사용자가 선택한 날짜 (필수)
      caffeineData: {                     // 각 날짜에 대한 카페인 섭취량 데이터 (필수)
        [date: string]: number;           // 날짜별 카페인 섭취량
      };
      onDateSelect: (date: string) => void;  // 날짜 선택 시 호출되는 함수 (필수)
      loading: boolean;                   // 데이터 로딩 중 상태 (필수)
    }
    ```
    
- **기능 요약**
    - 연도와 월이 바뀔 때마다 그에 맞는 날짜들을 다시 로딩하여 표시합니다. `year`와 `month`는 외부에서 전달받아 사용자가 다른 연도나 월로 이동할 수 있게 합니다.
    - 사용자가 달력에서 날짜를 클릭하면 해당 날짜가 선택되고 `onDateSelect`가 호출되어 상태가 업데이트됩니다. 이때, 해당 날짜의 카페인 섭취량이 시각적으로 표시됩니다.
    - 각 날짜는 카페인 섭취량에 따라 색상으로 구분됩니다. 섭취량이 많을수록 더 진한 색상으로 표시될 수 있습니다.
    - 데이터 로딩 중일 경우, 로딩 스피너가 표시됩니다. 로딩이 끝난 후, 해당 날짜의 카페인 섭취량을 보여줍니다.
- **스타일링**
    - 달력은 기본적으로 그리드 형식으로 날짜를 표시합니다. 각 셀은 날짜별로 카페인 섭취량에 따른 색상을 가집니다.
        - 날짜 셀은 기본적으로 사각형 모양이며, 선택된 날짜는 더 두드러지게 표시됩니다(배경색 변경).
    - 로딩 중일 경우, 전체 달력 아래에 로딩 스피너가 나타나며, 데이터가 준비되면 달력이 렌더링됩니다.
    - 각 셀은 카페인 섭취량에 따라 색상이 다르게 설정됩니다.(섭취량을 많을수록 더 진하게)
- **사용 예시**
    
    ```tsx
    <Calendar
      year={2025}
      month={4} 
      selectedDate={selectedDate}
      caffeineData={caffeineData}
      onDateSelect={handleDateSelect}
      loading={loading}
    />
    ```
    

### **`CaffeineList (카페인 기록 리스트 컴포넌트)`**

- **역할**
    - 선택된 날짜에 해당하는 카페인 섭취 기록을 리스트 형식으로 표시합니다.
    - 날짜별로 등록된 카페인 섭취 기록을 항목별로 나열하며, 사용자가 해당 날짜에 대한 정보를 확인할 수 있도록 돕습니다.
- **Props & Interface**
    
    ```tsx
    interface CaffeineListProps {
      records: Array<CaffeineRecord>;   // 해당 날짜에 등록된 카페인 기록 목록 (필수)
      isEmpty: boolean;                 // 카페인 기록이 없는 경우 상태 (필수)
      onEdit: (intakeId: string) => void;  // 카페인 기록 수정 페이지로 이동 (필수)
    }
    
    interface CaffeineRecord {
      intakeId: string;                // 카페인 기록 ID (필수)
      drinkName: string;               // 음료 종류 (필수)
      drinkConunt: number;             // 잔 수 (필수)
      caffeineAmount: number;         // 카페인 섭취량  (필수)
      intekeTime: string;              // 섭취 시간 (필수)
    }
    ```
    
- **기능 요약**
    - 선택된 날짜에 등록된 카페인 섭취 기록을 `CaffeineRecordItem` 형식으로 리스트로 표시합니다.
    - 카페인 기록이 없는 경우 `EmptyState` 컴포넌트를 표시합니다.
    - 각 카페인 기록 항목에는 수정 버튼이 있어 사용자가 해당 기록을 수정할 수 있는 페이지로 이동할 수 있습니다.
- **스타일링**
    - 각 카페인 기록은 카드 형태로 표시되어 음료 종류, 카페인 섭취량, 시간 등 주요 정보를 한눈에 볼 수 있도록 구성됩니다.
    - `EmptyState`는 카페인 기록이 없을 때 표시되는 메시지로, 사용자에게 카페인 기록이 비어 있음을 알립니다.
    - 수정 버튼은 각 기록 항목의 우측에 위치하여 사용자에게 바로 수정할 수 있는 기능을 제공합니다.
- **사용 예시**
    
    ```tsx
    <CaffeineList
      records={caffeineRecords}
      isEmpty={isEmpty}
      onEdit={handleEdit}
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
    

### **`ReportButton (리포트 보기 버튼 컴포넌트)`**

- **역할**
    - 사용자가 리포트 화면으로 이동할 수 있도록 돕는 버튼입니다.
- **Props & Interface**
    
    ```tsx
    interface ReportButtonProps {
      onClick: () => void;   // 버튼 클릭 시 리포트 화면으로 이동 (필수)
    }
    ```
    
- **기능 요약**
    - 클릭 시 리포트 화면으로 이동하며, 사용자가 카페인 섭취에 대한 분석 정보를 확인할 수 있게 합니다.
- **스타일링**
    - 버튼은 눈에 띄게 배치되어 리포트 화면으로 이동할 수 있도록 유도합니다.
- **사용 예시**
    
    ```tsx
    <ReportButton
      onClick={handleReport}
    />
    ```
    

### **`EditButton (수정하기 버튼 컴포넌트)`**

- **역할**
    - 사용자가 수정한 카페인 섭취 기록을 서버에 전송하여 갱신할 수 있는 버튼입니다.
    - 버튼 클릭 시, 사용자가 수정한 모든 정보를 서버에 전송하고, 성공적으로 저장되면 수정된 정보가 페이지에 반영됩니다.
- **Props & Interface**
    
    ```tsx
    interface EditButtonProps {
      onSubmit: (data: CaffeineRecord) => void;  // 수정된 카페인 섭취 기록을 제출하는 함수 (필수)
      record: CaffeineRecord;                     // 수정할 카페인 기록 정보 (필수)
    }
    ```
    
- **기능 요약**
    - 사용자가 폼을 통해 수정한 카페인 기록을 **`onSubmit`** 함수를 통해 서버에 전송하여 갱신합니다.
    - 수정된 데이터는 서버에 저장되고, 성공적으로 갱신된 후 페이지 내에 표시되는 데이터가 업데이트됩니다.
- **에러 처리**
    - 카페인 수정 실패 시 수정 실패 메시지 표시

### **`DropdownSelector (리포트 기간 선택 드롭다운 컴포넌트)`**

- **역할**
    - 사용자가 리포트의 기간(주간, 월간, 연간)을 선택할 수 있는 드롭다운 컴포넌트입니다.
    - 기간에 따라 리포트 데이터를 다르게 로딩할 수 있도록 선택된 값을 부모 컴포넌트로 전달합니다.
- **Props & Interface**
    
    ```tsx
    interface PeriodSelectorProps {
      selectedPeriod: PeriodType;                   // 현재 선택된 리포트 옵
      onPeriodChange: (period: PeriodType) => void; // 기간 변경시 호출되는 핸들러
    }
    
    type PeriodType = 'weekly' | 'monthly' | 'yearly';
    ```
    
- **기능 요약**
    - 사용자가 '주간', '월간', '연간' 옵션 중 하나를 선택할 수 있습니다.
    - 선택된 기간 값(`selectedPeriod`)을 부모 컴포넌트로 전달하여, 해당 기간에 맞는 데이터를 불러옵니다.
    - 선택하면 `onPeriodChange` 콜백으로 상위 컴포넌트에 알립니다.
- **스타일링**
    - 기본 드롭다운 스타일을 적용하여, 사용자가 직관적이고 쉽게 선택할 수 있도록 합니다.
    - 선택된 기간은 기본적으로 표시되고, 사용자가 다른 기간을 선택하면 드롭다운 목록이 열려 다른 옵션을 선택할 수 있습니다.
    - 드롭다운의 옵션은 기본적으로 주간, 월간, 연간 순으로 나열됩니다.
    - 드롭다운은 세로로 정렬해서 표시됩니다.

### **`PeriodFilterSelector (세부 기간 선택 드롭다운 컴포넌트)`**

- **역할**
    - 선택한 리포트 종류(`weekly`, `monthly`, `yearly`)에 따라 세부 기간(연/월/주)을 선택할 수 있게 합니다.
- **Props & Interface**
    
    ```tsx
    interface PeriodFilterSelectorProps {
      period: PeriodType;                          // 선택된 리포트 기간 종류
      selectedYear: string;                        // 선택된 연도
      selectedMonth?: string;                      // 선택된 월 (optional)
      selectedWeek?: string;                       // 선택된 주차 (optional)
      onYearChange: (year: string) => void;         // 연도 변경 핸들러
      onMonthChange?: (month: string) => void;      // 월 변경 핸들러
      onWeekChange?: (week: string) => void;        // 주차 변경 핸들러
      onFilterChange: (year: string, month?: string, week?: string) => void;  // 기간 선택 후 리포트 불러오는 콜백
    }
    ```
    
- **기능 요약**
    - `period`에 따라 보여줄 드롭다운 개수가 다름
        - `weekly` → 연도 + 월 + 주 드롭다운
        - `monthly` → 연도 + 월 드롭다운
        - `yearly` → 연도 드롭다운만
    - 각각 선택 시 해당 변경 핸들러 호출합니다.
    - `filters`를 인자로 받아서 → 리포트 데이터를 새로 가져오게 합니다.
    - **`onFilterChange`** 는 ****사용자가 기간을 고르면 리포트가 호출되는 콜백 함수입니다.
- **스타일링**
    - 드롭다운은 세로로 정렬해서 표시됩니다.
    - period에 따라 필요한 드롭다운만 활성화해서 보여줍니다.
- **사용 예시**
    
    ```tsx
    <PeriodFilterSelector
      period="weekly"
      selectedYear="2025"
      selectedMonth="1"
      selectedWeek="2주차"
      onYearChange={handleYearChange}
      onMonthChange={handleMonthChange}
      onWeekChange={handleWeekChange}
      onFilterChange={(year, month, week) => fetchReportData(year, month, week)}
    />
    ```
    

### **`ReportChart (기간별 섭취 그래프 컴포넌트)`**

- **역할**
    - 선택한 기간(주간/월간/연간)에 맞는 카페인 섭취량을 막대그래프 형태로 시각화합니다.
    - 날짜별 섭취량을 쉽게 비교하고 섭취 패턴을 직관적으로 확인할 수 있도록 도와줍니다.
- **Props & Interface**
    
    ```tsx
    interface ReportChartProps {
      period: PeriodType;                           // 선택된 리포트 기간 종류 
      intakeData: Array<IntakeDataPoint>;            // 기간별 섭취 데이터
    }
    
    interface IntakeDataPoint {
      date: string;         // 기간
      caffeineMg: number;   // 섭취한 카페인 양
    }
    ```
    
- **기능 요약**
    - `period`에 따라 x축 레이블(일자/월/년) 자동 변경합니다.
    - `intakeData` 배열을 기반으로 Bar Chart를 렌더링합니다.
- **스타일링**
    - 한눈에 비교할 수 있는 간결한 디자인의 막대 그래프로 디자인합니다.
    - x축과 y축 눈금은 깔끔하게 정리하고, 터치/호버 시 섭취량을 툴팁으로 표시.
    - 데이터가 없는 경우 표시하지 않습니다.
- **사용 예시**
    
    ```tsx
    <ReportChart period="weekly" intakeData={weeklyData} />;
    ```
    

### **`ReportSummary (리포트 요약 영역 컴포넌트)`**

- **역할**
    - 선택한 기간 동안의 카페인 섭취 통계를 요약해서 보여줍니다.
    - 주간 리포트의 경우 초과일수를 추가로 표시해 사용자에게 경각심을 줍니다.
- **Props & Interface**
    
    ```tsx
    interface ReportSummaryProps {
      period: PeriodType;                   // 선택된 리포트 기간 종류 
      averageCaffeine: number;               // 기간 동안의 평균 카페인 섭취량 
      dailyLimit: number;                    // 하루 권장 카페인 섭취량 
      overLimitDays?: number;                // 권장 섭취량 초과한 일수 (주간만 해당
    }
    ```
    
- **기능 요약**
    - 기간별 평균 카페인 섭취량을 표시합니다.
    - 주간 리포트의 경우, 권장 섭취량 초과일(overLimitDays)도 함께 표시합니다.
- **스타일링**
    - 주요 수치(평균 섭취량, 권장량 대비 비율 등)는 강조합니다.
    - 주간 리포트 초과일(overLimitDays)은 경고 색으로 표시 가능합니다.
    - 전체 레이아웃은 간결하고 한눈에 정보가 들어오도록 구성합니다.
- **사용 예시**
    
    ```tsx
    return (
      <ReportSummaryperiod="weekly"
        caffeineAvg={280}
        overLimitDays={2}
      />
    );
    ```
    

### **`ReportMessage (리포트 결과 메시지 영역 컴포넌트)`**

- **역할**
    - 카페인 리포트에 대한 최종 메시지를 출력하여 사용자가 자신의 카페인 섭취 상태를 이해할 수 있도록 돕습니다.
    - 카페인 섭취 패턴에 대한 긍정적인 또는 경고적인 메시지를 보여줍니다.
- **Props & Interface**
    
    ```tsx
    interface ReportMessageProps {
      statusMessage: string;     // 리포트에 대한 상태 메시지 
      period: PeriodType;        // 선택된 리포트 기간 종류 
    }
    ```
    
- **기능 요약**
    - 카페인 섭취 패턴에 대한 텍스트 메시지를 표시합니다.
    - 메시지 스타일은 섭취량이 적절한 경우와 초과한 경우에 따라 달라지며, 긍정적인 피드백과 경고 메시지를 사용자에게 제공할 수 있습니다.
- **스타일링**
    - 각 리포트 기간에 맞는 메시지가 적절하게 표시됩니다.
    - 전체 메시지 영역은 왼쪽 정렬로 표시하여 사용자가 쉽게 볼 수 있도록 합니다.
- **사용 예시**
    
    ```tsx
    <**ReportSummary** 
    	statusMessage="이번 주 평균 섭취량은 권장량의 70% 수준입니다. 좋은 섭취 패턴을 유지하고 있어요!"
        period="weekly"
      />
    );
    ```
    

### **`DiaryButton (다이어리 보기 버튼 컴포넌트)`**

- **역할**
    - 리포트 페이지에서 다이어리 페이지로 이동하는 버튼을 제공합니다.
    - 사용자가 카페인 섭취 기록을 확인하려면 이 버튼을 통해 다이어리 페이지로 이동할 수 있습니다.
- **Props & Interface**
    
    ```tsx
    interface DiaryButtonProps {
      onClick: () => void;  // 다이어리 페이지로 이동하는 클릭 핸들러 (필수)
    }
    ```
    
- **기능 요약**
    - 다이어리 보기 버튼을 클릭하면, 사용자는 다이어리 페이지로 이동합니다.
    - 버튼은 `onClick` 이벤트를 통해 다이어리 페이지로 이동하는 역할을 합니다.
- **스타일링**
    - 버튼은 화면 하단 또는 리포트 영역 하단에 배치하여, 사용자가 쉽게 클릭할 수 있도록 합니다.
    - 버튼은 직관적으로 클릭할 수 있도록 `다이어리 보기`라는 텍스트를 표시합니다.
    - 버튼 디자인은 다른 페이지 이동 버튼과 일관되게 유지하며, 적당한 크기와 색상을 사용합니다.
- **사용 예시**
    
    ```tsx
    <DiaryButton onClick={() => navigate('/diary')} />
    ```
    
<br>

## 📌 상태 관리 전략

1. **Local State (React useState)**
    - 날짜 선택은 각 컴포넌트 내에서 관리
    - 카페인 기록 수정은 해당 컴포넌트에서 관리
    - 새 카페인 기록 추가는 폼 컴포넌트 내에서 관리
    - 그래프 데이터는 리포트 관련 컴포넌트 내에서 관리
2. **Global State (Zustand)**
    - **`selectedPeriod`**: 리포트 기간은 앱 전반적으로 필요한 상태이므로 글로벌로 관리
3. **Server Cache State (TanStack Query)**
    - 서버에서 카페인 기록을 가져오는 작업은 서버 캐시로 관리
    - 리포트 데이터는 서버에서 가져오는 데이터이므로 서버 캐시로 관리

<br>

## 📌 API 연동


- **호출할 백엔드 API 목록**
    - `GET /api/v1/caffeine-intake?year={year}&month={month}` : 카페인 다이어리 달력 조회
    - `GET /api/v1/caffeine-intake?date={date}` : 카페인 다이어리 일별 조회
    - `POST /api/v1/caffeine-intake` : 카페인 음료 섭취 등록
    - `PATCH /api/v1/caffeine-intake/{intakeId}` : 카페인 음료 섭취 수정
    - `DELETE /api/v1/caffeine-intake/{intakeId}` : 카페인 음료 섭취 삭제
    - `GET /api/v1/reports/weekly?year={year}&month={month}&week={week}` : 주간 섭취 리포트 조회
    - `GET /api/v1/reports/montyly?year={year}&month={month}` : 월간 섭취 리포트 조회
    - `GET /api/v1/reports/yearly?year={year}` : 연간 섭취 리포트 조회
- **API 호출 처리**
    - axios를 통해 모든 API 요청을 처리합니다.
        - **응답 처리**: 응답이 성공적이면 데이터는 상태로 저장하고, 실패 시 오류 메시지를 사용자에게 표시합니다.
        - **로딩 상태** 관리: 요청이 진행 중일 때 로딩 스피너를 표시합니다.
        - **에러 처리**: API 호출 실패 시, 오류 메시지를 표시하고, 콘솔에 로깅하여 디버깅을 돕습니다.
    - TanStack Query를 사용하여 서버에서 가져온 데이터를 캐싱하고, 중복 호출을 방지합니다.
    - 데이터가 변경되면, **`invalidateQueries`** 을 사용하여 관련 데이터를 새로 고칩니다.