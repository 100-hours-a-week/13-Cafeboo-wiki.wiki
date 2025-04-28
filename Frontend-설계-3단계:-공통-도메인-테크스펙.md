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

## 📌 컴포넌트 구조

### **`Header (헤더)`**

- **역할**
    - 페이지 상단에 고정된 헤더를 생성합니다.
    - 헤더에는 로고 이미지와 햄버거 메뉴 아이콘이 포함됩니다.
    - 로그인/회원가입을 제외한 모든 화면에 표시됩니다
- **Props & Interface**
    
    ```tsx
    interface HeaderProps {
      mode: 'logo' | 'title';   // 'logo' = 로고 화면, 'title' = 제목 화면
      title?: string;           // 제목 (mode가 'title'일 때만 표시)
      onBackClick?: () => void; // 뒤로 가기 버튼 눌렀을 때 (mode가 'title'일 때만 필요)
      onMenuClick: () => void;  // GNB 햄버거 메뉴 눌렀을 때 (항상 필요)
    }
    ```
    
- **기능 요약**
    - **왼쪽**: 로고 이미지 (mode가 `'logo'`일 때만 표시)
    - **오른쪽**: 햄버거 메뉴 아이콘
    - **햄버거 메뉴 클릭 시**: GNB(Global Navigation Bar) 메뉴 열기
- **스타일링**
    - 고정 높이로 설정, 양쪽 패딩 적용
    - 로고 좌측 정렬, 햄버거 메뉴 우측 정렬
    - `mode`가 `'title'`일 때, 제목과 뒤로 가기 버튼이 표시되며, 뒤로 가기 버튼은 `onBackClick`이 제공되면 활성화됩니다.

### **`GNBMenu (글로벌 네비게이션 메뉴)`**

- **역할**
    - 햄버거 버튼 클릭 시 열리는 글로벌 네비게이션 메뉴
    - 메뉴 항목으로 홈, 카페인 히스토리, 커피챗, 챌린지, 마이 페이지 등으로 이동 가능
- **Props & Interface**
    
    ```tsx
    interface GNBMenuProps {
      isOpen: boolean;     // 메뉴 열림 여부
      onClose: () => void; // 메뉴 닫기 핸들러
      items: Array<{
        label: string;      // 메뉴 항목 이름
        href: string;       // 메뉴 항목 링크
      }>;
    }
    ```
    
- **기능 요약**
    - **`isOpen`**: 메뉴의 열림 여부를 나타냅니다.
    - **`onClose`**: 메뉴를 닫는 핸들러를 처리합니다.
    - 메뉴 항목 클릭 시 해당 링크로 이동할 수 있습니다.
- **스타일링**
    - 고정된 위치에서 화면의 오른쪽에 나타나도록 설정합니다.
    - 슬라이드 애니메이션 적용 (메뉴 열릴 때 오른쪽에서 슬라이드 인, 닫힐 때 오른쪽으로 슬라이드 아웃)
    - 메뉴 항목은 세로로 나열되며, 닫기 버튼은 메뉴 상단에 배치합니다.

### **`LoadingSpinner (로딩 스피너)`**

- **역할**
    - 데이터를 로드 중일 때 사용자에게 로딩 상태를 표시하는 스피너입니다.
    - 로딩 중일 때 화면을 덮는 형태로 사용될 수 있습니다.
- **Props & Interface**
    
    ```tsx
    interface LoadingSpinnerProps {
      fullScreen?: boolean;   // 전체 화면으로 로딩 스피너 표시 여부 
      size?: 'small' | 'medium' | 'large'; // 스피너의 크기
    }
    ```
    
- **기능 요약**
    - **`fullScreen`**: `true`일 경우 화면 전체를 차지하는 로딩 스피너를 표시합니다. 기본값은 `true`이며, `false`일 경우 로딩 스피너는 화면의 중앙에 표시됩니다.
    - **`size`**: 로딩 스피너의 크기를 설정할 수 있습니다. 선택 가능한 값은 `'small'`, `'medium'`, `'large'`이며, 기본값은 `'medium'`입니다. 크기에 따라 스피너의 크기가 달라집니다.
- **스타일링**
    - 로딩 스피너의 크기와 스타일을 설정할 때, `size` prop에 따라 동적으로 크기를 변경됩니다.
    - 크기 설정에 따라 스피너의 크기를 다르게 지정하고, 로딩 스피너는 화면 중앙에 배치합니다.

### **`AlertModal (알림창)`**

- **역할**
    - 경고, 확인, 취소 등 사용자 응답을 아야 할 때 사용됩니다.
    - 중요한 알림이나 선택을 요구하는 상황에서 사용자에게 표시됩니다.
- **Props & Interface**
    
    ```tsx
    interface AlertModalProps {
      isOpen: boolean;            // 모달창 열림 여부
      title?: string;             // 모달 제목 (선택 사항)
      message: string;            // 모달 내용 (필수)
      onClose: () => void;        // 모달 닫기 핸들러 (필수)
      onConfirm?: () => void;     // 확인 버튼 클릭 시 실행될 함수 (선택 사항)
      onCancel?: () => void;      // 취소 버튼 클릭 시 실행될 함수 (선택 사항)
      confirmText?: string;       // 확인 버튼 텍스트 (선택 사항)
      cancelText?: string;        // 취소 버튼 텍스트 (선택 사항)
      showCancelButton?: boolean; // 취소 버튼 표시 여부 (선택 사항)
    }
    ```
    
- **기능 요약**
    - 확인과 취소 버튼을 제공할 수 있으며, 버튼이 필요 없는 경우 확인 버튼만 있을 수 있습니다.
    - 닫기 버튼이나 외부 클릭 시 모달이 닫힙니다.
- **스타일링**
    - 중앙 정렬: 모달은 화면의 중앙에 위치합니다.
    - 다크 오버레이: 배경을 어둡게 하여 모달에 집중할 수 있도록 만듭니다.
    - 버튼 하단 정렬: 확인 및 취소 버튼은 모달 하단에 배치됩니다.
- **사용 예시**
    
    ```tsx
    <AlertModal
      isOpen={isModalOpen}
      title="삭제 알림"
      content={<p>정말로 삭제하시겠습니까?</p>}
      onClose={() => setModalOpen(false)}
      onConfirm={() => handleConfirm()}
      onCancel={() => handleCancel()}
      confirmText="확인"
      cancelText="취소"
      showCancelButton={true}  // 취소 버튼도 추가
    />
    ```
    

### **`EmptyState (엠티 스테이트)`**

- **역할**
    - 데이터가 없을 때 사용자에게 빈 화면 안내를 제공하는 컴포넌트입니다.
    - 예를 들어, **"기록이 없습니다"**, **"아직 생성된 항목이 없습니다"** 같은 메시지를 표시할 때 사용됩니다.
- **Props & Interface**
    
    ```tsx
    interface EmptyStateProps {
      title: string;                         // 비어있을 때 보여줄 제목 (필수)
      description?: string;                  // 추가 설명 텍스트 (선택 사항)
      icon?: React.ReactNode;                // 아이콘 (선택 사항)
    }
    ```
    
- **기능 요약**
    - 제목과 설명 텍스트, 아이콘을 포함하여, 사용자가 비어 있는 상태를 이해할 수 있도록 도와줍니다.
    - 텍스트와 아이콘은 수직으로 정렬되어 중앙에 배치됩니다.
- **스타일링**
    - 아이콘과 텍스트는 수직으로 정렬됩니다.
    - 충분한 여백을 제공하여 사용자가 비어 있는 상태를 잘 인지할 수 있도록 돕습니다.
- **사용 예시**
    
    ```tsx
    <EmptyState
      title="기록이 없습니다"
      description="카페인 섭취 기록을 추가해보세요."
      icon={<SomeIcon />}
    />
    ```
    

### **`BottomSheet (바텀시트)`**

- **역할**
    - 사용자가 시간, 날짜, 또는 기타 입력을 선택할 수 있도록 화면 하단에서 슬라이드업 방식으로 표시되는 패널입니다.
    - 주로 시간 선택, 날짜 선택 등 다양한 입력을 받는 데 사용됩니다.
    - 왼쪽 상단에는 `취소` 버튼, 오른쪽 상단에는 `저장` 버튼을 제공하여 바텀시트를 관리할 수 있습니다.
- **Props & Interface**
    
    ```tsx
    interface BottomSheetProps {
      isOpen: boolean;               // 바텀시트 열림 여부 (필수)
      title?: string;                // 바텀시트 제목 (선택 사항)
      children: React.ReactNode;     // 바텀시트 안쪽 내용 (필수)
      onClose: () => void;           // 바텀시트 닫기 핸들러 (필수)
      onSave: () => void;            // 바텀시트 저장 핸들러 (필수)
    }
    ```
    
- **기능 요약**
    - 바텀시트는 슬라이드업 방식으로 화면 하단에서 부드럽게 올라옵니다.
    - 닫기 핸들러를 통해 사용자가 바텀시트를 닫을 수 있습니다.
    - 외부 클릭 시에도 바텀시트가 닫히도록 처리할 수 있습니다.
    - 내부에는 시간 선택기, 날짜 선택기와 같은 컴포넌트를 배치할 수 있습니다.
    - `취소` 버튼은 바텀시트를 닫고 입력한 값을 초기화할 수 있도록 합니다.
    - `저장` 버튼은 사용자가 입력한 값을 저장하고 바텀시트를 닫습니다.
- **스타일링**
    - 둥글게 마감 처리되어 매끄러운 형태로 나타납니다.
    - 드래그 가능 옵션을 추가하여 사용자가 바텀시트를 직접 드래그해 열고 닫을 수 있도록 할 수 있습니다.
    - 배경색은 기본적으로 어두운 오버레이로 설정되어 사용자에게 강조된 느낌을 줍니다.
    - 왼쪽 상단에 `취소` 버튼을 배치하여 바텀시트를 닫을 수 있도록 합니다.
    - 오른쪽 상단에 `저장` 버튼을 배치하여 사용자가 입력한 값을 저장할 수 있습니다.
- **사용 예시**
    
    ```tsx
    <BottomSheet 
      isOpen={isBottomSheetOpen} 
      onClose={handleCloseBottomSheet} 
      onSave={handleSaveInput}
    >
      <div>
        <h3>날짜 선택</h3>
        <DatePicker />
      </div>
    </BottomSheet>
    ```
    
<br>

## 📌 **상태 관리 전략**


1. **Local State (React useState)**
    - **`Header`**: 헤더 모드
    - **`GNBMenu`**: 메뉴 열림 여부
    - **`LoadingSpinner`**: 로딩 상태
    - **`Modal`**: 모달 열림 여부
    - **`EmptyState`**: 비어있는 상태 여부
    - **`BottomSheet`**: 바텀시트 열림 여부
2. **Global State (Zustand)**
    - **`modalStore`**: 모달 상태 (`isOpen`, `title`, `message`  등)
    - **`bottomSheetStore`**: 바텀시트 상태 관리
        - `stack`: 여러 개의 바텀시트를 동시에 관리할 수 있는 상태 스택
3. **Server Cache State (TanStack Query)**
    - **`BottomSheet`**: 바텀시트에서 관련 서버 데이터 캐싱