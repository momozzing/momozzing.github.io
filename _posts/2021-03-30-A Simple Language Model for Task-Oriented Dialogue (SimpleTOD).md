---
title:  "[paper review] A Simple Language Model for Task-Oriented Dialogue"
excerpt: "호텔을 잘 추천한 챗봇이 예약 날짜를 틀리면 어디서 문제가 생겼을까? SimpleTOD는 대화에서 읽은 조건과 선택한 행동, 실제 답변을 한 줄로 이어 생성한다. 답변을 거꾸로 따라가며 어느 시점에 날짜가 바뀌었는지 확인할 수 있다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - TOD
  - Dialog system
  - Deep learning

last_modified_at: 2021-03-30T08:06:00-05:00
mathjax: true
field: dialog
header:
  image: /assets/images/paper-2021-03-30/f2-p5.png
  teaser: /assets/images/paper-2021-03-30/f2-p5.png
  image_description: "Figure 2 · 학습용 시퀀스에 들어가는 발화자 표시와 구간별 시작·종료 토큰"
  caption: "[원문 Figure 2 · PDF 5쪽](https://arxiv.org/pdf/2005.00796v4#page=5)"
---

[원문 PDF · 2005.00796v4](https://arxiv.org/pdf/2005.00796v4)

## **1. Introduction**

호텔을 잘 추천한 챗봇이 예약 날짜를 틀리면 어디서 문제가 생겼을까? SimpleTOD는 대화에서 읽은 조건과 선택한 행동, 실제 답변을 한 줄로 이어 생성한다. 답변을 거꾸로 따라가며 어느 시점에 날짜가 바뀌었는지 확인할 수 있다.

<span id="대화를-읽고-다음에-쓸-내용을-정하는-법"></span><span id="introduction"></span>기존 목적 지향 대화 시스템은 상태 추적기에서 사용자의 요구를 정리하고, 정책 모듈에서 행동을 결정한 뒤, 자연어 생성기에서 문장을 만든다. SimpleTOD는 이 경계들을 토큰으로 표시한다. GPT-2 계열의 언어 모델이 지금까지 읽은 토큰을 조건으로 다음 토큰을 예측할 때, 어떤 종류의 정보를 써야 하는지도 그 표시로 배운다.

![Figure 1 · 기존 대화 모듈을 하나의 생성 순서에 대응시킨 SimpleTOD](https://momozzing.github.io/assets/images/paper-2021-03-30/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2005.00796v4#page=2) — 기존 대화 모듈을 하나의 생성 순서에 대응시킨 SimpleTOD.*

## **2. Related Work**

대화 상태를 추적하는 모델은 사용자가 원하는 조건을 얼마나 정확히 기록했는지로 평가할 수 있다. 한편 응답을 생성하는 모델은 그 조건으로 찾은 정보를 사용자에게 잘 전달했는지로 평가한다. 저자들은 두 단계에 같은 언어 모델을 썼을 때 각 단계의 성능과 대화 전체의 성과를 함께 살펴봤다.

## **3. Methods**

<span id="model-architecture"></span>가령 ‘북쪽에 있는 싼 호텔’을 찾다가 ‘금요일부터 이틀’이라고 덧붙이면 지역과 가격 조건을 유지하면서 체크인 날짜와 숙박 일수를 추가해야 한다. 이렇게 매 턴 누적한 조건이 대화 상태다. 개념이 낯설다면 [TOD와 DST 정리](https://momozzing.github.io/study/TOD,-DST/)부터 읽어도 좋다.

<span id="training-objective"></span><span id="경계-토큰-하나가-결과를-바꾼다"></span>입력에서 사용자와 시스템 발화를 구분하고 각 구간의 끝을 알려 주면, 생성된 내용 중 어디까지를 검색 조건으로 읽을지 정할 수 있다. Figure 2를 따라가면 대화 이력에 이어 상태, DB 결과, 행동, 응답이 놓인다.

![Figure 2 · 학습용 시퀀스에 들어가는 발화자 표시와 구간별 시작·종료 토큰](https://momozzing.github.io/assets/images/paper-2021-03-30/f2-p5.png)

*[원문 Figure 2 · PDF 5쪽](https://arxiv.org/pdf/2005.00796v4#page=5) — 학습용 시퀀스에 들어가는 발화자 표시와 구간별 시작·종료 토큰.*

## **4. Experimental Results and Discussion**

### 한 턴의 대화 상태를 모두 맞힌 비율

<span id="data"></span><span id="상태를-맞히는-것과-예약을-끝내는-것"></span><span id="experiment"></span><span id="result"></span>MultiWOZ에는 대화 10,438개가 있다. 이 연구는 다섯 도메인의 도메인·슬롯 30쌍을 평가한다. 한 턴의 모든 상태 값이 맞아야 정답으로 세는 Joint Accuracy는 MultiWOZ 2.1에서 레이블 정제 전 55.72%, 표준 정제 후 55.76%다. 저자가 일부 오류를 추가로 바로잡은 57.47%는 별도 조건이다.

![Table 1 · MultiWOZ 2.1의 상태 추적 성능과 레이블 정제 조건](https://momozzing.github.io/assets/images/paper-2021-03-30/t1-p7.png)

*[원문 Table 1 · PDF 7쪽](https://arxiv.org/pdf/2005.00796v4#page=7) — MultiWOZ 2.1의 상태 추적 성능과 레이블 정제 조건.*

### DB 조회가 응답 성공률을 바꿀까

응답까지 생성하는 MultiWOZ 2.0에서는 필요한 대상을 찾았는지(Inform), 요청 정보를 모두 제공했는지(Success), 표현이 정답과 얼마나 겹치는지(BLEU)를 함께 본다. 동적으로 DB를 조회한 행은 Success 69.7, DB 결과 입력을 생략한 행은 70.1이다.

![Table 2 · 검색 결과를 제공하는 방식에 따른 응답 생성 평가](https://momozzing.github.io/assets/images/paper-2021-03-30/t2-p8.png)

*[원문 Table 2 · PDF 8쪽](https://arxiv.org/pdf/2005.00796v4#page=8) — 검색 결과를 제공하는 방식에 따른 응답 생성 평가.*

## **5. Analysis and Further Discussion**

[Table 4의 제거 실험](https://arxiv.org/pdf/2005.00796v4#page=9)에서 User와 System 열은 발화자를 표시하는 토큰을 뜻한다. 두 구분 토큰과 종료 토큰을 모두 뺀 설정의 공동 정확도는 16.79%, 모두 넣으면 55.76%였다. 대화 내용이 같아도 파서가 경계를 찾지 못하면 그 턴 전체를 틀릴 수 있다.

![Table 4 · 발화자와 구간 끝을 표시하는 토큰을 하나씩 뺀 경우의 성능](https://momozzing.github.io/assets/images/paper-2021-03-30/t4-p9.png)

*[원문 Table 4 · PDF 9쪽](https://arxiv.org/pdf/2005.00796v4#page=9) — 발화자와 구간 끝을 표시하는 토큰을 하나씩 뺀 경우의 성능.*

## **6. Conclusion**

SimpleTOD에서는 상태 추적과 행동 선택, 응답 생성이 모두 앞에 나온 토큰을 읽고 다음 토큰을 쓰는 문제로 이어진다. 한 모델로 세 단계를 학습하면서도 생성된 상태와 행동을 따로 읽을 수 있는 이유는 학습할 때부터 각 구간의 경계를 표시했기 때문이다.

## **7. Broader Impact**

저자들은 정형화된 요청을 자동으로 처리하면 여러 웹페이지나 전화 안내를 거치는 시간을 줄일 수 있다고 본다. 반대로 예외 처리가 필요한 사용자에게는 사람과 직접 이야기하는 편이 더 빠를 수 있다.

<span id="conclusion"></span>실서비스에서 이 결과를 적용할 때는 실제 예약 가능 여부를 별도로 검사해야 한다. 벤치마크의 답변에 올바른 속성이 등장하는 것과 그 시각에 실제 객실이 남아 있는 것은 서로 다른 검증 문제다.
