---
title:  "[paper review] A Survey of Large Language Models"
excerpt: "언어 모델이 커지면서 달라진 것 중 하나는 과제를 알려 주는 방식이다. 같은 분류 문제도 예전에는 분류기를 따로 학습시켰고, 지금은 입력에 몇 개의 사례를 넣어 답하게 할 수 있다. 이 글에서는 서베이의 언어 모델 계보, 학습 자원 배분과 사용법에 초점을 맞춘다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - Large Language Model
  - Deep learning

last_modified_at: 2023-06-05T08:06:00-05:00
mathjax: true
# classes: wide
toc: true
toc_sticky: true
field: llm
header:
  image: /assets/images/paper-2023-06-05/f3-p9.png
  teaser: /assets/images/paper-2023-06-05/f3-p9.png
  image_description: "Figure 3 · 서베이에 수록된 주요 언어 모델의 발표 시점"
  caption: "[원문 Figure 3 · PDF 9쪽](https://arxiv.org/pdf/2303.18223v19#page=9)"
---

[원문 PDF · 2303.18223v19](https://arxiv.org/pdf/2303.18223v19)

## **1. Introduction**

언어 모델이 커지면서 달라진 것 중 하나는 과제를 알려 주는 방식이다. 같은 분류 문제도 예전에는 분류기를 따로 학습시켰고, 지금은 입력에 몇 개의 사례를 넣어 답하게 할 수 있다. 이 글에서는 서베이의 언어 모델 계보, 학습 자원 배분과 사용법에 초점을 맞춘다.

<span id="다음-단어-예측에서-과제-수행까지"></span><span id="a-survey-of-large-language-models-논문-리뷰"></span><span id="introduction"></span><span id="background-for-llm"></span>통계 언어 모델은 관찰한 단어열의 빈도로 다음 단어를 예측했다. 신경망 언어 모델은 유사한 단어의 표현을 공유하면서 관찰하지 못한 조합에도 확률을 배분한다. 사전 학습 언어 모델에 이르면 여러 과제가 같은 표현에서 출발한다.

![Figure 2 · 서베이가 언어 모델의 발전을 네 세대로 구분한 기준](https://momozzing.github.io/assets/images/paper-2023-06-05/f2-p2.png)

*[원문 Figure 2 · PDF 2쪽](https://arxiv.org/pdf/2303.18223v19#page=2) — 서베이가 언어 모델의 발전을 네 세대로 구분한 기준.*

## **2. Overview**

여기서 큰 모델의 쓰임을 이해하는 한 가지 방법은 과제를 바꿀 때 무엇을 다시 학습해야 하는지 보는 것이다. 예를 들어 리뷰의 긍정과 부정을 나누는 일을 주제 분류로 바꿨을 때, 입력 예시만 교체할 수 있다면 새 레이블을 시험하는 비용이 줄어든다.

### 계산 예산을 모델 크기와 학습량에 어떻게 나눌까

<span id="계산-예산은-모델과-데이터에-나뉜다"></span><span id="overview"></span>모델의 파라미터 수를 늘리는 데 계산을 다 쓰면 충분한 토큰을 학습하지 못할 수 있다. 서베이 2.1절에서 소개한 Chinchilla의 결론은 계산량이 늘어날 때 모델 크기와 학습 토큰 수를 비슷한 비율로 늘리라는 것이다. 추론 요구량이 큰 서비스에서는 학습 후 한 번의 응답에 드는 비용도 따로 따져야 한다.

![Figure 3 · 서베이에 수록된 주요 언어 모델의 발표 시점](https://momozzing.github.io/assets/images/paper-2023-06-05/f3-p9.png)

*[원문 Figure 3 · PDF 9쪽](https://arxiv.org/pdf/2303.18223v19#page=9) — 서베이에 수록된 주요 언어 모델의 발표 시점.*

### 예시와 지시가 모델에 전달되는 시점

<span id="technical-evolution-of-gpt-series-models"></span>문맥 내 학습에서는 입력에 예시를 넣는다. 지시 튜닝에서는 여러 과제의 지시와 답을 학습 데이터로 사용해 가중치를 갱신한다. 풀이 과정을 예시로 주는 방법은 둘 중 어느 단계에서도 쓸 수 있다. 세 방법을 비교할 때는 예시를 언제 보여 줬는지와 답을 만드는 데 사용한 토큰 수를 함께 봐야 한다.

![Figure 4 · GPT 계열에서 사전 학습과 과제 제시 방법이 달라진 흐름](https://momozzing.github.io/assets/images/paper-2023-06-05/f4-p9.png)

*[원문 Figure 4 · PDF 9쪽](https://arxiv.org/pdf/2303.18223v19#page=9) — GPT 계열에서 사전 학습과 과제 제시 방법이 달라진 흐름.*

## **3. Resources of LLMs**

앞서 본 모델을 직접 시험할 때는 먼저 어떤 형태로 모델을 이용할 수 있는지 확인해야 한다. [서베이 3절](https://arxiv.org/pdf/2303.18223v19#page=11)은 내려받을 수 있는 체크포인트와 API를 구분하고, 사전 학습에 쓰는 말뭉치와 미세 조정에 쓰는 데이터셋을 따로 정리한다.

가령 공개한 모델로 분류 실험을 반복하려면 모델과 토크나이저를 불러오는 라이브러리, 실제로 사용한 체크포인트와 예시가 필요하다. 사전 학습까지 재현하려면 여기에 학습 자료의 구성과 분산 학습 환경이 더해진다. 같은 모델 이름을 보고도 필요한 자원이 달라지는 지점이다.

<span id="llm-resources"></span>이 글은 2023년에 처음 작성했다. 서베이가 여러 차례 갱신돼, 이번에 그림과 절 번호는 **arXiv v19**에 맞췄다. 연표는 해당 판본이 다룬 범위를 보여 준다.
