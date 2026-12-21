---
title:  "Proxy tuning Paper review"
excerpt: "큰 언어 모델의 가중치를 바꿀 수 없어도 다음 토큰의 점수를 읽을 수 있다면, 작은 모델이 지시 학습으로 배운 변화를 빌릴 수 있을까? Proxy-tuning은 이 변화를 토큰별 점수 차이로 표현한다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - Large Language Model

last_modified_at: 2024-02-04T08:06:00-05:00
mathjax: true
# classes: wide
toc: true
toc_sticky: true
field: llm
header:
  image: /assets/images/paper-2024-02-04/f2-p8.png
  teaser: /assets/images/paper-2024-02-04/f2-p8.png
  image_description: "Figure 2 · 보정 강도를 바꿨을 때 TruthfulQA에서 정보성과 사실성이 움직이는 방향"
  caption: "[원문 Figure 2 · PDF 8쪽](https://arxiv.org/pdf/2401.08565v4#page=8)"
---

[원문 PDF · 2401.08565v4](https://arxiv.org/pdf/2401.08565v4)

큰 언어 모델의 가중치를 바꿀 수 없어도 다음 토큰의 점수를 읽을 수 있다면, 작은 모델이 지시 학습으로 배운 변화를 빌릴 수 있을까? Proxy-tuning은 이 변화를 토큰별 점수 차이로 표현한다.

## 작은 모델 두 개에서 얻은 차이

<span id="introduction"></span><span id="proxy-tuning"></span>같은 입력을 작은 기본 모델과 지시 학습 모델에 넣는다. 두 모델의 로짓을 빼면 지시 학습 후 어떤 토큰의 점수가 더 높아졌는지 알 수 있다. 큰 기본 모델의 로짓에 이 차이를 α배만큼 더하고 다음 토큰을 고른다. 생성한 토큰은 세 모델이 다음 단계에서 함께 읽는다.

![Figure 1 · 큰 기본 모델의 예측에 작은 모델 두 개의 로짓 차이를 더하는 과정](https://momozzing.github.io/assets/images/paper-2024-02-04/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2401.08565v4#page=2) — 큰 기본 모델의 예측에 작은 모델 두 개의 로짓 차이를 더하는 과정.*

이 방식은 세 모델의 토큰을 서로 대응시킬 수 있어야 한다. 또 매 단계 로짓을 사용하므로 완성된 답변 문자열만 받는 API로 같은 절차를 구현하기는 어렵다.

## 논문에서 말하는 88%의 분모

저자들은 70B에서 기본 모델과 Llama 2-Chat 사이의 성능 격차를 평균적으로 88%, 13B에서는 91% 메웠다고 보고한다. 예를 들어 기본 모델의 점수가 10이고 목표 모델이 20이라면 격차의 88%를 메운 점수는 18.8이다.

![Table 2 · 작은 7B 모델 쌍으로 13B와 70B 모델의 출력을 조정한 결과](https://momozzing.github.io/assets/images/paper-2024-02-04/t2-p4.png)

*[원문 Table 2 · PDF 4쪽](https://arxiv.org/pdf/2401.08565v4#page=4) — 작은 7B 모델 쌍으로 13B와 70B 모델의 출력을 조정한 결과.*

AlpacaFarm의 70B 승률은 기본 모델 3.7%, Proxy-tuning 88.0%, 직접 튜닝한 Chat 90.4%다. 이 열의 88.0%는 우연히 앞의 격차 회복률과 숫자가 같다. GSM에서는 32.0%와 51.8%로 차이가 더 남는다.

## 어느 답변을 좋다고 채점했는가

<span id="results"></span><span id="conclusion"></span>TruthfulQA의 자유 응답에서 정확하면서 정보를 주는 답의 비율은 70B 기준 85.1%로 Chat의 79.6%보다 높다. 반면 객관식 정확도는 59.2%와 68.3%로 순서가 뒤집힌다. α를 조절할 때도 조심스럽게 대답하면서 정보량이 줄지 않는지 함께 봐야 한다.

![Figure 2 · 보정 강도를 바꿨을 때 TruthfulQA에서 정보성과 사실성이 움직이는 방향](https://momozzing.github.io/assets/images/paper-2024-02-04/f2-p8.png)

*[원문 Figure 2 · PDF 8쪽](https://arxiv.org/pdf/2401.08565v4#page=8) — 보정 강도를 바꿨을 때 TruthfulQA에서 정보성과 사실성이 움직이는 방향.*
