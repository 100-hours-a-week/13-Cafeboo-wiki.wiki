# ☕️ CafeBoo: 유저 플로우 차트 작성

## 📄 노션 링크

[노션으로 자세한 설명보기](https://quill-unicorn-b73.notion.site/Frontend-2-1d91411c5f55809e8c27d49a6a1a841b?pvs=4)

<br>

## 🎯 목적

사용자가 서비스를 사용하는 흐름을 시각적으로 설명하며, 각 화면/단계에서 어떤 행동을 하게 되는지를 정리합니다.

<br>

## 🧩 플로우 차트 구성

### 1. 플로우 차트 기호 설명
<img src="https://github.com/user-attachments/assets/7688956d-79cd-467c-b6b6-d4fa9ed544e3" width="500"/>
<br>

### 2. 플로우 차트 작성 기준

- **사용자에게 보여지는 부분**과 **사용자가 직접 동작하는 부분**을 중심으로 플로우 차트를 구성했습니다.
- 유저 플로우 차트는 **왼쪽에서 오른쪽**으로 흐름을 도식화하여 표현했습니다.
- 바텀시트 중 **사용자와의 인터렉션**이 중요한 카페인 등록 바텀시트는 세부적으로 정의하여 추가했습니다.

<br>

## 🌐 유저 플로우 차트 링크

[플로우 차트 보러가기](https://drive.google.com/file/d/1lcFsXoIKh2LLPK7GNB_kZNQPtXb8bDGn/view?usp=sharing)

<br>

## 📌 주요 기능별 설명

프로젝트 주요 기능대로 영역을 나눠 각 흐름을 설명합니다.

### 1. 로그인

<img src="https://github.com/user-attachments/assets/b16f67ed-4aea-480c-94b8-cb1acc0ab2ee" width="500"/>

- 회원가입/소셜 로그인/일반 로그인 기능을 포함합니다.
- 서비스를 처음 실행했을 때 가장 먼저 이전 로그인 여부를 체크합니다.
<br>

### 2. 메인(홈 화면)

<img src="https://github.com/user-attachments/assets/420f082b-62a3-491f-ba02-12c7edd65180" width="500"/>

- 수면 피드백/카페인 등록/GNB 메뉴 선택 기능을 포함합니다.
- 카페인 등록 버튼을 누르면 카페인 등록 바텀시트가 열립니다.
- GNB 메뉴가 표시되어 Home 메뉴를 선택하면 다시 메인 페이지가 띄워집니다.
<br>

### 3. 카페인 히스토리

![Image](https://github.com/user-attachments/assets/70a371b5-1a77-414f-aed2-8e01cce528cf)

- 카페인 등록/ 카페인 다이어리/카페인 리포트/카페인 기록 수정 기능을 포함합니다.
<br>

### 4. 카페인 등록, 음료 수정, 카페인 수정 바텀시트

![Image](https://github.com/user-attachments/assets/7fb6be77-60c1-48e1-8d55-3b133e6ce868)

- 카페인을 등록할 때 열리는 바텀시트에서 사용자 흐름을 따로 작성해서 필요한 곳에 사용하도록 했습니다.
<br>

### 5. 커피챗

![Image](https://github.com/user-attachments/assets/14c03489-25f9-4f89-bf21-5f7a76236c6f)

- 커피챗 생성/커피챗 참여/채팅/후기 작성 기능을 포함합니다.
- 커피챗 생성은 어떤 탭 메뉴이든 상관없이 버튼 클릭으로 가능합니다.
- 탭 메뉴의 기본값은 전체이고 탭 메뉴 선택으로 다른 탭으로 자유롭게 이동할 수 있습니다.
<br>

### 6. 챌린지

![Image](https://github.com/user-attachments/assets/b83c9610-c5bd-49b6-8286-a30afc525c95)

- 챌린지 생성/참여/검색/댓글 기능을 포함합니다.
- 챌린지 생성은 어떤 탭 메뉴이든 상관없이 버튼 클릭으로 가능합니다.
- 탭 메뉴의 기본값은 진행 중이고 탭 메뉴 선택으로 자유롭게 이동할 수 있습니다.
<br>

### 7. 마이 페이지

![Image](https://github.com/user-attachments/assets/04b1375c-9d48-4e25-be5f-087f0033f5fe)

- 내 정보 확인/수정/알림 설정/로그아웃/회원 탈퇴 기능을 포함합니다.
- 로그아웃/회원 탈퇴 시 다시 로그인 전으로 돌아갑니다.