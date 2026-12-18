# Week 8

# 12/18/2026
## 1. RICE, ICE (개선 우선순위)
## 결과 정리
### 관찰 후 문제 정의
: 기록표의 관찰을 포스트잇으로 정리 -> 비슷한 것끼리 묶으면서 문제 한 문장으로
(VOC -> 어피니티 다이어그램)

### 심각도
: 겪은 사람 수와 함께 "얼마나 큰 문제인지"를 3단계로 나누기
- 높음: 태스크를 못 끝냄 / 크게 망설임
- 중간: 늦어지지만 끝냄
- 낮음: 불편하지만 태스크 자체에는 영향이 적음

> **주의:** 겪은 사람 수만 보면 X -> 1명이라도 태스크를 완수하지 못했다면 심각도 높음.

### 판정 & 개선안
: 성공 기준으로 판정 후 문제마다 개선안을 1개 이상 작성

## RICE & ICE 쓰는 이유
: 매트릭스 (Impact x Effort Matrix)에서 같은 칸에 여러 개선안이 몰리는 경우 그 칸 내에서도 겹치는 개선안들의 점수로 우선순위를 나눔

## RICE
: 몇 명에게, 얼마나 큰 효과를, 얼마나 확신하는지를 노력을 나눔

```
RICE 점수 = (도달 x 영향 x 확신) / 노력(노력이 적으면 가성비)
```

- Reach(도달)
  : 정해진 기간에 영향받는 사람 수
- Impact(영향)
  : 한 사람에게 주는 효과
- Confidence(확신)
  : 근거가 얼마나 있나
- Effort(노력)
  : 만드는 데 드는 사람 x 월 (0.5 = 한 사람이 2주)

## ICE
: 3가지(Impact, Confidence, Ease)를 1~10점으로 매겨서 곱함. 빠르게 여러 아이디어의 우선 순위를 세울 때 추천

```
ICE 점수 = (영향 x 확신 x 쉬움) 각 1~10점
```

- Impact(영향)
  : 목표 지표를 얼마나 움직이는지
- Confidence(확신)
  : 근거가 얼마나 있는지
- Ease(쉬움)
  : 얼마나 쉽게 만들 수 있는지 (노력과 반대)

> **TIP:** 데이터가 많이 없을 때 개선안 평가를 해야한다면 ICE가 더 유용함!!

## RICE vs. ICE
<img width="614" height="135" alt="image" src="https://github.com/user-attachments/assets/398201c1-9964-4107-8b0b-941d2c82e1fc" />

> **TIP:** RICE, ICE 둘 다 비슷한 우선순위라면 그대로 순위 설정하는 것이 베스트!

> 예:
>
> <img width="718" height="187" alt="Screenshot 2026-12-18 at 13 34 46" src="https://github.com/user-attachments/assets/2d2f9066-d2e1-4f19-aac9-8e77482ad9b3" />

> **TIP:** 우선순위가 비교적 낮은 개선안들은 **백로그(Back log)** 로 남겨두기
>
> **Back log(백로그)**: 과업 리스트 중 하나, 지금 당장 할 수는 없고 우선순위 뒤로 밀려서 어딘가에 쌓여있는 과업

> **주의:** 우선순위가 낮다고 무조건 파기/캔슬하는건 X. 나중에라도 설계할수도 있음 (이게 Back log)

# 12/17/2026
## 1. 사용성 테스트(UT) 준비 절차
### 1) 사용성테스트 사전 준비
필요한 것 (사전 키트)
<img width="701" height="522" alt="Screenshot 2026-12-17 at 15 24 49" src="https://github.com/user-attachments/assets/01c70518-afcf-4d5e-948b-a868410dc101" />

### 2) 사용성테스트 자료 제작
필요한 자료
- 테스트 동의서 (개인정보 수집 및 이용 동의서, 보안 서약서) {Maze에서는 **Legal Screen** 사용 가능}
- 사용성 테스트 시나리오 (테스트 안내, 사전 인터뷰, 배경 안내, 태스크, 사후 인터뷰, 마무리)
- 정리용 사용성 테스트지 (시나리오, 플로우, 소요시간, 오류횟수, 행동 특징 등)
- 마무리 인터뷰/설문조사
- 피그마 프로토타입
- Maze 등 테스트 툴 사용해 제작

### 3) 사용성테스트 전 프로세스
<img width="619" height="166" alt="Screenshot 2026-12-17 at 15 29 23" src="https://github.com/user-attachments/assets/ae85a929-8229-4912-bfd1-2f58e3df4106" />

> **TIP:** UT 전, 동일한 환경에서 진행하는 사전 테스트(=파일럿 테스트)를 마친 후 시작하는 것을 추천

### 4) 사용성테스트 실행과정
<img width="619" height="166" alt="image" src="https://github.com/user-attachments/assets/bad69ca2-50da-42b7-940a-f9373a977424" />

> **주의:** 실시간 진행 시, 참가자가 질문을 할 때는 최대한 답변 X

> **TIP:** 사후 인터뷰는 태스크 종료 직후하는 것이 베스트!!!

## UT 결과 분석 후 개선하기
### 1) 관찰 내용 정리
> 예:
> <img width="619" height="291" alt="Screenshot 2026-12-17 at 15 31 09" src="https://github.com/user-attachments/assets/b01f60cb-d16e-437d-a8ee-cde9c10c1b5d" />

### 2) 결과 분석
- Pain Point
- Insight
- Hypothesis

> 예:
> 
> <img width="568" height="341" alt="image" src="https://github.com/user-attachments/assets/7b0038c3-880b-4bb1-96aa-a1168b1b4c08" />

### 3) 프로토타입 제작
As-is vs. To-be (To-be를 디자인)

> 예:
> 
> <img width="568" height="350" alt="Screenshot 2026-12-17 at 15 35 09" src="https://github.com/user-attachments/assets/2f15ed12-c0de-4ef0-a051-a6d3f464c51b" />

### 4) To-be 평가
: As-is vs. To-be 성과를 비교해 어떤 쪽을 적용할지 결정

> 예:
> 
> <img width="556" height="265" alt="Screenshot 2026-12-17 at 15 36 22" src="https://github.com/user-attachments/assets/5eed2ee2-ca2e-4ed3-b0e3-d70448feca59" />
> <img width="556" height="265" alt="image" src="https://github.com/user-attachments/assets/81b39b2c-6e1e-48f7-a527-b9128b48d4bc" />
>
> => To-be adopt rather than As-is (superior in most criteria (if not all))

### 5) 검증 & 회고
: 실제 서비스에 빌드 후 KPI 추적하기

> 예: KPI=기존 평가 작성을 끝낸 비율(As-is criteria)에서 50% 높이기
> -> 개선 후 대부분 이 목표를 넘는 수치 기록
> 
> <img width="562" height="237" alt="Screenshot 2026-12-17 at 15 40 48" src="https://github.com/user-attachments/assets/fee94ecf-e2d0-4127-82b5-fe5889f776c1" />

## 시나리오 예시 (하나의 시나리오를 위한 UT 계획 -> UT 진행까지 UT 과정/플로우 (e.g., Maze, 대면))
1) 사용성 테스트 안내
2) 사전 인터뷰
3) 가상배경 안내
4) 태스크 A (혹은 더 많은 태스크 추가로 5,6,7... 만들어 각각 Prototype 연결)
5) 마무리

<img width="626" height="393" alt="Screenshot 2026-12-17 at 15 42 08" src="https://github.com/user-attachments/assets/1ac70efe-7bec-407b-a056-7c5a0fd25e10" />

## Additional Resources
- [Toss (UT 개선 사례)](Toss (UT 개선 사례)
- 유저/사용자 테스트 vs. UT/사용성 테스트
- Maze 사용법
- 사용성 평가 책 추천: "사용성 평가, 이렇게 하라!"

# 12/16/2026
## 1. UT(사용성 테스트)

## 실무 프로세스
1. 비즈니스 목표 세우기
2. 프로덕트 팀 폭표 세우기 (비즈니스 목표를 위해 프로덕트 팀이 목표로 두어야할 것 설정)
3. 목표설정 배경 (지표)
4. 가설 수립 (As-is(전) & To-be(후))
5. 검증 전략 (UT / 인터뷰 / A/B테스트 등)
6. KPI (성과지표)
7. 아이데이션 (경쟁사 등 레퍼런스 및 사례 찾기)
8. 프로토타입 제작
9. 검증 및 회고 (As-is vs. To-be 차이가 있었는지)

### 자주 쓰는 검증 방법
- 배포 전
  : 프로토타입으로 검증 (개발 없이 시안 & 소수 참여자 참여; 2-3일 안에 할 수 있음)
  <img width="342" height="152" alt="image" src="https://github.com/user-attachments/assets/b23f044b-5f1f-4ed3-bc78-ad1bf156a380" />
- 배포 후
  : 실제 서비스에서 검증 (개발, 배포가 필수; 충분한 사용자 참여; 최소 1-4주 걸림)
  <img width="342" height="190" alt="image" src="https://github.com/user-attachments/assets/9102b918-a9ab-4bd0-aeca-0f1540b4393b" />

## 사용성 테스트
### 목적
- 서비스의 문제점과 **개선점을 파악**하고 싶을 때
- 개선한 프로토타입의 **사용성을 검증**하고 싶을 때
- 사용자가 서비스를 어떻게 사용하는지 **행동을 이해**하고 싶을 때

### 측정 항목
- **효율성 (Efficiency)**: 사용자가 학습했을 때 빠르게 수행할 수 있는가
- **학습 용이성 (Learnability)**: 사용자가 처음 접했을 때 쉽게 배울 수 있는가
- **기억 가능성 (Satisfaction)**: 사용자가 일정 기간 사용하지 않고, 재수행 시 능숙하게 할 수 있는가
- **에러 (Error)**: 사용자가 얼마나 많은 오류를 범하고 쉽게 극복할 수 있는가
- **만족 (Satisfaction)**: 사용자가 사용하면서 만족스러움을 제공하는가

### 유형
- 탐색형 (문제 파악)
- 평가형 (솔루션/개선점 검증)
- 비교형 (비교 분석)

## 사용성 테스트 절차
1) 테스트 목적 설정
   - 형태적 평가 (Formative): 문제를 파악/개선하는 목적 ; **개발 이전/중** 단계에 적합함
     <img width="198" height="111" alt="Screenshot 2026-12-16 at 10 44 01" src="https://github.com/user-attachments/assets/06cfa31f-1290-4832-a2f1-dcc66ff39181" />
   - 종합적 평가 (Summative): 목표 달성 여부를 평가하는 목적 ; **출시 직전/비교** 평가에 적합함
     <img width="235" height="111" alt="image" src="https://github.com/user-attachments/assets/b4f65b25-38b3-4b14-acd8-172543e0d7a0" />
2) 태스크 목표 설정
   1. 새로운 기능 평가?
   2. 기존 UX 개선?
3) 사용자 목표 설정
   1. 반복사용: 매일 특정 기능을 사용하는 경우
   2. 일회성 사용: 단 한 번만 사용하는 경우
   3. 유희/오락성: 즐거운 경험이 중효한 경우
   4. 효율성 중시: 빠르게 처리해야 할 경우
   5. 작업완료: 태스크를 완료해야 하는 경우
   6. 디자인 비간섭성: 디자인에 대해 신경쓰지 않을 경우

## 사용성 테스트 진행 방식
- 대면 녹화
  : 진행자 관찰 기반
  + 비언어적 반응 관찰 가능(e.g., 표정)
  + 팔로업 질문 가능
  - 운영 리소스(시간, 장소, 장비 등)가 많이 듦
  - 사용자가 관찰자 앞에서 긴장해 자연스럽지 못한 행동을 할 수 있음
- 비대면 녹화
  : Zoom, Maze, Lookback 등 활용하면서 사용자 답변 remote 확인
  + 사용자의 자연스러운 환 속 행동을 기록할 수 있음
  – 비언어적 신호의 실시간 관찰 어려움
  - 사용자의 혼란/질문이 있을 때 즉각 대응이 어려울 수 있음

## 정성적 vs. 정량적 UT
<img width="707" height="320" alt="image" src="https://github.com/user-attachments/assets/2c432ae0-3b8d-4335-9f9f-f8d6c97ddc58" />

> 예 (정량적 UT):
>
> <img width="582" height="309" alt="image" src="https://github.com/user-attachments/assets/8d00849c-64f5-4b8f-84bc-eac0be511b58" />

### 태스크 사용 방법
<img width="585" height="264" alt="Screenshot 2026-12-16 at 10 53 53" src="https://github.com/user-attachments/assets/b10e99b0-3a33-4c31-bbb7-5da77e6ffd4c" />

> 예 (보물찾기 태스크 설정):
>
> <img width="384" height="69" alt="image" src="https://github.com/user-attachments/assets/bfd92934-79d1-48ff-b1d2-fbf1cd9430a6" />

> 예 (반대로 보물찾기):
>
> <img width="384" height="156" alt="image" src="https://github.com/user-attachments/assets/e266ca05-5355-4349-a249-4eb7125eef55" />

> 예 (자기 생성적 태스크) - 정확한 목표는 없으나, 사용자가 행동하는 것 관찰:
>
> ><img width="384" height="156" alt="image" src="https://github.com/user-attachments/assets/e826858d-33b9-4756-85c0-81372258b52c" />

> 예 (실제 투자 태스크) - 실제 상황처럼 환경 구축:
>
> <img width="384" height="156" alt="image" src="https://github.com/user-attachments/assets/68cf790e-1c50-4482-bbe4-1b68d3d4b0a1" />

> 예 (문제 해결) - 실제 문제상황 직접 겪는 미션:

> <img width="384" height="156" alt="image" src="https://github.com/user-attachments/assets/eff371fe-93b4-4490-bcf4-c0b89bd76bcf" />

### 태스크 사용방법 별 포지셔닝 맵

<img width="553" height="291" alt="image" src="https://github.com/user-attachments/assets/74a17235-5995-4772-b3f7-d5cb3ad482f6" />

### 시기에 따른 정성/정량적 UT 사용
- AS-IS 진단: 정량/정성 UT
- 리디자인: 정성 UT
- 디자인 평가: 정량/정성 UT

> **TIP:** _AS-IS vs. 디자인 평가_ 정량/정성 UT끼리 비교

## 2. 사용성 테스트 측정 방법
### 성능 지표
: 수치로 보는 사용자 경험. 특히 사용자가 사용 방법에 대한 선택권이 많지 않은 제품/앱에서 중요함.
<img width="454" height="198" alt="image" src="https://github.com/user-attachments/assets/ecb6e61e-e0ab-4afb-bbc5-c786e56d0cc4" />

### 만족감/자기보고 지표
: 사용자의 감정/인식 파악 방법. 주로 5단계인 Likert Scale / 7단계 의미미분법 척도 등으로 수치화 후 평가
<img width="446" height="166" alt="Screenshot 2026-12-16 at 11 15 31" src="https://github.com/user-attachments/assets/9c978c00-bb6a-42e3-b255-573f985622af" />

### NPS vs. SUS
- NPS(Net Promoter Score): 순고객추천지수
- SUS(System Usability Scale): 자기보고 지표&결합 및 비교 지표

<img width="446" height="223" alt="Screenshot 2026-12-16 at 11 16 51" src="https://github.com/user-attachments/assets/2477ca16-e6d8-428f-92c0-3459732cab37" />

## 시나리오 별 UX 매트릭
### 거래 완료
: 사용자가 구매, 등록, 설정 등 핵심 태스크를 성공적으로 완료하는 과정을 측정
<img width="446" height="192" alt="image" src="https://github.com/user-attachments/assets/54fea476-38a3-4a45-bc44-64dff1cd15e4" />

### 프로덕트 비교
: 경쟁사와 어떻게 다른지 / 이전 버전 대비 어떻게 달라졌는지 비교. 비교를 통해 제품의 강점, 약점, 이전보다 개선되었는지 파악 가능
<img width="446" height="212" alt="image" src="https://github.com/user-attachments/assets/14683c07-3445-440f-bfc6-84a14b417da0" />

### 제품 사용빈도 평가
: 프로덕트가 사용하기 쉽고, 효율성이 높은지 평가
<img width="446" height="154" alt="Screenshot 2026-12-16 at 13 27 44" src="https://github.com/user-attachments/assets/da78461c-6b3d-421f-b141-99bd0b5670b1" />

### 네비게이션/정보 구조(IA) 평가
: 사용자가 원하는 것을 쉽고 빠르게 찾을 수 있고, 사용자가 어느 지점에 있는지, 사용 가능 옵션이 무엇인지 평가
<img width="446" height="115" alt="Screenshot 2026-12-16 at 13 29 08" src="https://github.com/user-attachments/assets/d4660bba-4921-408e-9b40-9aa31f38f8b8" />

### 인지도 향상
: 시각적 디자인, 레이블링, 배치 등이 눈에 띄지 않거나 사용되지 않는 기능에 대한 인식을 평가
<img width="446" height="187" alt="image" src="https://github.com/user-attachments/assets/b2f0a1ff-4a0d-4c70-b87f-036e3725c8ce" />

> **주의:** 해당 요소를 알아차리는지는 단독으로 평가 X (기억력 측정 / 히트맵을 보조로) -> 왜냐면 행동/말이 다를 수 있기 떄문에

### 문제 발견
: 문제를 발견하는 평가 (참가자가 아닌 내부에서 테스트를 진행할 수 있음)
<img width="446" height="64" alt="Screenshot 2026-12-16 at 13 31 23" src="https://github.com/user-attachments/assets/8ca2e572-7ae3-48cd-98e6-6c366211cd02" />

> **주의:** 이 때, 환경은 기기 종류, 위치, 나이 등
> (절대적인 평가는 이뤄지기 어렵기 때문에 (거의 불가능) 환경까지 기록하는 것이 중요!

### 핵심 기능의 사용성 극대화
: 핵심 기능의 사용성을 올리기 위해 진행 (성과를 사용자 목표와 비교해 측정하는 것이 중요. 목표 달성을 하지 못한 경우엔 재설계가 필요.)
<img width="446" height="98" alt="image" src="https://github.com/user-attachments/assets/2b6bbeef-41ef-49ee-a47b-447233237574" />

### 전반적인 사용자의 긍정적인 경험
: 프로덕트가 사용자에게 어떤 경험을 주는지 평가
<img width="446" height="170" alt="image" src="https://github.com/user-attachments/assets/f4fab9ee-4168-4448-8efe-01850987d169" />

### 미묘한 변화의 영향 평가
: 프로덕트 중 변경된 한 요소(배치, 시각적 대비 등 시각적 디자인/UX 라이팅 등 비시각적 요소)에 대한 평가; 주로 A/B Testing을 통해 해결
<img width="446" height="96" alt="image" src="https://github.com/user-attachments/assets/987f27b3-1515-4dd2-86fe-2130426110c3" />

### 대체 시안 비교
: 둘 이상의 시안을 비교하는 것 (주로 개발 전 초기 단계에 수행)
<img width="446" height="106" alt="Screenshot 2026-12-16 at 13 36 52" src="https://github.com/user-attachments/assets/a3bd82d9-a83f-462c-ab18-2c57914e9604" />

## 시나리오 별 UX 요약
<img width="1692" height="574" alt="image" src="https://github.com/user-attachments/assets/ea6fdf30-27dd-4669-9dc6-5a680a6455d5" />

# 12/15/2026
## 1. 검증 활용/사례
## 방법 고르는 기준
### 1) 얻고 싶은 것
: 알고 싶은게 "말 vs. 행동" OR "왜 vs. 얼마나" 인지에 따라 사용할 검증 방법이 달라짐
<img width="464" height="233" alt="Screenshot 2026-12-15 at 10 23 37" src="https://github.com/user-attachments/assets/3099da78-90be-4c2a-8089-64b6cc76e8ae" />

### 2) 시점별 검증 방법
: 시안이 있기 전, 후, 출시한 후에 확인할 수 있는 것이 달라 검증 방법도 달라짐
<img width="477" height="170" alt="image" src="https://github.com/user-attachments/assets/ae2214f6-e990-469f-9fbc-a6407fb1bb58" />

### 검증 방법 고르기 표
<img width="487" height="178" alt="image" src="https://github.com/user-attachments/assets/3e4fb487-f972-4c96-99d9-d7c3081467dd" />

> **주의:** 사용자 심층 인터뷰/FGI/UT와 같이 소수 참가자를 모집하는 경우, 정확한 타깃 사용자 그룹/대상을 처음부터 정확히 모집하는 것이 중요.

## 실제 사례 1: 토스 (대출 찾기)
: 로그로 문제 정의 => 문구 3가지 비교해 해결책 고르기
<img width="670" height="283" alt="image" src="https://github.com/user-attachments/assets/3cad69e9-d672-43b2-9759-01c7a5f41264" />

> **TIP:** 사용자 멘탈모델(UX 정의: 자연스럽게 "이걸 누르면 다음은 이렇겠지"하고 떠올리는 것)의 정확성을 높이는 방법으로 고름

> **TIP:** 보통 실무에서는 인터뷰 & 로그처럼 로그를 자연스럽게 포함하는 방법을 자주 씀

## 실제 사례 2: 당근 키워드 알림
: 실험 없이 버튼 위치를 바꿨다가 지표가 떨어짐 (문제 정의) => A/B 테스트로 다시 고르기
<img width="668" height="283" alt="image" src="https://github.com/user-attachments/assets/014148da-7777-40eb-a1cf-60dc7692a029" />

## 실제 사례 3: 강남언니 시술 평가 사용성 테스트
: 사용자의 말&행동으로 막히는 곳 찾음 (문제 정의) => 고친 시안을 같은 태스크로 다시 사용성 테스트
(이후 나아진 시안을 앱에 배포 후, 목표한 지표대로 개선된 걸 확인)
<img width="668" height="235" alt="Screenshot 2026-12-15 at 10 49 11" src="https://github.com/user-attachments/assets/234699d9-9a5e-441c-a31b-8da6bf29a7fb" />

### 3 사례 비교
: 문제를 찾는 방법과 해결책을 확인하는 방법을 이어서 쓰기
<img width="668" height="148" alt="image" src="https://github.com/user-attachments/assets/ca2a56f7-7281-4969-b3a4-7a4986a0f116" />

> **TIP:** "어디서" -> 숫자
>
> **TIP:** "왜" -> 관찰/말

## 2. AI로 검증 설계 후 시안 만들기
## AI로 검증 설계하기
### AI vs. 사람 (역할)
: AI는 초안을 빨리 씀 // 사람은 가설과 맞는지 확인함
<img width="494" height="205" alt="Screenshot 2026-12-15 at 13 46 54" src="https://github.com/user-attachments/assets/cd5f92ce-f78a-4cb9-9ce0-a9bf367f3d1d" />

- 사전 질문: 사용자에게 검증 미션/태스크를 진행하기 전 물어보는 질문
- 사후 질문: 사용자에게 검증 미션/태스크를 진행 후 한 행동/생각에 대해 물어보는 질문

### AI 초안 검토 체크리스트 (4가지)
1. 가설과 잘 이어지나?
   : 가설에 나온 행동을 시키도록 하는 절차인지 꼼꼼히 확인
2. 태스크에 방법이 숨어 있지 않나?
   : 버튼 이름, 위치 등을 중간에 알려주면 UT등의 사용성 효과를 정확히 판단할 수 없음
3. 성공 기준을 눈으로 볼 수 있나?
   : 느낌대신 행동으로 나타날 수 있게 (e.g., 편하다고 느낀다 {X})
4. 실제로 겪을 만한 상황인가?
   : 참여자가 평소에 하는 일이어야 함 (e.g., 쿠폰을 안 쓰는 사람에게 쿠폰 태스크를 줌 {X})

> **주의:** 1, 4번 기준은 **맥락**을 정확히 전달해야 최상의 검증 방법 결과를 낳을 수 있음.

## UT 시나리오
### 시나리오 필수 사항
- 가상 상황 (사용자에게 **맥락**을 주는 것과 동일; 왜 이 일을 하는지 알려주기)
- 태스크 (**해야할 일**; 방법을 알려주진 X)
- 성공 기준 (**관찰자가 판단**할 수 있도록; 무엇을 보면/하면 성공인지 명확히하기)

<img width="600" height="218" alt="Screenshot 2026-12-15 at 14 01 22" src="https://github.com/user-attachments/assets/c3c4fe7e-4ecb-4c38-b714-b44e8c577271" />

### 좋은 UT 태스크(테스트 사용자 과업)
- 해결 방법 알리지 않기
- 행동이 아닌 의견
- 고친 태스크

<img width="599" height="214" alt="Screenshot 2026-12-15 at 14 06 14" src="https://github.com/user-attachments/assets/5d761062-b812-471a-9629-54130b0834ed" />

> **TIP:** 좋은 태스크는 목표만 주고, 방법은 참여자에게 맡김

> **TIP:** UT로 **비교**를 할 수 있어야 함 (e.g., 기존 시안과 비교 / 경쟁사 화면과 비교 등)

## 검증용 시안
- 완벽한 화면 X, 가설을 확인할 부분만 보여도 O

### 시안 체크리스트
1. 가설의 "무엇을 하면"이 화면에 보임 (필요한 기능이 화면에 있음)
2. 태스크를 시작하고 끝낼 수 있도록 (시작 -> 끝 이어지는 플로우 있음)
3. 실제와 같은 문구와 숫자를 씀 (e.g., "쿠폰 2장" / "최대 5,000원 할인")

### 시안 만드는 2가지 방법
- 캡처에 덧그리기 (실제 서비스 화면 캡처 -> 바꿀 부분만 흰 사각형으로 가리기 -> 새 요소와 문구 덮어올리기)
- 기존 화면 고치기 (비슷한 화면 가져오기(UI키트) -> 요소를 옮기고 문구 바꾸기 -> 필요 없는 부분 지우기)

<img width="489" height="190" alt="Screenshot 2026-12-15 at 14 45 25" src="https://github.com/user-attachments/assets/ae7fffe0-935d-407f-8e17-c827c0a70b10" />

> **TIP:** 마지막엔 클릭으로 잇기! (시작 화면, 끝 화면 2장 준비 -> Prototype 트랜지션 적용 -> Present로 미리보기)

# 12/14/2026
## 1. 검증 전략(가설 확인)

## 주요 용어 복습
<img width="655" height="201" alt="image" src="https://github.com/user-attachments/assets/cc041596-8431-41cc-8eb2-90a5dc4dfa0c" />

## 가설 이후 검증
: 가설을 세웠으면, **작게 만들고**, **측정**하고, **회고**하기
1. 만들기(Build): 확인할 수 있을 만큼만 작게 만들기
2. 측정하기(Measure): 정해 둔 지표를 사람들의 반응을 숫자와 행동으로 보기
3. 회고하기(Learn): 가설이 맞았는지 판단 후, 계속 갈지 방향을 바꿀지 정하기
> **TIP:** 빠른 작업 속도를 위해 **작게** 만드는 것이 중요함

### 전체 절차
1. 리서치
2. 문제정의
3. 가설
4. 시안
5. 검증

> **TIP:** 페르소나 -> 가설까지 한 줄로 이어져야함! (중간에 대상/논리/근거가 바뀌면 안됨)

더블다이아몬드 내 과정
: **Develop(개발)** 의 **Ideate(발상)** 단계. 가설 수립 및 검증 계획

### 검증은 언제 할까?
: 디자인 전 / 후 둘 다 다른 의도로 가능
- 디자인 전 (Pain point 파악하기)
  - 인터뷰, 설문 (이 문제를 실제로 겪는지)
  - FGI (6-8명을 모아 한 주제로 이야기를 나누도록)
- 디자인 후 (직접 만든 디자인의 적합성을 묻는 세션)
  - 사용성 테스트 (UT) (시안을 직접 써 보게 하고 막히는 곳을 보기)
  - A/B 테스트 (화면 2개를 나눠 보여주고, 결과를 비교하기)

## 자주 쓰는 검증 방법

### A/B 테스트
: 사용자를 A/B 2그룹으로 나눠서 서로 다른 디자인/기능을 보여 주고, 전환율/클릭률/리텐션 같은 KPI 차이를 비교
서비스 배포 후 실험 툴(e.g., Optimizely, VWO 등)과 분석 툴(GA4 등)을 연동해서 트래픽을 나눠서 진행함.

> 예:
>
> <img width="566" height="251" alt="Screenshot 2026-12-14 at 13 29 15" src="https://github.com/user-attachments/assets/8f1f7473-aef2-4dd8-b2b3-6f24c96da0f8" />

### 클릭맵/히트맵
: 사용자가 어디를 클릭/터치/스크롤 했는지 색으로 보여줌으로 어떤 UI가 눈길을 끌고, 어디를 그냥 지나치는지 알 수 있음.
서비스 배포 후 추적 툴(e.g., Hotjar, Crazy Egg 등)을, 프로토타입 단계에서는 Figma and Maze를 연동.

### 로그/이벤트
: 로그인/클릭/검색/장바구니 담기 같은 행동을 이벤트로 정해 두고, 시간/횟수/사용자 그룹별로 나눠서 확인함.
서비스 배포 후 데이터 툴 (e.g., Amplitude, Mixpanel, Firebase, GA4 등)을 연동하거나, SQL로 로그를 분석하기(e.g., BigQuery 등)

### 사용자 설문조사
: 많은 사용자에게 같은 질문을 던져, 인식/만족도/선호도를 알아봄. 객관식 응답은 퍼센트로 (정량).
- 객관식 응답 -> 숫자/% (정량)
- 주관식 응답 -> 행동/트리거(계기)/Hotjar 등
설문 툴(e.g., Google Forms/Typeform 등), 프로토타입 테스트(e.g., Figma, Maze), 서비스 안 설문(Hotjar 등)
> **TIP:** 사용성 테스트는 정걍/정성 관찰 가능

### 사용자 심층 인터뷰:
사용자 1명과 1:1로 대화하며 행동한 이유&맥락, 감정을 깊게 듣기
인터뷰 가이드(질문지)를 만든 뒤, 대면/화상(e.g., Zoom, Google Meet)으로 진행하고, 녹음/전사(Alt) 후 분석하기

### FGI(포커스 그룹 인터뷰)
: 6~8명 정도를 한자리에 모아 한 주제로 이야기를 나누는 그룹 인터뷰. 양한 의견이 빨리 나오지만, 목소리 큰 사람 쪽으로 의견이 쏠릴 수 있음.

### 사용성 테스트
: 프로토타입/실제 서비스를 사용자가 직접 써보게 하고, 막히는 곳 관찰. 성공율/소요 시간 같은 UX 지표 정량을관찰과 발화로 정성을 함께 볼 수 있음.
출시 전후 대면 테스트로 하거나, 프로토타입 원격 테스트(e.g., Figma, Maze)

> **TIP:** 사용성 테스트는 정걍/정성 둘 다 관찰 가능
> **주의:** 사용자 테스트 ≠ 사용성 테스트

## 검증 전략
### 영향도 - 노력도(시간/인력/자원) 매트릭스 (Impact—Effort Matrix)
: 영향/효과 큼 + 필요한 노력 적음 ==> 최적의 가설 (가장 먼저 테스트 해 볼 가설 고를 때 유용)
<img width="647" height="288" alt="image" src="https://github.com/user-attachments/assets/10ce7d81-902a-49ff-bbfd-f6e0b75470fd" />

> **주의:** 실현 가능성을 먼저 확인 후 후보로 둘지 판단하기!

### (사용자) 근거/증거 강도
<img width="647" height="288" alt="image" src="https://github.com/user-attachments/assets/acba3098-8c9a-493f-8153-1e54d86af40b" />

> **TIP:** 말보단 **행동**! 한 번보단 **여러 번**!

## 알고 싶은 것에 따라 달라지는 방법/얻는 증거
<img width="673" height="232" alt="Screenshot 2026-12-14 at 13 57 48" src="https://github.com/user-attachments/assets/f4eff06e-bdca-4b08-94ec-9fa54dd9ca31" />

> 예:
>
> <img width="403" height="292" alt="image" src="https://github.com/user-attachments/assets/ef854847-27b6-4989-9c67-8c141c231efb" />
