---
title:  "[paper review] Semi-supervised Named Entity Recognition in noisy-text"
excerpt: "트윗에서 apple을 보면 과일과 회사 중 어느 쪽인지 어떻게 구별할까? 대소문자가 흔들리고 문맥도 짧다. 이 연구는 사람이 이름을 표시한 문장과 표시하지 않은 트윗을 함께 활용해 단서가 부족한 경우를 다룬다."
categories:
  - Paper review
tags:
  - Study
  - NLP
  - Deep learning
  - NER
last_modified_at: 2021-04-26T08:06:00-05:00
mathjax: true
field: nlp
header:
  image: /assets/images/paper-2021-04-26/f2-p8.png
  teaser: /assets/images/paper-2021-04-26/f2-p8.png
  image_description: "Figure 2 · SI 모델이 학습한 개체명 레이블 사이의 전이 가중치"
  caption: "[원문 Figure 2 · PDF 8쪽](https://aclanthology.org/W16-3927.pdf#page=8)"
---

[원문 PDF · W16-3927](https://aclanthology.org/W16-3927.pdf)

## **1. Introduction**

트윗에서 apple을 보면 과일과 회사 중 어느 쪽인지 어떻게 구별할까? 대소문자가 흔들리고 문맥도 짧다. 이 연구는 사람이 이름을 표시한 문장과 표시하지 않은 트윗을 함께 활용해 단서가 부족한 경우를 다룬다.

<span id="어떤-이름이-자주-나오는가"></span><span id="introduction"></span><span id="data"></span>이름을 찾는 문제에는 두 단계가 있다. 먼저 한 이름이 어느 토큰부터 어디까지인지 찾고, 그다음 사람·회사·장소 등 유형을 붙인다. 드물게 등장하는 유형에는 비슷한 문맥에서 본 다른 단어가 도움이 될 수 있다.

## **2. Data**

학습 자료는 트윗 2,394건에 등장하는 개체명 1,499개다. 연구진은 주최 측이 제공한 두 개발 세트를 합쳐 트윗 1,420건에서 특징의 조합을 비교했다. 유형별로 예시가 얼마나 고르게 분포하는지는 아래 그림에서 볼 수 있다.

![Figure 1 · 트위터 개체명 데이터의 유형별 분포](https://momozzing.github.io/assets/images/paper-2021-04-26/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://aclanthology.org/W16-3927.pdf#page=2) — 트위터 개체명 데이터의 유형별 분포.*

## **3. Feature Engineering**

<span id="레이블이-없는-문장에서-가져온-단서"></span>기본 단서는 토큰의 모양과 앞뒤 단어다. 여기에 개체명 사전과 같은 문맥에 자주 나타나는 단어들의 군집을 더한다. 예를 들어 새로 등장한 밴드 이름이 이미 알려진 밴드와 비슷한 위치에 반복해서 나오면 그 군집이 분류기의 입력이 된다.

## **4. NER classification algorithm**

각 토큰에 어떤 레이블을 붙일지 결정하는 모델은 선형 연쇄 조건부 무작위장(CRF)이다. 이 모델은 현재 단어의 특징과 이웃한 두 레이블이 이어질 때의 가중치를 함께 고려해 문장 전체의 레이블을 고른다.

이름의 경계를 학습했는지는 레이블 사이의 전이로도 볼 수 있다. 여러 단어로 된 개체명의 시작(B)이나 중간(I)에서 곧장 이름 바깥(O)으로 넘어가는 전이는 대체로 낮은 가중치를 받는다. 반대로 한 단어로 끝난 이름(U) 뒤에 O가 나오는 것은 자연스럽다.

![Figure 2 · SI 모델이 학습한 개체명 레이블 사이의 전이 가중치](https://momozzing.github.io/assets/images/paper-2021-04-26/f2-p8.png)

*[원문 Figure 2 · PDF 8쪽](https://aclanthology.org/W16-3927.pdf#page=8) — SI 모델이 학습한 개체명 레이블 사이의 전이 가중치.*

## **5. Results**

### 특징을 하나씩 더할 때 개발 세트에서 달라진 점

Table 3은 개발 세트에서 특징을 하나씩 누적한 실험이다. 열을 따라가면 10개 유형 기준 F1이 41.6에서 WCCC를 더한 뒤 41.0으로 내려가고, WRFTC를 넣으면 43.3으로 오른다. 이어 GF와 RSFD를 차례로 더하면 40.9와 40.0이다. 각 열에는 이전 특징들이 남아 있다.

![Table 3 · 특징을 순차적으로 추가했을 때 개발 세트에서 얻은 점수](https://momozzing.github.io/assets/images/paper-2021-04-26/t3-p7.png)

*[원문 Table 3 · PDF 7쪽](https://aclanthology.org/W16-3927.pdf#page=7) — 특징을 순차적으로 추가했을 때 개발 세트에서 얻은 점수.*

### 테스트 문장을 미리 읽은 조건에서 얻은 점수

<span id="평가-시점에-미리-본-정보"></span><span id="result"></span>공유 과제에서 보고한 47.3은 열 가지 개체 유형을 구별한 테스트 F1이다. TDTE 조건에서는 테스트 문장 자체도 레이블을 가린 채 특징을 만드는 데 사용했다. 새 글이 실시간으로 들어오는 서비스라면 미래의 문장을 미리 모아 둘 수 없다.

![Table 2 · 공유 과제 테스트 결과와 데이터 사용 범위](https://momozzing.github.io/assets/images/paper-2021-04-26/t2-p6.png)

*[원문 Table 2 · PDF 6쪽](https://aclanthology.org/W16-3927.pdf#page=6) — 공유 과제 테스트 결과와 데이터 사용 범위.*

## **6. Discussion and conclusion**

레이블이 드문 상황에서는 군집과 단어 표현, 정제한 사전을 함께 쓰는 방식이 초기 모델보다 나았다. 개별 특징을 보탠 단계마다 점수가 오르지는 않았고, 어느 시점의 텍스트까지 학습에 쓸 수 있는지도 결과에 영향을 준다.

[TwitterNER 코드](https://github.com/napsternxg/TwitterNER)로 실험을 재현한다면 먼저 날짜를 기준으로 데이터를 나누고, 기준일 전에 나온 글로만 군집을 만들겠다. 이렇게 해야 생소한 이름을 처음 본 날에도 효과가 있는지 알 수 있다.
