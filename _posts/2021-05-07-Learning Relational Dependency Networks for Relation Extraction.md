---
title:  "Learning Relational Dependency Networks for Relation Extraction paper review"
excerpt: "‘김 씨는 서울에서 태어났다’와 ‘김 씨는 서울에 산다’에는 같은 두 개체가 나온다. 관계 추출기는 두 문장 속 서울이 각각 출생지인지 거주지인지 판별해야 한다. 지식베이스에 이미 있는 사실을 학습에 가져올 때 이 구별이 특히 중요하다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - Deep learning
  - Relation Extraction
last_modified_at: 2021-05-07T08:06:00-05:00
mathjax: true
field: nlp
header:
  image: /assets/images/paper-2021-05-07/f1-p1.png
  teaser: /assets/images/paper-2021-05-07/f1-p1.png
  image_description: "Figure 1 · 원문과 외부 데이터베이스에서 관계 후보를 만들고 조언을 반영하는 학습 과정"
  caption: "[원문 Figure 1 · PDF 1쪽](https://arxiv.org/pdf/1607.00424v1#page=1)"
---

[원문 PDF · 1607.00424v1](https://arxiv.org/pdf/1607.00424v1)

‘김 씨는 서울에서 태어났다’와 ‘김 씨는 서울에 산다’에는 같은 두 개체가 나온다. 관계 추출기는 두 문장 속 서울이 각각 출생지인지 거주지인지 판별해야 한다. 지식베이스에 이미 있는 사실을 학습에 가져올 때 이 구별이 특히 중요하다.

## 지식베이스에서 얻은 레이블을 얼마나 믿을까

<span id="introduction"></span><span id="knowledge-base-population-kbp-란"></span><span id="pipeline"></span><span id="features"></span><span id="labeling"></span>문장에서 함께 등장하는 두 개체를 지식베이스와 연결하면 사람이 문장을 모두 읽지 않아도 학습 후보를 만들 수 있다. 대신 지식베이스의 관계가 해당 문장에도 드러난다는 보장은 없다. 이 연구는 문장 특징, 외부 지식, 사람이 준 규칙을 결합해 이 잡음을 줄일 방법을 찾는다.

![Figure 1 · 원문과 외부 데이터베이스에서 관계 후보를 만들고 조언을 반영하는 학습 과정](https://momozzing.github.io/assets/images/paper-2021-05-07/f1-p1.png)

*[원문 Figure 1 · PDF 1쪽](https://arxiv.org/pdf/1607.00424v1#page=1) — 원문과 외부 데이터베이스에서 관계 후보를 만들고 조언을 반영하는 학습 과정.*

## 관계 하나를 알면 다른 관계도 쉬워질까

<span id="relational-dependency-networks-rdn"></span><span id="human-advice"></span><span id="joint-learning"></span>관계 의존 네트워크(RDN)는 다른 관계와 관찰된 특징을 조건으로 각 관계의 확률을 추정한다. 예를 들어 한 사람이 어떤 기관에 소속된다는 단서는 그 사람의 직책을 추정할 때 쓸 수 있다. 저자들은 각 관계를 따로 학습하는 IL과 관계 간 단서를 함께 쓰는 JL을 비교한다.

![Table 6 · 관계별 독립 학습과 공동 학습 비교](https://momozzing.github.io/assets/images/paper-2021-05-07/t6-p5.png)

*[원문 Table 6 · PDF 5쪽](https://arxiv.org/pdf/1607.00424v1#page=5) — 관계별 독립 학습과 공동 학습 비교.*

공동 학습에서 14개 관계 중 8개에서 ROC AUC가 올랐다. 종교는 0.72에서 0.79로 올랐지만 나이는 0.93으로 같았고, 다른 이름은 0.91에서 0.75로 내려갔다. 관계 사이에 연결이 있어도 그 연결이 항상 유용한 정보가 되지는 않는다.

## 사람이 준 규칙의 효과

<span id="experiments---weak-supervision"></span><span id="experiments---joint-learning"></span><span id="experiments---word2vec"></span><span id="experiments---human-advice"></span><span id="experiments"></span><span id="conclusion"></span>약한 감독 실험은 예시 150개를 사용한 조건이다. 사람이 조언을 추가한 실험에서는 AUC 차이가 ±0.02 안에 머물렀고, 재현율이 내려간 관계도 14개 중 7개였다. 드문 관계를 놓치는 비용이 크다면 전체 평균과 함께 그 관계의 재현율부터 살펴야 한다.

![Table 9 · Relation Factory와 RDN을 관계별로 비교한 결과](https://momozzing.github.io/assets/images/paper-2021-05-07/t9-p6.png)

*[원문 Table 9 · PDF 6쪽](https://arxiv.org/pdf/1607.00424v1#page=6) — Relation Factory와 RDN을 관계별로 비교한 결과.*
