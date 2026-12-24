# Week 9

# 12/24/2026
## 1. IA 설계 & 내비게이션 패턴
## IA (Information Architecture)
: 정보를 찾기 쉽게 나누고, 이름 붙이고, 길을 내는 일
### IA 구성 요소들
- 분류 (나누기)
- 레이블 (이름 붙이기)
- 내비게이션 (길 내기)
- 검색 (찾기)

> **TIP:** 비유
> IA: 평면도 (어떤 방이 몇 개, 어디로 연결될지 등)
>
> UI: 인테리어 (방 안을 어떻게 꾸밀지)

## 사이트맵
: 서비스의 모든 화면을 나무처럼 그린 지도(트리 구조, 트리맵)

> 예:
>
> <img width="526" height="178" alt="image" src="https://github.com/user-attachments/assets/60a47182-0cd0-4c60-8293-b84760e59f2f" />

## 멘탈 모델
: 사용자가 머릿속에 가진 '여기쯤 있겠지'라는 이미지 (본능적으로 다음 단계/위치/행동을 생각하는 예측 사항)

<img width="560" height="238" alt="image" src="https://github.com/user-attachments/assets/032dc101-4324-43da-9fc2-8c75db405db1" />

## 카드 소팅 (방법론 중 1)
: 사용자가 직접 묶게 해 멘탈 모델을 보는 방법 (n = 15 정도)

> **주의:** 카드 소팅은 방법론일 뿐이라서 꼭 해야/밟아야하는 절차는 X

### 열린 vs. 닫힌 카드 소팅
<img width="560" height="124" alt="Screenshot 2026-12-24 at 10 28 13" src="https://github.com/user-attachments/assets/cf581500-686b-4bc0-abe7-e9db39f0280f" />

> **TLDR:**
>
> 열린 카드 소팅: **제약 X** (사용자가 라벨, 이름, 절차, 메뉴 등 다 정함 -> 사용자가 쓰는 말을 알 수 있음)
>
> 닫힌 카드 소팅: **정해진 묶음 / 제약 O** 사용자는 정해진 라벨/그룹에 카드를 넣기만 함

<img width="561" height="112" alt="Screenshot 2026-12-24 at 10 31 56" src="https://github.com/user-attachments/assets/77cc6460-21fd-4c65-8fec-0f500be42e05" />

## AI 카드 소팅 초안 만들기
```
너는 쇼핑앱 IA를 설계하는 UX 디자이너야.
아래 기능 20개를 사용자가 찾기 쉽게 4~6개 묶음으로 나눠 줘.
묶음마다 이름을 붙이고, 헷갈릴 만한 기능은 따로 표시해 줘.
사용자는 20~30대, 할인을 꼼꼼히 챙기는 사람이야.

기능: 쿠폰함, 주문 내역, 찜, 최근 본 상품, 리뷰 쓰기, 배송 조회, ...
```

> **주의:** 순서가 중요함
>
> 1) 실제 팀원끼리 소팅하게끔 하고 (AI를 보기 전 직접 소팅해보기/묶어보기)
>
> 2) AI 초안 (묶음과 헷갈리는 기능 표시)
>
> 3) 비교 (AI와 팀원끼리 묶은 것 중 다르게 묶인 기능이 있는지, 그게 무엇인지 확인)

## 내비게이션 패턴
### 4가지 내비게이션 패턴
- Hub & Spoke (허브에서 하나 고르고 돌아오기)
- Nested (큰 묶음에서 작은 묶음)
- Tabbed (아래 탭으로 영역을 오가는)
- Bento (여러 정보를 카드로 한 화면에 조합)
<img width="625" height="296" alt="Screenshot 2026-12-24 at 13 16 51" src="https://github.com/user-attachments/assets/e70b23b4-c106-4cae-9eda-b2310403f46b" />

### 패턴 고르는 기준
<img width="625" height="168" alt="image" src="https://github.com/user-attachments/assets/c30d2751-1d6e-48c7-a142-b454b041e272" />

> **TIP:** 패턴을 고르는 기준/이유는 사용자가 하려는 일로 정함 (그 일을 더 수월히 하게끔 디자인하기 위해)
>
> <img width="625" height="84" alt="Screenshot 2026-12-24 at 13 18 04" src="https://github.com/user-attachments/assets/76f2afe9-7f6d-47c2-b59b-66c89ce05915" />
>
> 예: Tabbed - 결제 전에 쿠폰을 확인하려고 서로 다른 두 화면을 자주 오갈 때 (3~5개가 최적)

# 12/23/2026
## 1. 터미널
: 명령어로 컴퓨터를 다루는 창 (CLI)
- CLI (Command Line Interface): 글로 명령하는 방식 (터미널은 CLI를 쓰게 해 주는 프로그램)
- GUI (Graphic User Interface): 그림을 보고 클릭하도록 하기 (Finder에서 폴더를 열고 끌어서 옮기기)
- IDE (Integrated Development Environment): VSCode, Cursor 등에서 파일을 보면서 내장 터미널로 명령하는 것

### 경로 (절대 vs. 상대)
- 절대 경로
  - 맨 위/처음 (/)부터 끝까지
    > 예: /Users/jiyu/Desktop/pd_til.md
  - 어디서 실행해도 같은 곳을 가리킬 때
- 상대 경로
  - 지금 있는 폴더부터
    > 예: ./hello.md (지금 있는 폴더/곳 (./))
    > 예: ../old (지금보다 한 칸 위 폴더/곳 (../))
  - 가까운 폴더로 빠르게 움직일 때

## 필수 명령어
<img width="503" height="195" alt="Screenshot 2026-12-23 at 10 14 29" src="https://github.com/user-attachments/assets/01e03e44-f166-4957-9ea0-6ff281c1715b" />

- pwd(print working directory): 지금 있는 위치 보기 (절대 경로)
- ls(list): 목록 보기. ls -a는 숨김 파일까지 보기
- cd(change directory): 폴더로 들어가기, 나오기. cd .. 하면 한 칸 위로 나가기.
- mkdir(make directory): 새 폴더 만들기
- tocuch(touch): 빈 파일 만들기
- cat(concatenate): 파일 내용 보기
- cp(copy): 복사하기
- mv(move): 옮기기, 이름 바꾸기
- rm(remove): 지우기. rm -r은 폴더째 지우기

## 2. Claude Code
: 내 폴더에서 직접 작업하는 AI (다른 채팅 AI와의 차별점)
### Claude Code 실행 범위
- 내 기기 파일/폴더 읽기
- 만들고 고치기
- 실행하기 (내 허락을 받고 필요한 명령어를 대신 실행)

## Claude Code 사용 장소
- 터미널
- IDE
- 데스크톱 앱 (Claude앱 > Code앱)

### 비교표
<img width="490" height="203" alt="Screenshot 2026-12-23 at 11 26 04" src="https://github.com/user-attachments/assets/b38e8477-a670-48c1-9ad8-706316d3bdd2" />

> **주의:** Plan Mode를 써야 사용자가 권한을 준/허용한 후 고치는 형식으로 진행할 수 있음 (지금 업데이트 된 버전에서는 바로 실행하는 Auto Mode자 디폴트 값임)
>
> <img width="577" height="156" alt="Screenshot 2026-12-23 at 14 18 00" src="https://github.com/user-attachments/assets/e342b624-3357-4ed0-9057-74cdaed01566" />

## Claude Code 명령
<img width="577" height="194" alt="Screenshot 2026-12-23 at 14 18 26" src="https://github.com/user-attachments/assets/4fde498e-0acc-474d-b934-7d723a76062e" />

## 3. Figma MCP
## MCP (Model Context Protocol)
: 어떤 앱이든 같은 방식으로 연결하는 규칙

> **TIP:** 비유
> 
> 노트북 - Claude Code: 일을 하는 AI
>
> USB-C - MCP: 어떤 앱이든 같은 방식으로 연결하는 규칙
>
> 모니터/충전기 - Figma, Notion: AI가 쓰게 될 앱

## Figma MCP로 할 수 있는 일
- 읽기 (프레임 구조, 변수, 스크린샷 가져오기)
- 코드로 바꾸기 (프레임을 코드로 바꾸기)
- 쓰기 (프레임, 컴포넌트, 변수, 오토레이아웃 만들기)

## Figma MCP의 한계 (디자이너로서 할 일)
- 보이는 것만 읽음 (왜 그렇게 디자인 했는지, 그 구체적인 의도는 디자이너만 알 수 있음)
- 링크 범위만 (링크를 준 프레임만 볼 수 있음. 다른 화면은 또 따로 알려줘야만 앎)
- 이미지와 폰트 (새 이미지는 따로 올려야 되고, 내 컴퓨터에만 있는 폰트는 못 씀)
- 결과는 초안 (원본과 비교하고 다시 요청해서 맞추는 일은 디자이너가 함 (한번에 주고받는 양에도 한도가 있음))

## Figma MCP 주의 사항
- 복제본 파일로 먼저 테스트
- 링크로 범위 정하기 (프레임 링크로 limit)
- 눈으로 확인 (만든 결과를 열어서 이름, 정렬, 간격 등을 직접 확인)
- 작게 나눠서 확인 (한 번에 다 맡기기 보단 각 element 잘게 쪼개서 하나하나 시키기 (두 가지 디자인 비교 등 좀 더 구체적이게 가능))

> **TIP:** 이 순서대로 따르면 이상할 때 처음부터 다시 가능하니까

# 12/22/2026
## 1. API & JSON
## API (Application Programming Interface)
: 화면과 서버가 데이터(JSON)를 주고받을 수 있게 돕는 툴 (e.g., 날씨앱, 지도앱 등)
### 플로우
화면(프론트엔드) -> 요청 -> 서버(백엔드) -> 데이터베이스 -> 응답(JSON)

## REST API
: 주소(URL)와 동작(GET/POST)으로 데이터를 요청하는 방식

- GET (가져오기)
- POST (새로 만들기/create)
- PATCH (고치기)
- DELETE (지우기)

<img width="454" height="266" alt="Screenshot 2026-12-22 at 10 15 35" src="https://github.com/user-attachments/assets/a7a8bc7c-1070-47c3-b80d-4d238166fe77" />

> **TIP:** 화면에 목록을 띄울 때: GET || 버튼을 눌러 저장할 때: POST

### API 실무 사례
#### 앱 서비스 속 API
로그인, 위치, 결제 등 처음부터 만들기 보단 잘 만들어 둔 repo의 API를 갖다 붙임

> 예:
> 로그인 API (카카오, 네이버, 구글)
> 
> 위치 API (카카오맵, 구글맵, 네이버맵)
> 
> 검색 API (네이버 블로그 검색)
>
> 결제 API (토스페이먼츠, 카카오페이)

#### 오픈 API (most common)
: 공개적으로, 누구나 쓸 수 있게 만들어둔 API

> 예:
>
> 소셜 로그인 (카카오, 네이버, 구글 easy login)
>
> 위치 (카카오맵, 네이버맵, 구글맵)
>
> 결제 (토스페이먼츠, 카카오페이, 네이버페이)
>
> 날씨 (기상청(공공데이터포털))
>
> 사업자 확인 (공공데이터포털)
>
> AI (OpenAI, Anthropic(Claude)

#### 오픈 API vs. 내부 API
- Open API: 누구나 회사 외부에서도 (신청해서) 쓸 수 있는 API (available API key)
- 내부 API: 사내 개발자들만 쓸 수 있는 API (unavailable API key outside the org.)

> **TLDR:** 내부 API는 특정 기업들/본인 회사에만 personalised로, 특정 사람들만 쓸 수 있는 limited API key

### API 키
: API를 쓸 때 내 이름으로 접속할 수 있게끔 할 수 있는 것. (내 이름이 적힌 출입증)

- `.env` 파일로 넣음 (코드와 따로 둠)
- **테스트 키**: (**연습용**) 돈이 나가지 X
- **라이브 키**: (**실제** 서비스) 실제로 결제돼서 돈이 나감

> **주의:** 공개된 곳(GitHub)에 올리지 않기! 내 API키는 Open API더라도 **유출되지 않게끔** 주의하기 (유출됐다면 해당 API org의 개발자센터/사이트에서 새로 발급받을 수 있음)

## JSON
: 데이터를 "이름": "값" 쌍으로 적는 형식

- 이름(key)
- 값(value)
- 객체(안에 "key": "value" pairs)
- 배열(index 똑같이 0부터)

## UI 매핑
: 화면의 각 요소에 어떤 데이터가 들어가는지 짝지어 적는 일

- 화면 요소
- JSON 키
- 데이터 형식
- 표시 방법 (디자인 작업 때 고려사항도 추가할 수 있음)

> 예:
>
> <img width="1367" height="445" alt="image" src="https://github.com/user-attachments/assets/9db93e02-fa19-46d4-bda1-d4fa3f1e0066" />

> **TIP:** 화면에 필요한데 응답에 없는 데이터//상태 디자인(로딩/빈값/오류화면)은 개발자와 상의

## 응답 & 화면 상태
### 상태 코드
- 응답 전: 아직 기다리는 중 (로딩 표시, 버튼 2번 누르지 않게 막기)
- 200: 성공 (받은 데이터를 보여주기)
- 404: 찾을 수 없음 ("찾을 수 없어요" 안내 + 돌아갈 길)
- 500: 서버 오류 ("잠시 후 다시" 안내 + 다시 시도 버튼)

<img width="1367" height="380" alt="image" src="https://github.com/user-attachments/assets/29e5b865-292a-402a-997d-ee35dbc85008" />

# 12/21/2026
## 복습: AI 기반 리서치 & 문제정의
## 1. 리서치 준비하기
### UX 리서치
- 가정: **근거** 없이 그럴 거라고 믿는 것
- 리서치: 자료, 인터뷰, 설문, 테스트
- 근거: 근거로 확인된 것 (stats 등)

### 정성 & 정량 & 리서치 플랜
- 정성(Qualitative): 왜 그럴까? (인터뷰)
- 정량(Quantitative): 얼마나 많을까? (설문)
- 리서치 플랜
  1) 리서치 목적
  2) 리서치 질문
  3) 리서치 방법
  4) 리서치 대상
  5) 마감 일정

### 데스크 리서치
- 시장 조사 (규모, 흐름, 통계)
- 경쟁사 (비슷한 서비스의 해결책 방안 비교)
- VOC (사용자가 남긴 불편)
- 내부 로그 (자사 서비스 내부 데이터)

> **주의:** 출처 판정 시 체크사항:
> 1) 1차 출처인지?
> 2) 언제 나왔는지?
> 3) 누가 썼는지?

> **TIP:** 헷갈리는 개념 정리
>
> <img width="493" height="143" alt="Screenshot 2026-12-21 at 10 40 21" src="https://github.com/user-attachments/assets/8cfc4952-486d-46da-8027-790b89ad744b" />

## 2. 사용자 이해하기
: 사용자에게 직접 듣고, 들은 것을 묶어서 진짜 문제 1문장으로 만드는 것

### 더블 다이아몬드 과정
<img width="682" height="154" alt="image" src="https://github.com/user-attachments/assets/76af1ec9-1267-416f-801d-f1317f89041e" />

### 인터뷰 - 편향 없는 질문
- 유도 질문 X
- 이중 질문 X
- 전제 질문 X

<img width="648" height="145" alt="image" src="https://github.com/user-attachments/assets/8ba0a8ef-c4f2-4a79-b208-0b632877de1a" />

> **TIP:** "~하세요" 대신 "~한 때를 이야기해주세요" 등으로 질문 rephrasing 가능!

### 페르소나 -> 문제정의
- 페르소나 (누구를 도울까?)
- 저니맵/사용자여정지도 (어디서 힘들까?)
- 플로우 (어떤 순서로 막힐까?)
- 문제정의 (진짜 문제 한 문장)

> **TIP:** 헷갈리는 개념
>
> <img width="648" height="187" alt="Screenshot 2026-12-21 at 11 05 53" src="https://github.com/user-attachments/assets/499b0cfb-087b-40f4-88ab-4859a2e704e6" />

## 3. 가설 & 검증
: 문제를 질문 & 가설로 바꾸고, 작게 확인한 뒤, 무엇부터 실행할지 정하기
- 가설 (**Impact-Effort Matrix**로 가장 먼저 확인해 볼 가설 정하기)
  - 누구에게
  - 무엇을 하면
  - 어떤 결과
  - 지표
    - 허영 지표(Vanity Metric): 겉보기에 화려하고 커 보이지만 실제 매출이나 제품 개선, 의사결정에는 거의 도움이 되지 않는 숫자
    - 북극성 지표(North Star Metric): 서비스의 실제 매출/성과에 직접적으로 연관있는 지표
  - 성공 기준 (검증 전에 숫자로!)
- 검증 방법 (주로 진행자, 관찰자, 기록자 필요)
  - 인터뷰 (시안 전)
  - 설문 (시안 전)
  - FGI (시안 전)
  - 사용성 테스트(UT) (시안 후)
  - A/B 테스트 (출시 후)
  - 로그 (출시 후)

### RICE & ICE
: 매트릭스로 크게 나누고,같은 칸 안에서는 점수를 순서로
- RICE = (도달 x 영향 x 확신)/노력
- ICE = 영향 x 확신 x 쉬움

> **TIP:** 헷갈리는 개념
>
> <img width="654" height="187" alt="Screenshot 2026-12-21 at 11 19 37" src="https://github.com/user-attachments/assets/03dfba38-7786-4520-a0ef-bff328b497b3" />

## 4. 주의할 점 (ORID)
- Objective(사실): 무엇을 했는지
- Reflective(느낌): 언제 신났고, 언제 막혔는지
- Interpretive(의미): 무엇을 배웠는지
- Decisional(결정): 다음에 무엇을 다르게 할지
