---
title: "[paper review] Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations"
excerpt: "사용자가 위험을 묻는 것과 챗봇이 위험한 답을 돌려주는 것은 서로 다른 판단이다. Llama Guard는 같은 대화에서도 누구의 발화를 검사하는지와 어떤 범주를 적용하는지를 프롬프트에 명시한다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - Large Language Model
  - Safety

last_modified_at: 2024-03-17T08:06:00-05:00
mathjax: true
toc: true
toc_sticky: true
field: llm
header:
  image: /assets/images/paper-2024-03-17/f2-p9.png
  teaser: /assets/images/paper-2024-03-17/f2-p9.png
  image_description: "Figure 2 · OpenAI Mod에서 범주별로 비교한 정책 설명과 예시의 효과"
  caption: "[원문 Figure 2 · PDF 9쪽](https://arxiv.org/pdf/2312.06674v1#page=9)"
---

[원문 PDF · 2312.06674v1](https://arxiv.org/pdf/2312.06674v1)

## **1. Introduction**

<span id="introduction"></span>사용자가 위험을 묻는 것과 챗봇이 위험한 답을 돌려주는 것은 서로 다른 판단이다. Llama Guard는 같은 대화에서도 누구의 발화를 검사하는지와 어떤 범주를 적용하는지를 프롬프트에 명시한다.

## **2. Safety Risk Taxonomy**

분류 체계를 만들 때는 위험의 종류와 각 범주에 들어가는 기준을 함께 적는다. 예를 들어 같은 주제가 등장하더라도 사용자가 무엇을 요청했는지와 모델이 실제로 어떤 정보를 제공했는지는 다를 수 있다. 그래서 범주별 지침에는 요청과 응답을 각각 어떻게 판단할지 적어야 한다.

## **3. Building Llama Guard**

<span id="검사-대상과-규칙을-먼저-적는다"></span><span id="contribution"></span><span id="safety-risk-taxonomy"></span><span id="building-llama-guard"></span>입력에는 분류 기준과 대화, 판정할 화자가 들어간다. 모델은 안전 여부를 먼저 출력하고, 문제가 있다고 판단하면 해당 범주를 표시한다. 같은 주제를 다뤄도 요청과 거절 답변의 레이블은 다를 수 있다.

![Figure 1 · 분류 정책, 검사할 대화와 출력 지시가 들어가는 프롬프트](https://momozzing.github.io/assets/images/paper-2024-03-17/f1-p4.png)

*[원문 Figure 1 · PDF 4쪽](https://arxiv.org/pdf/2312.06674v1#page=4) — 분류 정책, 검사할 대화와 출력 지시가 들어가는 프롬프트.*

<span id="model--training-details"></span><span id="data"></span>학습 자료를 만들 때 Anthropic 데이터에서는 첫 사용자 요청을 가져왔다. 응답은 내부 Llama 모델로 다시 생성했고 사내 레드팀이 요청과 응답을 판정했다. Table 1은 13,997건을 유형별로 나눈 표다.

![Table 1 · 사용자 요청과 모델 응답의 범주별 학습 자료 분포](https://momozzing.github.io/assets/images/paper-2024-03-17/t1-p5.png)

*[원문 Table 1 · PDF 5쪽](https://arxiv.org/pdf/2312.06674v1#page=5) — 사용자 요청과 모델 응답의 범주별 학습 자료 분포.*

## **4. Experiments**

### 사용자 요청과 모델 응답의 분류 성능 비교

<span id="in-domain-performance"></span><span id="experiments"></span><span id="분류기가-정책이-바뀌어도-작동할까"></span>양성과 음성의 비율이 다른 데이터에서 저자들은 정밀도와 재현율 곡선 아래의 면적(AUPRC)을 사용했다. 자체 테스트의 요청과 응답 점수는 각각 0.945, 0.953이고 외부 OpenAI Mod에서는 0.847이다. 이 점수를 곧바로 정답률로 해석하면 실제 운영에서 잘못 차단하는 건수를 알 수 없다.

![Table 2 · 요청 분류와 응답 분류를 나눠 측정한 AUPRC](https://momozzing.github.io/assets/images/paper-2024-03-17/t2-p8.png)

*[원문 Table 2 · PDF 8쪽](https://arxiv.org/pdf/2312.06674v1#page=8) — 요청 분류와 응답 분류를 나눠 측정한 AUPRC.*

### 예시를 몇 개 보여 주면 달라지는 결과

<span id="adaptability"></span>Table 4의 OpenAI Mod 실험은 프롬프트를 바꿔 가며 평가한다. 정책 적응 전에는 0.837, 대상 범주를 설명하면 0.847, 예시까지 제공하면 0.872다. 같은 표에서 비교한 OpenAI API는 0.856이다. 이 실험에서는 모델 가중치를 그대로 유지했다.

![Figure 2 · OpenAI Mod에서 범주별로 비교한 정책 설명과 예시의 효과](https://momozzing.github.io/assets/images/paper-2024-03-17/f2-p9.png)

*[원문 Figure 2 · PDF 9쪽](https://arxiv.org/pdf/2312.06674v1#page=9) — OpenAI Mod에서 범주별로 비교한 정책 설명과 예시의 효과.*

## **5. Related Work**

저자들은 Llama 2를 분류 예시로 지도 학습한 뒤, 새 정책을 적용할 때는 프롬프트에 정책 설명만 주거나 판정 예시를 함께 주는 방법을 비교했다. 앞의 실험에서 말하는 제로샷과 퓨샷은 이 두 번째 단계에서 제공한 예시의 수를 가리킨다.

## **6. Limitations & Broader Impacts**

미세 조정에 사용한 자료는 모두 영어이고, 저자들은 학습 예시가 정책의 모든 경우를 포괄한다고 보장하지 않는다. 한국어 서비스에 적용한다면 번역한 지침이 같은 범위를 가리키는지, 실제 사용자의 표현으로도 같은 판단을 내리는지 따로 확인해야 한다.

## **7. Conclusion**

Llama Guard는 대화와 정책을 함께 읽고 특정 화자의 발화를 분류한다. 이 구조에서는 정책을 고쳐 쓴 효과를 요청과 응답으로 나눠 살펴볼 수 있다.

<span id="conclusion"></span>운영 정책을 바꿀 때는 실제로 들어오는 정상 문의와 차단해야 할 응답을 따로 모으겠다. 특히 표본이 적은 범주에서는 평균 점수보다 잘못 차단된 문의와 놓친 응답을 직접 읽는 일이 먼저다.
