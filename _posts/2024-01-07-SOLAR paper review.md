---
title:  "[paper review] SOLAR 10.7B: Scaling Large Language Models with Simple yet Effective Depth Up-Scaling"
excerpt: "이미 학습한 32층 모델을 48층으로 늘릴 때 중간 층을 어떻게 연결할까? SOLAR 10.7B는 기존 가중치 일부를 반복해 깊이를 늘리고, 새로 맞닿은 층이 서로 익숙해지도록 추가 학습한다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - Large Language Model

last_modified_at: 2024-01-07T08:06:00-05:00
mathjax: true
# classes: wide
toc: true
toc_sticky: true
field: llm
header:
  image: /assets/images/paper-2024-01-07/f1-p2.png
  teaser: /assets/images/paper-2024-01-07/f1-p2.png
  image_description: "Figure 1 · 원래 층의 순서를 유지하면서 두 구간을 연결하는 DUS"
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2312.15166v3#page=2)"
---

[원문 PDF · 2312.15166v3](https://arxiv.org/pdf/2312.15166v3)

## **1. Introduction**

<span id="introduction"></span>이미 학습한 32층 모델을 48층으로 늘릴 때 중간 층을 어떻게 연결할까? SOLAR 10.7B는 기존 가중치 일부를 반복해 깊이를 늘리고, 새로 맞닿은 층이 서로 익숙해지도록 추가 학습한다.

## **2. Depth Up-Scaling**

<span id="두-복사본에서-여덟-층씩-덜어낸다"></span><span id="depth-up-scaling"></span><span id="base-model"></span><span id="depthwise-scaling"></span><span id="continued-pretraining"></span><span id="comparison-to-other-up-scaling-methods"></span>Depth Up-Scaling에서는 원래 모델을 두 벌 복사한다. 첫 번째에서는 마지막 여덟 층을, 두 번째에서는 처음 여덟 층을 덜어낸다. 각각 남은 24층을 이어 붙이면 입력에 가까운 층과 출력에 가까운 층은 한 번씩, 중간 구간은 두 번 지나간다.

![Figure 1 · 원래 층의 순서를 유지하면서 두 구간을 연결하는 DUS](https://momozzing.github.io/assets/images/paper-2024-01-07/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2312.15166v3#page=2) — 원래 층의 순서를 유지하면서 두 구간을 연결하는 DUS.*

새 모델에서는 이전에 만나지 않았던 층 사이로 은닉 상태가 전달된다. 이 이음새를 포함한 모델 전체에 추가 사전 학습을 진행한다. 따라서 깊이를 늘린 직후의 점수와 지시 학습, 선호 학습까지 끝낸 모델의 점수를 구별해야 한다.

## **3. Training Details**

층을 이어 붙인 뒤 추가 사전 학습을 마친 SOLAR 10.7B가 지시 학습의 출발점이다. 먼저 질문과 답변 쌍을 이용해 지시를 따르는 법을 학습한다. 그다음 같은 요청에 대해 선호도가 다른 답변을 비교하며 모델을 조정한다. 어떤 단계의 모델을 평가했는지에 따라 아래 표에서 읽어야 할 행이 달라진다.

## **4. Results**

### 여섯 과제 평균이 가리는 차이

<span id="main-results"></span><span id="evaluation"></span><span id="experimental-details"></span><span id="results"></span><span id="평균-7420의-안쪽"></span><span id="training-details"></span><span id="instruction-tuning"></span><span id="alignment-tuning"></span><span id="training-datasets"></span>Table 2에서 SOLAR 10.7B-Instruct의 여섯 평가 평균은 74.20, 사전 학습 Qwen 72B는 73.60이다. 개별 열에서는 Qwen의 MMLU가 77.37로 SOLAR의 66.21보다 높다. 두 모델이 거친 튜닝 과정도 다르다.

![Table 2 · 모델 규모와 학습 단계를 함께 표기한 여섯 벤치마크 결과](https://momozzing.github.io/assets/images/paper-2024-01-07/t2-p4.png)

*[원문 Table 2 · PDF 4쪽](https://arxiv.org/pdf/2312.15166v3#page=4) — 모델 규모와 학습 단계를 함께 표기한 여섯 벤치마크 결과.*

### 어떤 데이터와 병합 방식을 골랐나

<span id="ablation-studies"></span><span id="instruction-tuning-1"></span><span id="alignment-tuning-1"></span><span id="conclusion"></span>아래 표에서는 지시 학습에 쓴 자료의 조합을 바꾼다. 수학 문항이 중요한 서비스라면 평균과 함께 GSM8K 열을 읽는 편이 좋다. 뒤의 선호 학습 실험에서도 수학 데이터를 더했을 때 평균은 0.36점 올랐지만 GSM8K 60.27은 지도 학습 기준 64.14에 못 미쳤다.

![Table 3 · 지시 학습용 데이터 조합별 성능 변화](https://momozzing.github.io/assets/images/paper-2024-01-07/t3-p5.png)

*[원문 Table 3 · PDF 5쪽](https://arxiv.org/pdf/2312.15166v3#page=5) — 지시 학습용 데이터 조합별 성능 변화.*

논문 4.3.2절과 Table 7에서 로컬 평가 평균은 Merge v3이 74.05로 가장 높고, 저자들이 채택한 Merge v1은 74.00이다. 차이가 작아 v1을 선택했다고 밝힌다. 이 실험에서 0.05점 차이로 병합법의 우열을 가리기보다는 실제 배포할 모델을 같은 평가기로 다시 재는 편이 낫다.

## **5. Conclusion**

SOLAR는 기존 모델의 층을 다시 이용해 깊이를 늘리고, 연결된 층들이 함께 작동하도록 추가 학습을 거쳤다. 최종 지시 모델의 점수에는 그 뒤의 데이터 선택과 선호 학습 효과도 포함된다. 깊이를 늘린 효과를 살피려면 지시 학습에 들어가기 전 모델의 결과도 함께 읽어야 한다.
