---
date: 2026-12-02 06:00:00 +0900
title: "[paper review] Graph-of-Agents: A Graph-based Framework for Multi-Agent LLM Collaboration"
excerpt: "어떤 에이전트가 누구의 답을 먼저 읽느냐에 따라 점수가 달라졌다. Graph-of-Agents는 세 에이전트의 답을 관련도 순으로 주고받게 해, MMLU-Pro에서 여섯 에이전트를 쓴 MoA보다 정확도를 높이고 토큰 사용량을 줄였다."
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Multi-Agent
  - Paper review
toc: true
toc_sticky: true
field: agent
header:
  image: /assets/images/graph-of-agents/fig2-overall-pipeline-goa.png
  teaser: /assets/images/graph-of-agents/fig2-overall-pipeline-goa.png
  image_description: "Figure 2. Graph-of-Agents의 노드·엣지 샘플링, 메시지 전달과 그래프 풀링"
  caption: "[원문 Figure 2 · PDF 4쪽](https://arxiv.org/pdf/2604.17148v1#page=4)"
---

Graph-of-Agents: A Graph-based Framework for Multi-Agent LLM Collaboration

[https://arxiv.org/abs/2604.17148](https://arxiv.org/abs/2604.17148)

좋은 초안을 누가 먼저 읽어야 할까? GoA에서 같은 두 방향의 메시지를 주고받되 순서만 뒤집자 MMLU-Pro 정확도가 **54.78%에서 52.18%**로 내려갔다. 어떤 모델을 뽑았는지, 동료의 답을 어떤 순서로 읽혔는지를 나눠 볼 수 있는 실험이다.

Graph-of-Agents(GoA)는 UNC Chapel Hill, Eigent AI, MIT-IBM Watson AI Lab, Stanford University 연구진이 만든 멀티에이전트 프레임워크다.

도표는 논문 PDF에서 인용했다. [arXiv 배포 라이선스](https://arxiv.org/licenses/nonexclusive-distrib/1.0/)

## **1. Introduction**

수학과 코드가 섞인 질문을 받으면 어떤 모델의 답을 먼저 읽어야 할까. 후보 모델이 많을수록 질문과 관계가 적은 답까지 다음 모델의 입력에 들어갈 수 있다. 답을 쓴 모델 수만큼 읽어야 할 텍스트도 늘어난다.

Mixture-of-Agents(MoA)\*는 여러 모델의 답을 이어 붙여 다음 층의 모델에 넘긴다. MoE\*에서 여러 전문가를 조합하는 발상을 가져왔다. GoA는 먼저 후보를 줄이고, 남은 모델들이 서로의 초안을 평가하게 한다. 초안을 본 뒤에 보내는 쪽과 받는 쪽을 정하므로, 같은 모델 목록으로도 질문마다 전달 관계가 바뀐다. 모델 가중치 갱신 없이 프롬프트로 동작한다.

Mixture-of-Agents: 여러 제안 모델의 응답을 다음 층의 모델에 함께 넣고, 이 과정을 반복해 최종 답을 만드는 방식

MoE: 입력에 맞는 일부 전문가 모듈을 라우터로 골라 활성화하는 모델 구조

![Figure 1. 기존 에이전트 협업 방식과 질문에 따라 연결을 바꾸는 GoA의 차이](https://momozzing.github.io/assets/images/graph-of-agents/fig1-current-multi-agent-llm.png)

*Figure 1 · 기존 에이전트 협업 방식과 질문에 따라 연결을 바꾸는 GoA의 차이. [원문 PDF 2쪽](https://arxiv.org/pdf/2604.17148v1#page=2)*

## **2. Related Work**

Chain-of-Thought(CoT)\*, Tree-of-Thought\*, Graph-of-Thought\*는 한 모델이 답에 이르는 중간 추론을 구성하는 방법이다. MacNet\*과 GPTSwarm\*은 에이전트 사이를 그래프로 연결하고, DyLAN\*은 동료 평가로 참여할 에이전트를 고른다.

Chain-of-Thought: 모델이 중간 풀이를 순서대로 적게 한 뒤 답을 내는 프롬프팅 방식

Tree-of-Thought: 중간 풀이를 여러 갈래로 만들어 평가하고, 이어서 탐색할 갈래를 고르는 방식

Graph-of-Thought: 중간 풀이를 그래프의 노드로 두고, 여러 풀이를 연결하거나 합치는 방식

MacNet: 에이전트를 순환 없는 방향 그래프에 두고 선행 에이전트의 출력을 후속 에이전트에 전달하는 방식

GPTSwarm: 에이전트와 상호작용을 그래프로 표현하고, 노드의 프롬프트와 그래프 연결을 최적화하는 프레임워크

DyLAN: 동료 평가에서 얻은 중요도를 바탕으로 참여 에이전트를 고르고, 시간 순서가 있는 네트워크로 답을 주고받는 방식

## **3. Methodology**

<span id="31-preliminaries-and-notations"></span>에이전트 하나를 노드 하나로 놓는다. 어느 모델이 다른 모델의 답을 읽는지는 방향이 있는 간선으로 표현한다. 인접 행렬(어느 두 노드가 연결됐는지 적은 행렬)의 값으로 연결과 영향도를 나타낸다. 그래프는 질문을 받을 때마다 다시 만든다.

<span id="32-our-apporach-goa"></span>모델을 고르고 나면 먼저 각 모델의 초안을 받는다. 이 초안으로 연결을 정하고, 두 번에 걸쳐 답을 고친 다음 최종 응답을 선택하거나 합친다.

### 초안을 만들 모델과 서로 읽을 답 고르기

<span id="321-node-sampling"></span>모델 카드는 모델이 다루는 분야, 특화 과제, 크기와 특징을 정리한 설명이다. 저자들은 Hugging Face의 README에서 이 정보를 요약했다. 메타 LLM(다른 모델을 고르거나 답을 종합하는 범용 모델)은 질문과 카드 목록을 읽고 관련도가 높은 모델을 상위 k개 고른다. 7–8B 모델 실험에서 메타 LLM으로는 Qwen2.5-7B-Instruct를 썼다.

<span id="322-edge-sampling"></span>선택된 모델이 모두 독립적으로 초안을 쓴다. 각 모델은 질문과 다른 모델의 초안을 읽고 점수를 준다. 자기 답에는 점수를 매기지 않는다. 한 모델이 나눠 주는 점수의 합은 1이다.

모델별로 받은 점수를 합산해 순위를 매긴다. 받은 점수가 임계값보다 작은 모델은 그래프에서 뺀다. 받는 모델의 각 이웃이 받은 점수는 이웃 전체 점수 합으로 나눠, 전달할 때의 상대 가중치로 쓴다. 여기서 쓰는 관련도는 모델들의 평가에서 나온 값이다.

### 답을 주고받는 순서와 최종 선택

<span id="323-message-passing"></span>첫 방향은 높은 순위에서 낮은 순위로 향한다. 낮은 순위의 모델이 높은 순위의 응답을 읽고 자기 답을 고친다. 다음에는 전달 방향을 바꾼다. 높은 순위의 모델이 이웃의 수정본을 읽고 자기 답을 다시 쓴다. 두 번째 전달에서는 앞 단계에서 수정한 답을 사용한다.

<span id="324-graph-pooling"></span>GoA Max는 그래프에서 가장 영향력 있는 모델 하나의 수정본을 최종 답으로 쓴다. GoA Mean은 선택된 모델들의 수정본을 메타 LLM에 넘겨 하나의 답으로 종합한다. Mean에는 이 종합을 위한 호출이 한 번 더 들어간다.

<span id="33-goa-generalizes-moa"></span>원문은 전체 모델을 쓰고, 모든 연결에 같은 가중치 1을 주는 경우를 살펴본다. 각 층에 원 질문을 넣고 마지막에 Mean으로 합치면 MoA의 응답 전달 방식으로 표현할 수 있다고 설명한다.

![Figure 2. 후보 모델 선택과 답변 교환, 수정 및 최종 종합 순서](https://momozzing.github.io/assets/images/graph-of-agents/fig2-overall-pipeline-goa.png)

*Figure 2 · 후보 모델 선택과 답변 교환, 수정 및 최종 종합 순서. [원문 PDF 4쪽](https://arxiv.org/pdf/2604.17148v1#page=4)*

## **4. Experiments**

<span id="41-implementation-details"></span>여섯 모델은 범용, 코드, 수학, 바이오의학, 금융, 법률로 나뉘고 각각 70억~80억 매개변수를 쓴다. 단일 모델과 여섯 에이전트 비교군, 그리고 이 후보군에서 세 에이전트를 고르는 GoA를 비교했다. Table 1의 실험은 zero-shot CoT(풀이 예시 없이 중간 추론을 적게 하는 설정)로 진행했다.

여러 분야를 보는 벤치마크는 MMLU(57개 과목의 객관식 문제), MMLU-Pro(더 까다로운 다분야 객관식 문제), GPQA(대학원 수준 과학 객관식 문제)다. MMLU는 분야당 50문제, MMLU-Pro는 14개 분야에서 각각 150문제를 뽑았다. 분야별로는 MATH(수학 문제), HumanEval(테스트로 검사하는 파이썬 함수 작성), MedMCQA(의학 객관식 문제)를 썼다.

### 정확도와 호출 비용은 어떻게 달라졌나

<span id="42-main-results"></span>여섯 벤치마크 중 GoA 두 변형과 비교군 최고 점수를 대조한 결과다. [원문 Table 1](https://arxiv.org/pdf/2604.17148#page=7)

![Table 1. 여섯 벤치마크에서 단일 모델과 다중 에이전트 방법별 성능](https://momozzing.github.io/assets/images/graph-of-agents/table1-benchmark-performance-across.png)

*Table 1 · 여섯 벤치마크에서 단일 모델과 다중 에이전트 방법별 성능. [원문 PDF 7쪽](https://arxiv.org/pdf/2604.17148v1#page=7)*

비교군 전체를 포함하면 여섯 항목 중 다섯 항목에서 GoA의 한 변형이 최고점을 냈다. MMLU-Pro에서는 GoA Max가 54.78, 여섯 에이전트 Refine\*이 54.71이었다. 차이는 0.07%p에 그친다. MATH에서는 GoA Max가 69.83으로 Refine의 71.60보다 낮았다. 어느 변형을 채택하느냐에 따라 비교 결과가 달라진다. HumanEval에서는 GoA Mean이 84.98로 여섯 에이전트 비교군을 앞섰고, 단일 코드 모델이 85.37로 가장 높았다. 다른 여섯 에이전트 비교군으로 Debate\*, Self-Consistency(SC)\*, ReConcile\*, MoA, Self-MoA\*를 뒀다.

아래는 MMLU-Pro에서 정확도, 모델 호출 수, 평균 입력·출력 토큰 합, 지연을 잰 결과다. [원문 Table 2](https://arxiv.org/pdf/2604.17148#page=8)

![Table 2. MMLU-Pro의 정확도와 호출 수, 토큰 수, 지연 시간](https://momozzing.github.io/assets/images/graph-of-agents/table2-efficiency-analysis-mmlu-pro.png)

*Table 2 · MMLU-Pro의 정확도와 호출 수, 토큰 수, 지연 시간. [원문 PDF 8쪽](https://arxiv.org/pdf/2604.17148v1#page=8)*

MoA에서 GoA Max로 바꾸면 모델 호출 수는 19회에서 11회로 줄었다. 평균 입력·출력 토큰 합은 56.05k에서 19.18k, 지연은 240.26초에서 100.43초였다. 정확도는 53.33%에서 54.78%로 1.45%p 높았다. Table 2의 효율 비교 대상은 MoA다. 정확도가 비슷한 Refine이나 SC와 비교한 지연 시간과 비용은 이 표에 없다.

gpt-4o 역할 에이전트를 쓴 별도 비교도 있다. 세 에이전트 GoA Max는 HumanEval에서 93.29, 여덟 에이전트 DyLAN은 92.07이었다. GPQA에서는 GoA Max가 55.05로 DyLAN의 58.89보다 낮았다. [원문 Table 3](https://arxiv.org/pdf/2604.17148#page=8)

Refine: 모델이 답을 작성한 뒤 자기 답에 피드백을 내고 이를 반영해 수정하는 방식

Debate: 여러 에이전트가 서로의 답과 근거를 읽으며 자신의 답을 수정하는 방식

Self-Consistency: 한 질문에 여러 풀이를 생성하고 가장 자주 나온 답을 선택하는 방식

ReConcile: 서로 다른 모델들이 풀이와 확신도를 공유한 뒤, 합의를 거쳐 답을 정하는 방식

Self-MoA: 여러 모델을 섞는 대신 같은 모델이 만든 여러 응답을 모아 종합하는 방식

### 모델을 고정하고 전달 방식만 바꾸면

<span id="43-why-graph"></span>Figure 3의 MMLU 해부학 사례에서 MoA는 여섯 모델의 답을 받았고, 최종 선택을 틀렸다. GoA는 질문과 관련된 모델을 골라 두 차례 응답을 전달했고, 이 사례에서는 맞혔다. [원문 Figure 3](https://arxiv.org/pdf/2604.17148#page=9)

![Figure 3. 같은 해부학 문항에서 두 방법이 답을 종합한 과정](https://momozzing.github.io/assets/images/graph-of-agents/fig3-mmlu.png)

*Figure 3 · 같은 해부학 문항에서 두 방법이 답을 종합한 과정. [원문 PDF 9쪽](https://arxiv.org/pdf/2604.17148v1#page=9)*

Table 4에서는 HumanEval에서 코드 특화 모델 세 개를 고정하고 전달 방식을 바꿨다. GoA Max는 85.98, 같은 세 모델을 쓴 MoA는 85.37이었다. 세 모델 가운데 가장 높았던 단일 Qwen2.5-Coder도 85.37이었다. 같은 모델 조합으로 비교할 때 관측한 차이는 0.61%p다. [원문 Table 4](https://arxiv.org/pdf/2604.17148#page=9)

![Table 4. HumanEval에서 코드 모델 세 개를 고정하고 답변 전달 방식을 바꾼 결과](https://momozzing.github.io/assets/images/graph-of-agents/table4-effectiveness-message-passing.png)

*Table 4 · HumanEval에서 코드 모델 세 개를 고정하고 답변 전달 방식을 바꾼 결과. [원문 PDF 9쪽](https://arxiv.org/pdf/2604.17148v1#page=9)*

<span id="44-ablation-study"></span>MMLU-Pro와 GPQA에서 메시지 순서를 바꾸거나 한 방향을 빼고 정확도를 비교했다. [원문 Table 5](https://arxiv.org/pdf/2604.17148#page=9)

![Table 5. 메시지 전달 순서와 방향, 가중치에 따른 정확도](https://momozzing.github.io/assets/images/graph-of-agents/table5-ablation-study-modules.png)

*Table 5 · 메시지 전달 순서와 방향, 가중치에 따른 정확도. [원문 PDF 9쪽](https://arxiv.org/pdf/2604.17148v1#page=9)*

두 방향을 유지하면서 순서만 뒤집으면 MMLU-Pro는 54.78에서 52.18, GPQA는 39.98에서 34.93으로 떨어졌다. 높은 순위에서 낮은 순위로 전달하는 단계만 빼면 MMLU-Pro 52.21, GPQA 36.12였다. 되돌려 보내는 단계만 뺀 조건은 각각 53.66과 38.03이었다. 연결 가중치를 전부 1로 고정해도 두 벤치마크의 점수가 떨어졌다.

상위 세 에이전트가 이 실험에서는 두 개나 다섯 개를 고른 경우보다 점수가 높았다. 제외 임계값도 실험한 0.05, 0.1, 0.2 중에서는 0.05일 때 두 점수가 가장 높았다.

## **5. Conclusion**

GoA는 질문별로 모델과 연결을 고르고, 관련도가 높은 초안을 먼저 전달한 뒤 수정된 답을 돌려받는다. 여섯 모델 후보군에서 세 모델을 골라 정답률을 높이거나 추론량을 줄인 조건을 보여 줬다.

비용과 지연의 직접 비교는 MMLU-Pro에서 MoA를 상대로 한 결과다. Table 4에는 세 모델을 고정한 비교가 있지만, 이 조건의 비용과 지연은 논문에 따로 보고되지 않았다. Table 5는 한쪽 방향만 각각 뺐다. 두 방향을 모두 빼고 같은 초안을 바로 종합한 조건의 점수는 표에 없다. 결과 표에 신뢰구간도 없어 0.61%p처럼 작은 차이는 관측값으로 읽는 편이 맞다.

## **6. 지금 관점: 다른 답을 언제 읽힐까**

앞에서 본 [Scaling Discovery](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)에서는 중간 결과를 공유하는 방식과 각자 풀게 두는 방식을 비교했다. GoA는 초안이 생긴 뒤 어떤 답을 먼저 읽힐지 질문마다 바꾼다. 선택된 모델이 틀린 답에 높은 점수를 주면 그 답이 먼저 퍼질 수도 있다. 동료 점수와 실제 정답을 대조해 보면, 연결을 정하는 단계가 어디서 도움이 되는지 볼 수 있겠다.

같은 세 모델과 초안을 놓고 그대로 종합하는 경우, 한 차례 읽히는 경우, 답을 돌려받는 경우를 비교해 보고 싶다. 정답률과 함께 라우팅·채점·수정에 들어간 호출과 토큰, 사용자 요청부터 답이 나올 때까지의 시간을 잰다. 모델 호출 수가 같아도 서로 기다려야 하는 단계가 늘면 응답 시간은 달라질 수 있다.
