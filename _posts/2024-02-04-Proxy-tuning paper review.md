---
title:  "[paper review] Tuning Language Models by Proxy"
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

## **1. Introduction**

<span id="introduction"></span>큰 언어 모델의 가중치를 바꿀 수 없어도 다음 토큰의 점수를 읽을 수 있다면, 작은 모델이 지시 학습으로 배운 변화를 빌릴 수 있을까? Proxy-tuning은 이 변화를 토큰별 점수 차이로 표현한다.

## **2. Method**

<span id="작은-모델-두-개에서-얻은-차이"></span><span id="proxy-tuning"></span>같은 입력을 작은 기본 모델과 지시 학습 모델에 넣는다. 두 모델의 로짓을 빼면 지시 학습 후 어떤 토큰의 점수가 더 높아졌는지 알 수 있다. 큰 기본 모델의 로짓에 이 차이를 α배만큼 더하고 다음 토큰을 고른다. 생성한 토큰은 세 모델이 다음 단계에서 함께 읽는다.

![Figure 1 · 큰 기본 모델의 예측에 작은 모델 두 개의 로짓 차이를 더하는 과정](https://momozzing.github.io/assets/images/paper-2024-02-04/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2401.08565v4#page=2) — 큰 기본 모델의 예측에 작은 모델 두 개의 로짓 차이를 더하는 과정.*

이 방식은 세 모델의 토큰을 서로 대응시킬 수 있어야 한다. 또 매 단계 로짓을 사용하므로 완성된 답변 문자열만 받는 API로 같은 절차를 구현하기는 어렵다.

## **3. Instruction-Tuning Experiments**

### 기본 모델과 대화 모델의 격차 회복률

<span id="results"></span><span id="논문에서-말하는-88의-분모"></span>저자들은 70B에서 기본 모델과 Llama 2-Chat 사이의 성능 격차를 평균적으로 88%, 13B에서는 91% 메웠다고 보고한다. 예를 들어 기본 모델의 점수가 10이고 목표 모델이 20이라면 격차의 88%를 메운 점수는 18.8이다.

![Table 2 · 작은 7B 모델 쌍으로 13B와 70B 모델의 출력을 조정한 결과](https://momozzing.github.io/assets/images/paper-2024-02-04/t2-p4.png)

*[원문 Table 2 · PDF 4쪽](https://arxiv.org/pdf/2401.08565v4#page=4) — 작은 7B 모델 쌍으로 13B와 70B 모델의 출력을 조정한 결과.*

### 승률 88%는 무엇을 뜻할까

AlpacaFarm의 70B 승률은 기본 모델 3.7%, Proxy-tuning 88.0%, 직접 튜닝한 Chat 90.4%다. 이 열의 88.0%는 우연히 앞의 격차 회복률과 숫자가 같다. GSM에서는 32.0%와 51.8%로 차이가 더 남는다.

## **4. Code Adaptation Experiments**

코드 생성 실험에서는 파이썬에 특화된 Code Llama 7B와 기본 Llama 2 7B 사이의 차이를 이용했다. Table 4에서 큰 기본 모델의 pass@10은 올라간다. 다만 작은 코드 모델을 단독으로 실행한 결과가 더 좋은 경우가 많다. 큰 모델을 추가하는 비용을 따질 때 필요한 비교다.

## **5. Task Finetuning Experiments**

TriviaQA와 GSM에서는 각 과제의 정답 예시로 학습한 7B 모델이 보정 방향을 정한다. Table 5에서 비교할 값은 큰 기본 모델의 점수, 보정한 점수, 같은 과제로 큰 모델 자체를 학습한 점수다. 마지막 두 점수의 차이로 직접 학습했을 때의 이득이 얼마나 남았는지 볼 수 있다.

## **6. Analysis**

<span id="어느-답변을-좋다고-채점했는가"></span><span id="conclusion"></span>TruthfulQA의 자유 응답에서 정확하면서 정보를 주는 답의 비율은 70B 기준 85.1%로 Chat의 79.6%보다 높다. 반면 객관식 정확도는 59.2%와 68.3%로 순서가 뒤집힌다. α를 조절할 때도 조심스럽게 대답하면서 정보량이 줄지 않는지 함께 봐야 한다.

![Figure 2 · 보정 강도를 바꿨을 때 TruthfulQA에서 정보성과 사실성이 움직이는 방향](https://momozzing.github.io/assets/images/paper-2024-02-04/f2-p8.png)

*[원문 Figure 2 · PDF 8쪽](https://arxiv.org/pdf/2401.08565v4#page=8) — 보정 강도를 바꿨을 때 TruthfulQA에서 정보성과 사실성이 움직이는 방향.*

## **7. Case Study: Proxy-Tuning GPT-3.5 for the Present**

최신 사건을 묻는 REALTIMEQA 실험에서 저자들은 질문마다 관련 기사 열 건을 검색해 작은 모델에 추가로 학습시켰다. 평가 질문에 필요한 기사를 미리 선별할 수 있었던 조건이다. 매일 들어오는 기사 전체를 학습했을 때도 같은 효과를 기대할 수 있는지는 별개다.

## **8. Related Work**

큰 모델의 일부 파라미터만 학습하는 방법도 계산 비용을 줄여 준다. 다만 모델이 API로만 제공된다면 그 파라미터를 바꾸기 어렵다. Proxy-tuning에서는 작은 모델을 학습하고, 큰 모델이 다음 토큰에 부여한 점수를 생성 시점에 조정한다.

## **9. Conclusion**

이 방법을 적용할 수 있는지는 모델이 어떤 정보를 돌려주는지에 달려 있다. 다음 토큰 후보의 점수를 얻을 수 있는지, 두 모델의 토큰을 대응시킬 수 있는지부터 확인해야 한다. 코드 생성처럼 작은 모델 혼자서도 잘 푸는 과제라면 그 모델의 점수가 먼저 비교할 기준이다.
