# 머니챗(MoneyChat)

<div align="center">
  <img src="./images/features/feature_graphic.png" width="720" alt="MoneyChat - 말하듯 적으면 가계부 끝">
  <br><br>
  <b>일상적인 대화로 간편하게 기록하는 AI 가계부 챗봇</b>
  <br><br>
  <img src="https://img.shields.io/badge/version-2.0.0-2b6cb0?style=flat"/>
  <img src="https://img.shields.io/badge/PWA-지원-5A0FC8?style=flat&logo=PWA&logoColor=white"/>
  <img src="https://img.shields.io/badge/다크%20모드-지원-2d3748?style=flat"/>
</div>

<br>

"점심 9000 커피 4500"처럼 채팅하듯 입력하면 AI가 항목·카테고리·날짜를 알아서 정리해 기록합니다.
"이번 주 얼마 썼어?"라고 물어보면 실제 데이터로 답하고, 예산 관리와 소비 패턴 분석까지 도와줍니다.

## 사용 링크

- 웹 사이트: [https://moneychat-3155a.web.app/](https://moneychat-3155a.web.app/)
- 사용 설명서: [머니챗 설명서.pdf](./머니챗%20설명서.pdf)

## 모바일 앱 설치

1. **홈 화면에 추가 (PWA)**: 크롬 앱에서 웹 사이트 접속 → 우측 상단 메뉴( ⋮ ) → **홈 화면에 추가**
2. **안드로이드 APK**: 프로젝트 최상단의 [`MoneyChat.apk`](./MoneyChat.apk) 파일을 내려받아 설치

## 주요 기능

### 1. 대화로 지출 기록
- 간단한 입력: `점심 8000`, `책 20000`
- 자연스러운 문장: `나 점심 먹는다고 8000원 썼어`
- 한 번에 여러 건: `점심 8000 커피 4500`
- 지난 지출도 날짜와 함께: `어제 택시 12000`
- 대화 맥락 유지: `점심 먹었어` → "얼마였나요?" → `8000`
- 14개 고정 카테고리로 자동 분류 (식사, 카페, 교통, 쇼핑 등)
- 방금 기록한 지출은 **취소하기** 버튼으로 바로 되돌리기

<p align="center"><img src="./images/features/screenshot_01.png" width="240" alt=""></p>

### 2. 조회와 분석
- 상단 요약: **오늘 / 이번 달 / 남은 예산**을 항상 표시하고, 누르면 자세히 보기
- 채팅으로 묻기: `이번 주 얼마 썼어?`, `지난달 얼마 썼어?`, `요즘 소비 패턴 어때?`
- 요약 카드: 총액과 카테고리별 비율을 막대그래프로 표시
- **지출 패턴 분석**: AI가 이번 달 지출과 예산을 보고 개선 방법을 제안
- 입력창 위 빠른 버튼: 이번 주 · 지난달 · 최근 · 패턴 분석

<p align="center"><img src="./images/features/screenshot_02.png" width="240" alt=""> <img src="./images/features/screenshot_03.png" width="240" alt=""> <img src="./images/features/screenshot_04.png" width="240" alt=""></p>

### 3. 예산 관리
- 한 달 예산 설정 (메뉴, 상단 '남은 예산', 또는 채팅 `예산 50만원으로 해줘`)
- 지출을 기록할 때마다 예산 사용률과 남은 금액 안내

### 4. 지출 관리 페이지
- 월별 지출을 표로 보고 **추가 · 수정 · 삭제** (삭제 후 되돌리기 가능)
- 내용 검색, 카테고리 필터, 날짜·금액 정렬, ◀ ▶ 로 달 이동

<p align="center"><img src="./images/features/screenshot_05.png" width="240" alt=""></p>

### 5. 편의 기능
- 자동 로그인, 비밀번호 찾기(재설정 메일), 비밀번호 보기
- 새로고침·로그아웃 후에도 대화 기록 유지 (이 기기에 저장, 다른 계정 로그인 시 삭제)
- 다크 모드 (기기 설정을 따르거나 메뉴에서 직접 전환)
- 요청 실패 시 **다시 보내기**, 오프라인 안내, 새 버전 배너 안내
- 서버가 잠들어 있으면 "서버를 깨우는 중" 안내, 앱을 보는 동안 서버 자동 깨우기
- 접근성: 새 메시지 스크린 리더 안내, 메뉴 키보드 이동

<p align="center"><img src="./images/features/screenshot_06.png" width="240" alt=""></p>

## 전체 화면

<details>
<summary><b>펼쳐서 보기</b> (로그인, 회원가입, 메뉴, 예산 설정, 다크 모드)</summary>
<br>

| 로그인 | 회원가입 | 첫 화면 |
|:---:|:---:|:---:|
| <img src="./images/screenshots/login.png" width="240"> | <img src="./images/screenshots/signup.png" width="240"> | <img src="./images/screenshots/chat_home.png" width="240"> |

| 슬라이드 메뉴 | 예산 설정 | 메뉴 (다크) |
|:---:|:---:|:---:|
| <img src="./images/screenshots/menu.png" width="240"> | <img src="./images/screenshots/chat_budget.png" width="240"> | <img src="./images/screenshots/menu_dark.png" width="240"> |

| 이번 달 요약 (다크) | 지출 관리 표 (다크) |
|:---:|:---:|
| <img src="./images/screenshots/chat_month_dark.png" width="240"> | <img src="./images/screenshots/expenses_dark.png" width="240"> |

</details>

> 스크린샷은 예시 데이터로 촬영했습니다.

## 기술 스택

### Frontend & Deploy
<div>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=React&logoColor=white"/>
  <img src="https://img.shields.io/badge/React Router-CA4245?style=flat&logo=React Router&logoColor=white"/>
  <img src="https://img.shields.io/badge/react--chatbot--kit-2b6cb0?style=flat"/>
  <img src="https://img.shields.io/badge/Lucide-F56565?style=flat&logo=Lucide&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=CSS3&logoColor=white"/>
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat&logo=PWA&logoColor=white"/>
  <img src="https://img.shields.io/badge/Firebase Hosting-FFCA28?style=flat&logo=Firebase&logoColor=black"/>
</div>

### Backend & Database
<div>
  <img src="https://img.shields.io/badge/Node.js 22+-339933?style=flat&logo=Node.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat&logo=Express&logoColor=white"/>
  <img src="https://img.shields.io/badge/Firebase Auth-FFCA28?style=flat&logo=Firebase&logoColor=black"/>
  <img src="https://img.shields.io/badge/Firestore-FFCA28?style=flat&logo=Firebase&logoColor=black"/>
  <img src="https://img.shields.io/badge/Render-46E3B7?style=flat&logo=Render&logoColor=white"/>
</div>

### AI
<div>
  <img src="https://img.shields.io/badge/OpenAI gpt--4.1--mini-412991?style=flat&logo=OpenAI&logoColor=white"/>
</div>

## 구조

```
사용자 ──▶ React 앱 (Firebase Hosting, PWA)
             │  ├─ Firebase Auth : 로그인/회원가입
             │  └─ Firestore     : 지출(expenses/{uid}/userExpenses), 예산(users/{uid})
             │
             └─▶ Express 서버 (Render) ── Firebase ID 토큰 검증 · 사용자별 요청 제한(1분 20회)
                    ├─ POST /api/analyze-message  : 메시지 → 의도/지출 추출 (OpenAI)
                    └─ POST /api/analyze-spending : 이번 달 지출 → 패턴 분석 (OpenAI)
```

```
MoneyChat/
├── moneychat-frontend/   # React 앱
│   └── src/
│       ├── components/   # 화면 (ChatbotPage, ExpensesPage, LoginPage ...)
│       ├── chatbot/      # 챗봇 설정, 메시지 처리, 지출 계산 로직
│       ├── api.js        # 백엔드 호출
│       └── expenseRepository.js  # Firestore 접근
├── moneychat-backend/    # Express 서버 (server.js, analysis.js)
├── images/
│   ├── screenshots/      # 화면 캡처
│   └── features/         # 기능 소개 이미지
└── MoneyChat.apk
```

## 로컬 실행

### Backend
```bash
cd moneychat-backend
npm install
# .env
# OPENAI_API_KEY=sk-...
# OPENAI_MODEL=gpt-4.1-mini        (선택)
# FIREBASE_PROJECT_ID=moneychat-3155a  (선택)
npm run dev      # 기본 포트 10000
npm test
```

### Frontend
```bash
cd moneychat-frontend
npm install
# src/firebase/firebaseConfig.js 필요 (gitignore 대상, Firebase 콘솔에서 발급)
# .env.local
# REACT_APP_BACKEND_URL=http://localhost:10000
npm start        # http://localhost:3000
npm test
```

## 버전 기록

| 버전 | 날짜 | 주요 내용 |
|---|---|---|
| v2.0.0 | 2026.10.01 | 화면 개편(헤더·슬라이드 메뉴), 지출 관리 페이지, 다크 모드 전환, gpt-4.1-mini |
| v1.4.0 | 2026.09.30 | 상단 요약, 빠른 버튼, 요약 카드, 월 예산, 다크 모드 |
| v1.3.0 | 2026.09.30 | 여러 건·날짜 인식, 대화 맥락, 채팅 조회, 대화 기록 유지 |
| v1.2.0 | 2026.09.30 | 토큰 검증·요청 제한 등 보안 강화 |
| v1.0.0 | 2024.12.13 | 첫 배포 |

전체 기록은 [versionLog.txt](./versionLog.txt)에서 볼 수 있습니다.

## 참고사항

- 백엔드는 Render 무료 플랜을 사용합니다. 15분 동안 요청이 없으면 서버가 잠들어 **첫 요청에 1~2분**이 걸릴 수 있습니다. (앱이 접속 시 서버를 미리 깨우고, 늦어지면 안내를 표시합니다.)
- 업데이트 후 화면이 이상하면 상단의 새 버전 배너에서 **업데이트**를 누르거나 새로고침해주세요.
