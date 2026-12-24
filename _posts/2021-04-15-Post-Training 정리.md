---
title:  "[paper review] Post-Training References 정리"
excerpt: "논문마다 post-training이라는 말을 쓰는 위치가 다르다. 학습이 끝난 모델에서 어떤 가중치를 다시 갱신하는지, 다음에 보여 주는 데이터에 정답이 붙어 있는지부터 구분해 봤다."
categories:
  - Paper review
tags:
  - Study
  - NLP
  - Deep learning
  - summary
last_modified_at: 2021-04-15T08:06:00-05:00
mathjax: true
field: nlp
header:
  image: /assets/images/paper-2021-04-15/f1-p4.png
  teaser: /assets/images/paper-2021-04-15/f1-p4.png
  image_description: "Figure 1 · BERT-PT에서 리뷰 말뭉치와 독해 데이터가 들어가는 단계"
  caption: "[원문 Figure 1 · PDF 4쪽](https://arxiv.org/pdf/1904.02232v2#page=4)"
---

[BERT-PT 원문](https://aclanthology.org/N19-1242/)

논문마다 post-training이라는 말을 쓰는 위치가 다르다. 학습이 끝난 모델에서 어떤 가중치를 다시 갱신하는지, 다음에 보여 주는 데이터에 정답이 붙어 있는지부터 구분해 봤다.

## **Post Training in Deep Learning with Last Kernel**

<span id="마지막-층을-다시-맞추는-경우"></span>[Moreau와 Audiffren의 Last Kernel](https://arxiv.org/abs/1611.04499)은 앞쪽 층이 입력의 표현을 이미 만들었다고 본다. 그 표현을 고정한 채 마지막 층의 예측기를 다시 최적화한다. 여기서 추가 학습의 대상은 마지막 층이다.

## **Stanford neural machine translation systems for spoken language domains**

<span id="번역기를-특정-말투에-익숙하게-만드는-경우"></span>뉴스 문장으로 배운 번역기를 강연 자막에 쓰면 긴 문장을 끊는 위치와 구어체 표현이 달라진다. [Luong과 Manning의 IWSLT 시스템](https://aclanthology.org/2015.iwslt-evaluation.11/)은 강연을 번역할 때 학습 데이터의 말투와 실제로 번역할 문장의 말투가 얼마나 가까운지 살펴볼 수 있는 사례다.

## **Domain specialization: a post-training domain adaptation for Neural Machine Translation**

[Servan 등의 도메인 특화 연구](https://arxiv.org/abs/1612.06141)는 넓은 범위의 말뭉치로 학습한 번역기에 목표 분야의 데이터를 추가로 학습시킨다. 두 번역 연구를 함께 읽을 때는 추가 데이터의 분야와 번역 방향을 먼저 확인할 만하다.

## **BERT Post-Training for Review Reading Comprehension and Aspect-based Sentiment Analysis**

### 리뷰 문체와 독해를 함께 학습하는 과정

<span id="리뷰-문체와-질문에-답하는-법을-함께-익히기"></span>[Xu 등의 BERT-PT](https://aclanthology.org/N19-1242/)는 ‘배터리가 오래간다’에서 평가 대상이 무엇인지 찾는 문제를 다룬다. 리뷰의 표현을 익히는 학습에는 도메인 리뷰를, 질문에 답하는 구간을 찾는 학습에는 SQuAD를 사용한다. 두 신호를 함께 주는 단계가 post-training이다.

![Figure 1 · BERT-PT에서 리뷰 말뭉치와 독해 데이터가 들어가는 단계](https://momozzing.github.io/assets/images/paper-2021-04-15/f1-p4.png)

*[원문 Figure 1 · PDF 4쪽](https://arxiv.org/pdf/1904.02232v2#page=4) — BERT-PT에서 리뷰 말뭉치와 독해 데이터가 들어가는 단계.*

### 리뷰에서 질문의 답을 찾는 실험

그다음 SemEval 데이터로 세부 과제를 학습한다. 리뷰에서 질문의 답을 찾는 독해 F1을 보면 노트북에서 BERT 54.72와 BERT-PT 64.51, 식당에서 58.76과 73.08이다. 이 차이는 두 종류의 추가 학습을 모두 거친 결과다. 도메인 학습만의 기여가 궁금할 때는 같은 표의 중간 행을 읽어야 한다.

![Table 4 · 노트북과 식당 리뷰의 질문에 답하는 독해 실험](https://momozzing.github.io/assets/images/paper-2021-04-15/t4-p9.png)

*[원문 Table 4 · PDF 9쪽](https://arxiv.org/pdf/1904.02232v2#page=9) — 노트북과 식당 리뷰의 질문에 답하는 독해 실험.*

### 평가 대상을 뽑을 때도 독해 학습이 중요할까

반면 리뷰에서 평가 대상 자체를 뽑는 과제에서는 노트북 F1이 79.28에서 84.26, 식당은 74.10에서 77.97로 바뀐다. 노트북의 경우 리뷰 문체만 추가로 익힌 BERT-DK가 독해만 익힌 BERT-MRC보다 앞선다.

![Table 5 · 리뷰에서 평가 대상을 추출한 결과](https://momozzing.github.io/assets/images/paper-2021-04-15/t5-p9.png)

*[원문 Table 5 · PDF 9쪽](https://arxiv.org/pdf/1904.02232v2#page=9) — 리뷰에서 평가 대상을 추출한 결과.*

## **An Effective Domain Adaptive Post-Training Method for BERT in Response Selection**

<span id="상담-대화에서-가져갈-기준"></span>[Whang 등의 응답 선택 연구](https://arxiv.org/abs/1908.04812)는 Ubuntu와 Advising 각각의 말뭉치에 모델을 적응시킨 뒤 주어진 대화에 알맞은 다음 응답을 고르게 한다. 상담 시스템에서 같은 방법을 검토한다면 내부 용어를 익히는 데 쓸 로그와 정답 후보를 고르는 데 쓸 레이블을 먼저 나누겠다. 두 데이터를 구별해야 개선이 어디서 왔는지 설명할 수 있다.
