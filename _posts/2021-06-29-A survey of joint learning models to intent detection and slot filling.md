---
title:  "[paper review] A survey of joint intent detection and slot-filling models in natural language understanding"
excerpt: "‘오늘 저녁 7시에 모모찡으로 세 명 예약해 줘.’ 식당을 예약하려는 의도와 시간, 장소, 인원이라는 슬롯을 한 문장에서 읽을 수 있다. 이때 ‘모모찡’이 가게 이름이라는 판단은 예약이라는 의도와 어떻게 연결될까?"
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - TOD
  - Dialog system
  - Slot-filling
  - intent detection
last_modified_at: 2021-06-29T08:06:00-05:00
mathjax: true
field: dialog
header:
  image: /assets/images/paper-2021-06-29/t4-p5.png
  teaser: /assets/images/paper-2021-06-29/t4-p5.png
  image_description: "Table 4 · 공동 학습 연구에서 특징과 모델이 달라진 흐름"
  caption: "[원문 Table 4 · PDF 5쪽](https://arxiv.org/pdf/2101.08091v3#page=5)"
---

[Weld 등의 공동 학습 서베이](https://arxiv.org/pdf/2101.08091v3)

## **1. Introduction**

‘오늘 저녁 7시에 모모찡으로 세 명 예약해 줘.’ 식당을 예약하려는 의도와 시간, 장소, 인원이라는 슬롯을 한 문장에서 읽을 수 있다. 이때 ‘모모찡’이 가게 이름이라는 판단은 예약이라는 의도와 어떻게 연결될까?

<span id="문장-하나에-붙는-두-종류의-정답"></span><span id="intent-detection"></span><span id="slot-filling"></span>의도는 대개 발화 전체에 붙는 레이블이다. 슬롯은 각 단어가 어떤 값의 시작인지, 그 값의 일부인지 표시한다. 같은 문장 안에서 전체 의미와 단어별 경계를 동시에 찾아야 한다. 아래 영화 검색 예시는 이 두 정답을 나란히 보여 준다.

![Table 1 · Weld 등의 서베이에 실린 영화 검색 발화의 의도와 토큰별 슬롯](https://momozzing.github.io/assets/images/paper-2021-06-29/t1-p1.png)

*[원문 Table 1 · PDF 1쪽](https://arxiv.org/pdf/2101.08091v3#page=1) — Weld 등의 서베이에 실린 영화 검색 발화의 의도와 토큰별 슬롯.*

## **2. Overview of the literature**

이 서베이는 한 문장에 의도를 붙이는 연구와 단어마다 슬롯을 붙이는 연구가 어떤 방식으로 만났는지 따라간다. 두 과제를 따로 풀 때 쓰는 단서를 먼저 살펴보면, 공동 모델이 어떤 정보를 주고받아야 하는지 보인다.

## **3. Intent Detection**

예약 예문에서 ‘예약해 줘’는 사용자가 원하는 행동을 알려 준다. 같은 식당 이름과 시간이 등장해도 ‘예약을 취소해 줘’로 끝나면 다른 행동을 골라야 한다. 의도 분류기는 이처럼 발화 전체를 보고 요청의 종류를 정한다.

## **4. Slot filling**

인원과 시간은 각각 어디에서 시작해 어디까지 이어지는지도 알아야 한다. ‘저녁 7시’를 하나의 시간 표현으로 읽으려면 뒤따르는 단어가 같은 값에 속하는지 판단해야 한다. 슬롯을 채우는 문제를 토큰별 레이블의 순서로 다루는 이유다.

## **5. Joint intent and slot models**

### 의도 분류의 오류가 슬롯 예측으로 번지는 과정

<span id="두-예측이-정보를-나누는-방식"></span><span id="statistical-based"></span><span id="recursive-neural-networks"></span>두 모델을 순서대로 실행하면 첫 모델이 ‘검색’으로 잘못 분류한 순간 뒤의 모델은 예약 인원을 놓치기 쉽다. 공동 모델은 어느 단계에서든 두 과제가 표현이나 예측 결과를 나눠 쓰게 한다.

### 두 과제가 정보를 나누는 세 가지 방식

초기 TriCRF는 토큰과 슬롯, 문장 의도를 서로 다른 수준에서 연결했다. 이후에는 문맥을 읽는 신경망을 공유하거나, 문장 전체에서 얻은 의도 정보를 각 단어의 슬롯을 고를 때 다시 주는 방법이 등장했다. 구체적인 계산은 [Slot-Gate 리뷰](/paper%20review/Slot-gate/)에서 이어 본다.

![Table 4 · 공동 학습 연구에서 특징과 모델이 달라진 흐름](https://momozzing.github.io/assets/images/paper-2021-06-29/t4-p5.png)

*[원문 Table 4 · PDF 5쪽](https://arxiv.org/pdf/2101.08091v3#page=5) — 공동 학습 연구에서 특징과 모델이 달라진 흐름.*

## **6. Data sets**

항공편 문의를 모은 ATIS에서 출발지와 도착지는 모두 도시 이름으로 나타날 수 있다. 여러 종류의 요청을 모은 SNIPS에서는 어떤 업무를 요청했는지에 따라 찾을 슬롯의 종류도 달라진다. 두 데이터셋은 의도와 슬롯의 관계를 서로 다른 상황에서 시험한다.

## **7. Evaluation metrics**

<span id="예약-한-건이-제대로-처리됐는지-확인하기"></span><span id="recurrent-neural-networks"></span>위 문장에서 ‘예약’을 맞혀도 ‘세 명’을 놓치면 바로 예약하기 어렵다. 모델을 비교할 때는 의도 정확도, 슬롯 F1과 함께 둘을 한꺼번에 맞힌 문장의 비율을 본다. 특히 서비스에서 인원과 날짜 중 어떤 값을 잘못 뽑았는지 남겨 두면, 다음에 수집할 학습 사례를 고르기 쉽다.

## **8. Experimental Setup**

논문마다 검증용 발화를 나누는 방법이 다르다. 정해진 테스트 세트를 한 번 평가한 연구도 있고 데이터를 다섯 묶음이나 열 묶음으로 나눠 번갈아 평가한 연구도 있다. 표에서 가까운 두 점수가 같은 문장들에서 나온 것인지부터 확인해야 한다.

## **9. Performance summary**

[서베이의 Table 9](https://arxiv.org/pdf/2101.08091v3#page=27)는 ATIS와 SNIPS에서 보고한 슬롯 F1, 의도 정확도, 문장 단위 의미 정확도를 나란히 놓는다. 앞의 두 값만 보고한 연구에서는 한 문장에서 두 예측이 함께 맞았는지 알 수 없다. 표의 빈칸이 중요한 이유다.

## **10. Critical Discussion and Conclusions**

두 과제가 정보를 주고받는다는 말에는 같은 인코더를 쓰는 경우와 의도 예측값을 슬롯 예측에 직접 넘기는 경우가 함께 들어간다. 예약 예문으로 돌아가 보면, 첫 경우에는 두 과제가 문장을 어떻게 읽었는지, 두 번째 경우에는 ‘예약’이라는 판단이 ‘세 명’의 해석을 바꿨는지 살펴볼 수 있다.
