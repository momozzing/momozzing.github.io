---
title:  "[paper review] Preview, Attend and Review: Schema-Aware Curriculum Learning for Multi-Domain Dialog State Tracking"
excerpt: "발화에 ‘금요일’이 그대로 나오는 예시와 ‘아까 말씀하신 날로 해 주세요’라는 예시를 처음부터 섞어 학습하면 어떨까? SaCLog는 대화 상태 추적기가 쉬운 사례부터 배우고 틀린 유형을 다시 풀도록 학습 순서를 설계한다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - TOD
  - Dialog system
  - DST
  - Dialog State Tracking
last_modified_at: 2021-08-26T08:06:00-05:00
mathjax: true
field: dialog
header:
  image: /assets/images/paper-2021-08-26/f2-p3.png
  teaser: /assets/images/paper-2021-08-26/f2-p3.png
  image_description: "Figure 2 · 스키마 사전 학습과 커리큘럼, 오답 기반 데이터 증강의 연결"
  caption: "[원문 Figure 2 · PDF 3쪽](https://arxiv.org/pdf/2106.00291v1#page=3)"
---

[원문 PDF · 2106.00291v1](https://arxiv.org/pdf/2106.00291v1)

## **1. Introduction**

발화에 ‘금요일’이 그대로 나오는 예시와 ‘아까 말씀하신 날로 해 주세요’라는 예시를 처음부터 섞어 학습하면 어떨까? SaCLog는 대화 상태 추적기가 쉬운 사례부터 배우고 틀린 유형을 다시 풀도록 학습 순서를 설계한다.

<span id="대화의-난이도는-어디서-오나"></span><span id="introduction"></span><span id="curriculum-구조를-활용한다"></span><span id="schema-구조를-활용한다"></span>[TripPy](/paper%20review/TripPy/)는 발화에서 직접 값을 찾거나 대화 상태의 다른 값을 참조할 수 있다. 발화가 짧아도 참조할 이전 턴이 많으면 어렵다. 아래 예시에서 새 조건이 드러난 위치와 이전 상태가 필요한 위치를 비교해 보면 차이가 보인다.

![Figure 1 · 명시된 값과 앞선 대화가 필요한 값의 차이](https://momozzing.github.io/assets/images/paper-2021-08-26/f1-p1.png)

*[원문 Figure 1 · PDF 1쪽](https://arxiv.org/pdf/2106.00291v1#page=1) — 명시된 값과 앞선 대화가 필요한 값의 차이.*

## **2. Problem Formulation**

한 턴의 변화를 적을 때는 이번에 새로 나온 값만 기록하면 된다. 대화 전체의 상태를 적으려면 앞서 정한 값 중 여전히 유효한 것도 남겨야 한다. 예컨대 지역은 그대로 두고 날짜만 바꾼 사용자의 요청은 두 기준에서 정답이 다르다.

## **3. Schema-Aware Curriculum Learning**

<span id="define"></span><span id="model-architecture"></span><span id="예습하고-순서대로-배우고-틀린-사례로-돌아가기"></span><span id="curriculum-module"></span><span id="difficulty-scorer"></span><span id="training-scheduler"></span><span id="preview-module"></span><span id="review-module"></span>예습 단계에서는 스키마에 있는 슬롯과 값의 관계를 미리 익힌다. 본 학습에서는 규칙으로 계산한 난이도와 모델이 실제로 겪은 어려움을 이용해 학습 데이터를 점진적으로 늘린다. 복습 단계에서는 틀린 예시의 값이나 대화를 바꿔 비슷한 문제를 다시 만나게 한다.

![Figure 2 · 스키마 사전 학습과 커리큘럼, 오답 기반 데이터 증강의 연결](https://momozzing.github.io/assets/images/paper-2021-08-26/f2-p3.png)

*[원문 Figure 2 · PDF 3쪽](https://arxiv.org/pdf/2106.00291v1#page=3) — 스키마 사전 학습과 커리큘럼, 오답 기반 데이터 증강의 연결.*

## **4. Experiments**

### 같은 구현에서 학습 순서와 복습 효과 구분하기

<span id="무엇을-기준으로-얼마나-올랐을까"></span><span id="experiment"></span><span id="data"></span><span id="evaluation"></span><span id="result"></span>원래 TripPy의 논문 수치 55.29%와 이 연구가 다시 구현한 TripPy의 58.17% 사이에는 이미 차이가 있다. 같은 구현에서 SaCLog를 추가했을 때 JGA가 60.61%가 됐으므로, 직접 비교할 차이는 **2.44%p**다.

![Table 2 · 같은 구현에서 커리큘럼과 복습 여부를 바꾼 제거 실험](https://momozzing.github.io/assets/images/paper-2021-08-26/t2-p4.png)

*[원문 Table 2 · PDF 4쪽](https://arxiv.org/pdf/2106.00291v1#page=4) — 같은 구현에서 커리큘럼과 복습 여부를 바꾼 제거 실험.*

복습을 생략한 행은 60.19%다.

### CoCoAug와의 작은 격차를 어떻게 읽을까

다른 증강 기법인 CoCoAug의 보고치는 60.53%로 전체 모델과 0.08%p 차이다. SaCLog의 표준편차가 0.31%p라는 점까지 보면 두 방법의 순위를 확정하기 어렵다.

![Table 1 · MultiWOZ 2.1과 WOZ 2.0의 공동 정확도](https://momozzing.github.io/assets/images/paper-2021-08-26/t1-p4.png)

*[원문 Table 1 · PDF 4쪽](https://arxiv.org/pdf/2106.00291v1#page=4) — MultiWOZ 2.1과 WOZ 2.0의 공동 정확도.*

## **5. Related Work**

기계 번역과 독해에서도 쉬운 예시부터 어려운 예시로 넘어가는 학습 순서를 연구해 왔다. 대화 상태 추적에서는 문장 길이만으로 난이도를 가늠하기 어렵다. ‘거기로 해 줘’ 같은 짧은 요청도 이전 대화에서 참조 대상을 찾아야 하기 때문이다.

## **6. Conclusion**

SaCLog는 학습 전에는 가능한 슬롯과 값을 보여 주고, 학습 중에는 예시를 주는 순서를 바꾸고, 학습 뒤에는 모델이 자주 틀린 유형에 연습을 집중한다. 효과를 비교할 때는 같은 상태 추적기를 같은 구현으로 학습한 결과가 기준이 된다.

<span id="conclusion"></span>실무에서는 오답을 반복해서 보여 주기 전에 정답 레이블부터 확인하겠다. 틀린 날짜를 정답으로 기록한 한 건을 여러 번 증강하면 모델이 같은 오류를 더 강하게 배울 수 있다.
