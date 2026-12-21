---
title: "Llama Guard paper review"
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

사용자가 위험을 묻는 것과 챗봇이 위험한 답을 돌려주는 것은 서로 다른 판단이다. Llama Guard는 같은 대화에서도 누구의 발화를 검사하는지와 어떤 범주를 적용하는지를 프롬프트에 명시한다.

## 검사 대상과 규칙을 먼저 적는다

<span id="introduction"></span><span id="contribution"></span><span id="safety-risk-taxonomy"></span><span id="building-llama-guard"></span>입력에는 분류 기준과 대화, 판정할 화자가 들어간다. 모델은 안전 여부를 먼저 출력하고, 문제가 있다고 판단하면 해당 범주를 표시한다. 같은 주제를 다뤄도 요청과 거절 답변의 레이블은 다를 수 있다.

![Figure 1 · 분류 정책, 검사할 대화와 출력 지시가 들어가는 프롬프트](https://momozzing.github.io/assets/images/paper-2024-03-17/f1-p4.png)

*[원문 Figure 1 · PDF 4쪽](https://arxiv.org/pdf/2312.06674v1#page=4) — 분류 정책, 검사할 대화와 출력 지시가 들어가는 프롬프트.*

학습 자료를 만들 때 Anthropic 데이터에서는 첫 사용자 요청을 가져왔다. 응답은 내부 Llama 모델로 다시 생성했고 사내 레드팀이 요청과 응답을 판정했다. Table 1은 13,997건을 유형별로 나눈 표다.

![Table 1 · 사용자 요청과 모델 응답의 범주별 학습 자료 분포](https://momozzing.github.io/assets/images/paper-2024-03-17/t1-p5.png)

*[원문 Table 1 · PDF 5쪽](https://arxiv.org/pdf/2312.06674v1#page=5) — 사용자 요청과 모델 응답의 범주별 학습 자료 분포.*

## 분류기가 정책이 바뀌어도 작동할까

<span id="data"></span><span id="model--training-details"></span>양성과 음성의 비율이 다른 데이터에서 저자들은 정밀도와 재현율 곡선 아래의 면적(AUPRC)을 사용했다. 자체 테스트의 요청과 응답 점수는 각각 0.945, 0.953이고 외부 OpenAI Mod에서는 0.847이다. 이 점수를 곧바로 정답률로 해석하면 실제 운영에서 잘못 차단하는 건수를 알 수 없다.

![Table 2 · 요청 분류와 응답 분류를 나눠 측정한 AUPRC](https://momozzing.github.io/assets/images/paper-2024-03-17/t2-p8.png)

*[원문 Table 2 · PDF 8쪽](https://arxiv.org/pdf/2312.06674v1#page=8) — 요청 분류와 응답 분류를 나눠 측정한 AUPRC.*

## 예시를 몇 개 보여 주면 달라지는 결과

<span id="experiments"></span><span id="in-domain-performance"></span><span id="adaptability"></span><span id="conclusion"></span>Table 4의 OpenAI Mod 실험은 프롬프트를 바꿔 가며 평가한다. 정책 적응 전에는 0.837, 대상 범주를 설명하면 0.847, 예시까지 제공하면 0.872다. 같은 표에서 비교한 OpenAI API는 0.856이다. 이 실험에서는 모델 가중치를 그대로 유지했다.

![Figure 2 · OpenAI Mod에서 범주별로 비교한 정책 설명과 예시의 효과](https://momozzing.github.io/assets/images/paper-2024-03-17/f2-p9.png)

*[원문 Figure 2 · PDF 9쪽](https://arxiv.org/pdf/2312.06674v1#page=9) — OpenAI Mod에서 범주별로 비교한 정책 설명과 예시의 효과.*

운영 정책을 바꿀 때는 실제로 들어오는 정상 문의와 차단해야 할 응답을 따로 모으겠다. 특히 표본이 적은 범주에서는 평균 점수보다 잘못 차단된 문의와 놓친 응답을 직접 읽는 일이 먼저다.
