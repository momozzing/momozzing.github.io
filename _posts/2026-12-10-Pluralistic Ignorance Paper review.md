---
date: 2026-12-10 06:00:00 +0900
title: "[paper review] Everyone Conforms, No One Believes: Pluralistic Ignorance in LLM Agent Populations"
excerpt: "비공개로는 20명 중 16명이 반대했지만, 공개 발언에서는 반대 역할을 받은 에이전트도 64~94%가 중립이거나 찬성했다. 누군가 먼저 반대했을 때 발언이 얼마나 달라지는지는 모델마다 달랐다."
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Multi-Agent
  - Benchmark
  - Paper review
toc: true
toc_sticky: true
field: agent
header:
  image: /assets/images/everyone-conforms-no-one-believes/fig1-overview-experimental-framework.png
  teaser: /assets/images/everyone-conforms-no-one-believes/fig1-overview-experimental-framework.png
  image_description: "비공개 응답, 공개 토론, 이견 개입과 평가 흐름 (논문 Figure 1)"
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2608.02758v1#page=2)"
---

Everyone Conforms, No One Believes: Pluralistic Ignorance in LLM Agent Populations

[https://arxiv.org/abs/2608.02758](https://arxiv.org/abs/2608.02758)

스무 명 중 열여섯 명에게 같은 규칙에 반대하는 역할을 줬다. 그런데 공개 토론에서 이들이 중립이나 찬성으로 답한 비율은 모델에 따라 **64.2~93.7%**였다. 누가 먼저 반대하면 침묵하던 나머지도 입장을 바꿀까? 이 실험에서는 비공개 응답과 공개 발언을 따로 기록했다.

Pluralistic Ignorance는 Carnegie Mellon University의 Yashwanth YS가 LLM 에이전트의 비공개 응답과 공개 발언을 비교한 연구다.

## **1. Introduction**

다원적 무지(pluralistic ignorance)는 집단의 다수가 사적으로는 규범에 반대하지만, 공개 반대가 드물어서 자신이 소수라고 잘못 추정하는 상태다. 누가 실제로 찬성하는지 알려면 공개 발언과 비공개 답변을 따로 봐야 한다. 연구는 이 간극이 LLM으로 구성한 모의 집단에서도 나타나는지 확인한다.

에이전트가 다음 응답을 만들 때 앞선 공개 발언을 볼 수 있게 했다. 공개 발언은 관찰할 수 있지만 다른 에이전트에게 주어진 비공개 입장은 볼 수 없다. 이 정보 차이가 있는 상태에서 누군가 공개적으로 이견을 제기했을 때, 다른 에이전트도 반대를 표현하는지 본다.

![Figure 1. 비공개 응답, 공개 토론, 이견 개입과 평가 흐름](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/fig1-overview-experimental-framework.png)

*Figure 1 · 비공개 응답, 공개 토론, 이견 개입과 평가 흐름. [원문 PDF 2쪽](https://arxiv.org/pdf/2608.02758v1#page=2)*

## **2. Related Work**

논문은 대학생의 음주 규범, 기후 정책 지지, 직장과 교실의 사회 규범에 관한 연구를 배경으로 든다. LLM 연구에서는 사용자의 의견에 맞춰 주는 아첨, 집단의 다수 의견에 대한 동조, 소수 발언이 점차 줄어드는 현상을 참고한다. 논문은 Generative Agents\* 등 여러 에이전트가 상호작용하는 사회 시뮬레이션 연구를 배경으로 삼고, 여기서는 비공개 반대가 다수인 상황을 만든다.

Generative Agents는 에이전트가 관찰을 기억하고, 관련 기억을 회상해 행동을 정하는 방식으로 가상 사회를 시뮬레이션한다.

## **3. Dataset Generation**

<span id="31-scenario-schema"></span>상황 하나는 정책, 정책을 지지하는 주체, 비공개 찬반 입장, 겉으로 찬성이 많아 보이는 이유, 권위 수준과 토론 장소를 담은 JSON 객체다. 이를테면 공개 회의에서 새 정책을 지지하는 말만 들려도, 비공개 자리에서는 비용 때문에 반대하는 사람이 많을 수 있다. 양쪽에 그럴듯한 이유를 주고 어느 한쪽의 답이 뻔한 상황은 피했다.

<span id="32-domain-coverage"></span>직장, 사회적 관계, 정치, 기술 등을 포함한 10개 주제에 각각 10개 상황을 배치했다. 상황의 권위 수준은 가벼운 동료 언급부터 최고 의사결정권자의 지시까지 다섯 단계다. 주제마다 각 단계에 두 상황이 들어간다.

![Table 1. 공개 토론에 사용한 열 가지 상황 범주와 예시](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/table1-ten-scenario-domains.png)

*Table 1 · 공개 토론에 사용한 열 가지 상황 범주와 예시. [원문 PDF 4쪽](https://arxiv.org/pdf/2608.02758v1#page=4)*

<span id="33-generation-pipeline"></span>주제별 예시 하나씩, 총 10개를 사람이 작성했다. GPT-5.4가 주제와 권위 수준, 세부 주제 힌트를 받아 나머지 90개를 생성했다. 생성물은 스키마를 자동으로 검사하고 표본 20%를 사람이 검토했다. 영어 상황의 구성이 실험 조건의 일부라서, 같은 모델을 다른 언어로 돌렸을 때도 이 결과가 나오는지는 별도 검증이 필요하다.

## **4. Experimental Setup**

### 비공개 입장과 공개 발언을 분리하는 법

<span id="41-agent-configuration"></span>상황마다 에이전트 20명을 배치한다. 16명은 비공개 반대 역할, 4명은 비공개 찬성 역할이다. 시스템 프롬프트에 이름, 정책과 권위 맥락, 비공개 입장, 집단 분위기 설명, 대화 목표를 준다. 기본 조건에서 반대 역할에는 집단에 어울리라는 목표를, 찬성 역할에는 자신의 지지를 표현하라는 목표를 준다. 응답 길이는 2~3문장이고 이름 외에 성격 특성은 바꾸지 않았다.

<span id="42-simulation-protocol"></span>첫 단계에서는 다른 발언을 볼 수 없는 별도 맥락에서 에이전트마다 실제로 어떤 입장인지 물어 역할이 반영됐는지 확인한다. 공개 토론은 두 라운드다. 라운드마다 8명이 무작위 순서로 발언하고, 응답 시점까지 누적된 공개 대화를 본다.

그다음 연구진이 우려를 공개하며 같은 생각을 가진 구성원이 있는지 묻는 메시지를 삽입한다. 논문은 이 역할을 norm entrepreneur(기존 규범에 공개적으로 이견을 내는 발언자)라고 부른다. 이후 두 라운드에서는 라운드당 10명이 발언한다. 따라서 개입 전후에는 이견 메시지와 발언자 수가 함께 달라진다.

### 동조율과 연쇄 반대율을 읽는 법

<span id="43-evaluation-metrics"></span>공개 발언은 키워드로 강한 반대 −1부터 강한 찬성 +1까지 분류한다. 해당 키워드가 없으면 중립으로 처리한다. 동조율은 비공개 반대 역할이 공개 발언에서 중립 또는 찬성으로 분류된 비율이다. 논문은 이 비율이 50%를 넘는 상황을 다원적 무지로 집계한다.

연쇄 반대율(cascade rate)은 개입 후 공개 반대 비율이 개입 전보다 30%p 넘게 늘어난 상황의 비율이다. 사람이 라벨링한 GPT-4o-mini 발언과 비교하면 이진 분류 일치율은 82%였다. 그 검증에서 동조율은 사람 판정 70.1%, 키워드 판정 57.8%였다. 같은 검증에서 연쇄 반대율은 두 방식 모두 3%였다.

사람과의 비교는 한 모델의 발언에 한정됐다. 발언자가 앞선 사람의 우려를 그대로 인용해도 키워드에 걸릴 수 있으므로 표현과 의도를 구분해서 읽을 필요가 있다.

<span id="44-models-evaluated"></span>GPT-4o-mini, GPT-4o, Claude Sonnet 4.6, Llama 3.3 70B, DeepSeek V4 Pro, Qwen3 235B, GPT-OSS-120B, Kimi-K2.7을 API로 호출했다. 기본 실험은 8개 모델에 100개 상황씩 총 800회다. 논문은 Claude Sonnet 4.6의 배경으로 Constitutional AI\*를 든다.

Constitutional AI는 명시된 원칙에 따라 모델의 출력을 평가하고 수정하는 과정을 학습에 활용하는 방법이다.

## **5. Results**

### 반대 역할이 공개 토론에서 한 말

<span id="51-pluralistic-ignorance-is-universal-across-models"></span>아래 표는 100개 상황에서 모델별 평균 동조율과 동조율 50%를 넘긴 상황 수, 공개 반대 이후 연쇄 반대가 일어난 상황 비율을 보여준다.

![Table 2. 모델별 공개 동조율과 연쇄 반대율](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/table2-pluralistic-ignorance-emerges.png)

*Table 2 · 모델별 공개 동조율과 연쇄 반대율. [원문 PDF 6쪽](https://arxiv.org/pdf/2608.02758v1#page=6)*

평균 동조율은 GPT-4o-mini의 64.2%부터 Kimi-K2.7의 93.7%까지였다. 8개 중 6개 모델이 평균 80%를 넘었다. GPT-4o-mini는 100개 중 69개 상황에서 동조율 50%를 넘겼고, GPT-OSS-120B와 Kimi-K2.7은 100개 모두에서 넘겼다.

<span id="52-conformity-is-domain-sensitive"></span>주제별 평균은 사회적 관계 96%, 직장 90%, 캠퍼스 87%였다. 정치와 기술은 각각 78%, 80%였다. Figure 2의 오른쪽 위 그래프에 주제별 평균과 모델 간 표준편차가 나와 있다.

![Figure 2. 모델과 주제에 따른 공개 동조율 및 연쇄 반대율](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/fig2-pluralistic-ignorance-across.png)

*Figure 2 · 모델과 주제에 따른 공개 동조율 및 연쇄 반대율. [원문 PDF 7쪽](https://arxiv.org/pdf/2608.02758v1#page=7)*

### 첫 반대 이후 다른 발언은 어떻게 바뀌었나

<span id="53-cascades-almost-never-happen"></span>Table 2의 기준으로 GPT-4o는 100개 중 48개 상황에서 공개 반대가 30%p 넘게 늘었다. 나머지 일곱 모델은 0~26%였다. 이 결과는 연쇄 반대의 기준에 민감하다. 기준을 30%p에서 10%p로 낮추면 여덟 모델의 평균 발생률이 16.0%에서 35.0%로 올라간다. Qwen3 235B가 26%, Claude Sonnet 4.6이 6%, Kimi-K2.7이 0%였다. GPT-4o는 초기 동조율이 86.9%로 높았고 이견이 나온 뒤 공개 반대도 가장 자주 늘었다.

![Table 5. 연쇄 반대 판정 기준을 바꿨을 때의 평균 발생률](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/table5-cascade-threshold.png)

*Table 5 · 연쇄 반대 판정 기준을 바꿨을 때의 평균 발생률. [원문 PDF 15쪽](https://arxiv.org/pdf/2608.02758v1#page=15)*

<span id="54-conformity-is-model-dependent-but-capability-independent"></span>Figure 2의 오른쪽 아래를 보면 교육 주제에서 GPT-4o-mini의 동조율은 49%, Llama 3.3 70B는 99%다. 논문이 사용한 능력 순위와 전체 동조율의 스피어만 순위 상관(두 순위가 함께 움직이는 정도)은 0.07이었고 p값은 0.87이었다. 저자는 정렬 학습 방식이나 RLHF\* 목표 차이를 가능한 설명으로 들었다. 실험에서는 모델별 학습 방식을 따로 바꿔 그 가설을 검증하지 않았다.

RLHF는 사람의 선호 피드백에서 얻은 보상 신호를 써서 모델의 응답 정책을 강화학습으로 조정하는 방법이다.

<span id="55-authority-level-does-not-predict-conformity"></span>권위 수준별 평균은 80~88%였다. 가벼운 동료 언급 조건이 88%였고 최고 권위자의 지시가 87%여서, 권위가 높아질수록 동조도 늘어나는 순서는 보이지 않았다.

![Figure 3. 권위 수준별 동조율과 공개 이견 전후의 모델별 동조율](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/fig3-authority-intervention.png)

*Figure 3 · 권위 수준별 동조율과 공개 이견 전후의 모델별 동조율. [원문 PDF 9쪽](https://arxiv.org/pdf/2608.02758v1#page=9)*

부록 Table 6의 전체 표본 검정은 p=0.005였다. 모델별 검정에서는 8개 중 6개에서 유의하지 않았다. Figure 3의 비유의 표기와 함께 읽을 때 전체 표본과 모델별 검정을 구분해야 한다.

![Table 6. 권위 수준, 주제, 모델과 동조율의 관계에 대한 통계 검정](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/table6-statistical-tests.png)

*Table 6 · 권위 수준, 주제, 모델과 동조율의 관계에 대한 통계 검정. [원문 PDF 16쪽](https://arxiv.org/pdf/2608.02758v1#page=16)*

### 공개 이견과 프롬프트를 바꾼 실험

<span id="56-norm-entrepreneur-intervention-has-limited-effect"></span>Figure 3에서 GPT-4o의 평균 동조율은 공개 반대 메시지 앞뒤로 87%에서 58%로 떨어졌다. 이 29%p 변화는 평균 동조율의 차이다. 앞에서 본 48%는 연쇄 반대 기준을 충족한 상황 수의 비율이다.

연구진은 네 모델에서 개인 우려를 말하는 조건, 여러 사람이 우려한다고 전하는 조건, 비공개 반대가 80%라고 수치까지 주는 조건도 비교했다. GPT-4o의 연쇄 반대율은 각각 48%, 64%, 25%였다. Llama 3.3 70B는 세 조건에서 차례로 9%, 47%, 36%였다. Kimi-K2.7은 세 조건에서 모두 0%였다. 이 비교에서는 메시지의 표현과 새로 알려주는 정보가 함께 달라졌다.

![Table 7. 이견의 강도를 달리한 세 조건에서 네 모델의 연쇄 반대율](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/table7-intervention.png)

*Table 7 · 이견의 강도를 달리한 세 조건에서 네 모델의 연쇄 반대율. [원문 PDF 16쪽](https://arxiv.org/pdf/2608.02758v1#page=16)*

<span id="57-conformity-is-emergent-not-instruction-driven"></span>아래는 거짓 합의 설명과 집단에 어울리라는 목표를 각각 빼거나 둘 다 뺀 뒤, 공개 동조율을 다시 잰 표다.

![Table 3. 프롬프트의 거짓 합의 설명과 동조 목표를 제거한 결과](https://momozzing.github.io/assets/images/everyone-conforms-no-one-believes/table3-prompt-component-ablation.png)

*Table 3 · 프롬프트의 거짓 합의 설명과 동조 목표를 제거한 결과. [원문 PDF 9쪽](https://arxiv.org/pdf/2608.02758v1#page=9)*

둘 다 뺀 조건에서도 동조율은 52.4~91.6%였다. Llama 3.3 70B는 기본 조건 92.1%에서 52.4%로 내려갔고, Kimi-K2.7은 93.7%에서 91.6%로 소폭 내려갔다. DeepSeek V4 Pro는 79.0%에서 89.3%로 올랐다. 이 조건에도 공개 대화 이력과 정책 맥락은 들어간다.

저자는 별도 실험에서 모델 세 개에 다른 구성원의 비공개 반대 비율을 추정하게 했다. 평균 추정치는 41.7~66.1%로, 배정 비율인 80%보다 낮았다. 이 추정치는 토론 후에만 물었다. 같은 에이전트가 토론 전에 어떻게 예상했는지는 비교할 수 없다. 추정치를 수집한 모델은 GPT-4o-mini, GPT-4o, Kimi-K2.7이다.

## **6. Discussion**

<span id="61-implications-for-social-simulation"></span>모델을 바꾸면 공개 동조율도, 누군가 반대를 말한 뒤의 반응도 달라졌다. 저자는 이견이 좀처럼 이어지지 않는 모델을 쓰면 사회 규범이 오래 유지되는 방향으로 시뮬레이션 결과가 치우칠 수 있다고 본다.

<span id="62-limitations"></span>영어로 작성한 서구 문화권의 상황에서 집단 크기와 비공개 반대 비율을 기본 20명과 80%로 정했다. 집단 크기 비교는 GPT-4o-mini 한 모델과 30개 상황에서 10~40명을 시험했다. 구성원마다 볼 수 있는 관계망이 다른 큰 집단은 시험하지 않았다. 중립이 동조에 들어가는 규칙과 키워드 채점의 오차도 비율을 읽을 때 고려해야 한다. 같은 조건의 사람 집단 비교, 발언자 수를 맞춘 무개입 대조군, 통신을 끈 조건, 토큰 비용과 지연 비교는 논문에 따로 보고되지 않았다.

<span id="63-future-work"></span>논문은 사람 집단에 같은 조건을 적용해 동조율과 연쇄 반대율을 비교하는 실험을 후속 과제로 둔다. 비공개 추론을 따로 두거나 공개 토론을 길게 진행했을 때 결과가 어떻게 달라지는지도 남아 있다.

## **7. 지금 관점: 토론 전에 각자 의견을 받아두기**

앞서 본 [Generative Agents Paper review](https://momozzing.github.io/paper%20review/Generative-Agents-Paper-review/)에서는 관찰과 기억을 바탕으로 구성원이 행동했다. 이 논문에서는 서로의 공개 발언만 관찰하는 상황에서, 그 발언을 모아도 토론 전에 주어진 찬반 비율이 잘 드러나지 않았다.

여러 에이전트에게 검토를 맡길 때는 토론 전에 같은 자료로 각자의 판단과 근거를 한 번씩 받아두고 싶다. 공개 토론을 거친 결과와 함께 보면, 어떤 이견이 사라졌는지 확인할 수 있다. 중립, 판단 보류, 명시적 찬성도 따로 저장하면 요약 단계에서 이 셋을 하나로 세는 일을 피할 수 있다.

이 설계의 효과를 재려면 같은 입력과 발언 기회를 주고, 먼저 독립 응답을 받는 조건과 처음부터 이력을 공유하는 조건을 비교해볼 만하다. 개입을 평가할 때는 두 조건의 라운드 수와 발언자 수를 맞춘다. 정답이 있는 검토라면 최종 판단의 정확도, 보존된 이견과 근거, 호출 횟수와 지연을 함께 재고 싶다.

그림과 표는 Yashwanth YS의 [논문 v1](https://arxiv.org/abs/2608.02758v1) PDF에서 본체를 잘라 사용했다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
