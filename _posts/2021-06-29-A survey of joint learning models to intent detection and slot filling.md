---
title:  "Joint learning for intent, slot-filling References 정리"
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

‘오늘 저녁 7시에 모모찡으로 세 명 예약해 줘.’ 식당을 예약하려는 의도와 시간, 장소, 인원이라는 슬롯을 한 문장에서 읽을 수 있다. 이때 ‘모모찡’이 가게 이름이라는 판단은 예약이라는 의도와 어떻게 연결될까?

## 문장 하나에 붙는 두 종류의 정답

<span id="intent-detection"></span><span id="slot-filling"></span>의도는 대개 발화 전체에 붙는 레이블이다. 슬롯은 각 단어가 어떤 값의 시작인지, 그 값의 일부인지 표시한다. 같은 문장 안에서 전체 의미와 단어별 경계를 동시에 찾아야 한다. 아래 영화 검색 예시는 이 두 정답을 나란히 보여 준다.

![Table 1 · Weld 등의 서베이에 실린 영화 검색 발화의 의도와 토큰별 슬롯](https://momozzing.github.io/assets/images/paper-2021-06-29/t1-p1.png)

*[원문 Table 1 · PDF 1쪽](https://arxiv.org/pdf/2101.08091v3#page=1) — Weld 등의 서베이에 실린 영화 검색 발화의 의도와 토큰별 슬롯.*

## 두 예측이 정보를 나누는 방식

<span id="statistical-based"></span><span id="recursive-neural-networks"></span>두 모델을 순서대로 실행하면 첫 모델이 ‘검색’으로 잘못 분류한 순간 뒤의 모델은 예약 인원을 놓치기 쉽다. 공동 모델은 어느 단계에서든 두 과제가 표현이나 예측 결과를 나눠 쓰게 한다.

초기 TriCRF는 토큰과 슬롯, 문장 의도를 서로 다른 수준에서 연결했다. 이후에는 문맥을 읽는 신경망을 공유하거나, 문장 전체에서 얻은 의도 정보를 각 단어의 슬롯을 고를 때 다시 주는 방법이 등장했다. 구체적인 계산은 [Slot-Gate 리뷰](/paper%20review/Slot-gate/)에서 이어 본다.

![Table 4 · 공동 학습 연구에서 특징과 모델이 달라진 흐름](https://momozzing.github.io/assets/images/paper-2021-06-29/t4-p5.png)

*[원문 Table 4 · PDF 5쪽](https://arxiv.org/pdf/2101.08091v3#page=5) — 공동 학습 연구에서 특징과 모델이 달라진 흐름.*

## 예약 한 건이 제대로 처리됐는지 확인하기

<span id="recurrent-neural-networks"></span>위 문장에서 ‘예약’을 맞혀도 ‘세 명’을 놓치면 바로 예약하기 어렵다. 모델을 비교할 때는 의도 정확도, 슬롯 F1과 함께 둘을 한꺼번에 맞힌 문장의 비율을 본다. 특히 서비스에서 인원과 날짜 중 어떤 값을 잘못 뽑았는지 남겨 두면, 다음에 수집할 학습 사례를 고르기 쉽다.
