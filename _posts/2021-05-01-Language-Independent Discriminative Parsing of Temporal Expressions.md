---
title:  "[paper review] Language-Independent Discriminative Parsing of Temporal Expressions"
excerpt: "‘이번 주 금요일’이라는 표현을 일정에 넣으려면 정확히 몇 월 며칠인지 정해야 한다. 같은 말을 듣고도 기준 날짜가 바뀌면 답이 달라진다. 이 논문은 문장에서 시간 표현의 위치가 주어졌을 때 그 표현을 표준 시간 값으로 바꾸는 과정을 다룬다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - Deep learning
  - Semantic Parsing
last_modified_at: 2021-05-01T08:06:00-05:00
mathjax: true
field: nlp
header:
  image: /assets/images/paper-2021-05-01/f2-p6.png
  teaser: /assets/images/paper-2021-05-01/f2-p6.png
  image_description: "Figure 2 · Friday of this week를 작은 시간 연산으로 분해한 파스 트리"
  caption: "[원문 Figure 2 · PDF 6쪽](https://aclanthology.org/P13-1009.pdf#page=6)"
---

[원문 PDF · P13-1009](https://aclanthology.org/P13-1009.pdf)

## **1. Introduction**

<span id="introduction"></span>‘이번 주 금요일’이라는 표현을 일정에 넣으려면 정확히 몇 월 며칠인지 정해야 한다. 같은 말을 듣고도 기준 날짜가 바뀌면 답이 달라진다. 이 논문은 문장에서 시간 표현의 위치가 주어졌을 때 그 표현을 표준 시간 값으로 바꾸는 과정을 다룬다.

## **2. Related Work**

앞선 연구에서도 시간 표현을 작은 단위로 나누고 이들을 조합하는 문법을 사용했다. 이 논문은 문법을 단순화하면서, 같은 표현을 여러 방식으로 해석했을 때 어떤 후보를 먼저 고를지 학습하는 데 더 많은 단서를 쓴다.

## **3. Temporal Representation**

<div class="paper-anchor"><span id="model"></span><span id="1번째"></span><span id="비어-있는-날짜를-채우는-기준"></span></div>

‘11월 27일’에는 연도가 없고 ‘금요일’에는 어떤 주인지가 없다. 저자들은 반복되는 시간의 배열(Sequence), 구체적인 구간(Range), 길이(Duration)를 구별한다. 반복되는 후보 중 어느 하나를 선택하려면 기준 시각이 필요하다.

![Figure 1 · 반복되는 후보를 기준 시각과 연결해 날짜 구간으로 좁히는 과정](https://momozzing.github.io/assets/images/paper-2021-05-01/f1-p3.png)

*[원문 Figure 1 · PDF 3쪽](https://aclanthology.org/P13-1009.pdf#page=3) — 반복되는 후보를 기준 시각과 연결해 날짜 구간으로 좁히는 과정.*

## **4. Learning**

<div class="paper-anchor"><span id="2번째"></span><span id="한-문장을-여러-방식으로-해석하기"></span></div>

‘이번 주 금요일’을 처리한다고 해 보자. 우선 기준 시각이 속하는 주를 찾고, 그 안에서 금요일을 고른다. 파서는 단어와 연산을 연결한 트리들을 만들고 학습한 점수로 후보의 순서를 정한다. 같은 값에 도달하는 트리가 여러 개일 수 있어 최종 날짜가 맞는지와 중간 구조가 자연스러운지를 나누어 볼 수 있다.

![Figure 2 · Friday of this week를 작은 시간 연산으로 분해한 파스 트리](https://momozzing.github.io/assets/images/paper-2021-05-01/f2-p6.png)

*[원문 Figure 2 · PDF 6쪽](https://aclanthology.org/P13-1009.pdf#page=6) — Friday of this week를 작은 시간 연산으로 분해한 파스 트리.*

## **5. Evaluation**

### 시간의 유형과 실제 날짜를 얼마나 맞혔을까

<span id="dataset"></span><span id="형식을-맞혀도-날짜는-틀릴-수-있다"></span><span id="result"></span><span id="conclusion"></span>영어 TempEval-2에서 이 시스템의 유형 정확도는 0.91, 값 정확도는 0.76이다. SUTime은 각각 0.94와 0.71이다. 어느 지표를 선택하느냐에 따라 두 시스템의 순서가 달라진다.

![Table 3 · 영어 시간 표현의 유형과 정규화한 값을 따로 채점한 결과](https://momozzing.github.io/assets/images/paper-2021-05-01/t3-p7.png)

*[원문 Table 3 · PDF 7쪽](https://aclanthology.org/P13-1009.pdf#page=7) — 영어 시간 표현의 유형과 정규화한 값을 따로 채점한 결과.*

### 언어와 기준 시각이 바뀌면 생기는 오류

언어가 바뀌면 성능도 달라진다. Table 5의 값 정확도는 이탈리아어 0.38, 프랑스어 0.35, 한국어 0.42다. 또 기사에서는 발행 시각과 기자가 인용한 말의 시점이 다를 수 있다. 일정 서비스에서도 전달받은 메시지의 ‘내일’을 해석할 때 원문 작성 시각부터 확인해야 하는 이유다.

## **6. Conclusion**

시간 표현의 위치를 알고 있어도 기준 시각을 잘못 잡으면 결과가 달라진다. 이 실험에서 평가한 범위는 주어진 표현을 날짜나 기간으로 바꾸는 단계까지다. 문장 속에서 어느 단어가 시간 표현인지 찾는 단계는 따로 평가해야 한다.
