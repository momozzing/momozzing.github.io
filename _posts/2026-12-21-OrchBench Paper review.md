---
date: 2026-12-21 06:00:00 +0900
title: "OrchBench Paper review"
excerpt: "OrchBench는 워커를 호출하기 전에 역할 배정과 작업 간 정보 전달을 평가한다. MultiAgentBench에서 실제 실행 토큰의 1.3%로 비교했고, 단일 에이전트와의 품질 차이는 컨텍스트가 커지면서 줄었다."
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
  image: /assets/images/orchbench/fig1-comparison-between-conventional.png
  teaser: /assets/images/orchbench/fig1-comparison-between-conventional.png
  image_description: "Figure 1. 기존 종단 간 멀티 에이전트 평가와 OrchBench의 결정적 시뮬레이션 비교"
  caption: "[원문 Figure 1 · PDF 1쪽](https://arxiv.org/pdf/2607.25656v1#page=1)"
---

<style>
.page__hero-image[src$="/orchbench/fig1-comparison-between-conventional.png"] {
  display: block;
  max-width: 627px;
  margin-inline: auto;
}
</style>

OrchBench: Evaluating Multi-Agent Orchestration Plans in Isolation via Deterministic Simulation

[https://arxiv.org/abs/2607.25656](https://arxiv.org/abs/2607.25656)

앞 단계에서 자료를 정확히 찾아도 다음 담당자에게 전달하지 않으면 답에 쓸 수 없다. OrchBench는 계획에 적힌 작업 순서와 전달 경로를 시뮬레이션해 이런 누락을 찾는다. MultiAgentBench에서 쓴 토큰은 실제 실행의 **약 1.3%**였다. 이 저렴한 평가로 실제 답변의 품질과 모델 순위를 어디까지 가늠할 수 있을까?

OrchBench는 푸단대, 중관춘 아카데미, 런던 퀸메리대 연구진이 만든 멀티 에이전트 작업 계획 평가 도구다.

그림과 표는 Ren 외의 [논문 v1](https://arxiv.org/abs/2607.25656v1)에서 인용했다.

## **1. Introduction**

멀티 에이전트 시스템을 끝까지 실행하면 최종 답은 볼 수 있다. 답이 틀렸을 때 어느 에이전트의 추론이 틀렸는지, 필요한 자료를 전달하지 않았는지, 도구 호출이 실패했는지를 구별하기는 어렵다. 워크플로가 길어지면 같은 과제에서 배정과 전달 규칙을 바꿔가며 실행하는 데 드는 토큰과 시간도 늘어난다.

OrchBench는 실행 전에 계획의 구조를 별도로 평가한다. 과제 분해와 의존성은 고정하고, 플래너가 바꾸는 부분은 담당자 배정과 담당자 사이의 결과 전달이다. 같은 과제와 계획을 주면 시뮬레이터가 같은 점수와 누락 기록을 돌려준다. 계획 점수가 실제 실행 품질과 얼마나 맞는지는 별도 실험에서 비교한다.

![Figure 1. 기존 종단 간 멀티 에이전트 평가와 OrchBench 시뮬레이션의 차이](https://momozzing.github.io/assets/images/orchbench/fig1-comparison-between-conventional.png)

*Figure 1 · 기존 종단 간 멀티 에이전트 평가와 OrchBench 시뮬레이션의 차이. [원문 PDF 1쪽](https://arxiv.org/pdf/2607.25656v1#page=1)*

## **2. Related Work**

실행형 벤치마크는 브라우저, 코드, 도구가 있는 환경에서 과제를 끝까지 수행하는 능력을 본다. MultiAgentBench(멀티 에이전트의 과제 수행과 협업을 평가하는 벤치마크)는 협업 과정도 측정한다. 워크플로 구조를 레퍼런스와 비교하는 벤치마크와, 각자 가진 정보를 대화로 합치는 능력을 재는 벤치마크도 있다. OrchBench의 평가 대상은 실행 전에 작성하는 배정, 스케줄, 전달 및 압축 계획이다.

## **3. Problem Formulation**

입력은 DAG(방향이 있고 순환이 없는 그래프)와 에이전트별 컨텍스트 한도, 에이전트 수 상한이다. 노드는 하위 작업이다. 간선은 뒤 작업이 앞 작업의 결과를 필요로 한다는 뜻이다. 각 작업에 입력·실행·출력 토큰 예산, 시간 예산, 압축 민감도가 붙는다.

플래너는 작업마다 담당 에이전트를 하나 지정한다. 의존성이 같은 에이전트 안에 있으면 앞 결과를 로컬에서 재사용한다. 담당자가 다르면 전달 항목을 선언하고 보존할 비율을 지정한다. 필요한 전달을 선언하지 않으면 누락으로 집계한다. 반대로 의존성이 없는 작업 쌍의 전달을 선언하면 유효하지 않은 계획으로 처리한다.

## **4. Methodology**

![Figure 2. DAG 구성, 오케스트레이션 계획, 결정적 시뮬레이션으로 이어지는 OrchBench 구조](https://momozzing.github.io/assets/images/orchbench/fig2-benchmark-design-overview.png)

*Figure 2 · DAG 구성, 오케스트레이션 계획, 결정적 시뮬레이션으로 이어지는 OrchBench 구조. [원문 PDF 3쪽](https://arxiv.org/pdf/2607.25656v1#page=3)*

<span id="41-dag-construction"></span>실제 데이터셋에서 출발 과제를 뽑고, 하위 작업으로 나누기 적합한 과제를 고른다. 생성기는 목표 작업 수와 병렬성에 맞춰 초안을 만든다. 형식을 보는 평가기와 작업 분해의 의미를 보는 평가기가 확인하고, 생성기가 피드백을 받아 수정한다.

병렬성은 전체 작업을 직렬로 처리할 때의 시간과 임계 경로(병렬 처리를 늘려도 남는 가장 긴 의존 경로)의 시간으로 정의한다. 두 시간의 차이 중 99%를 줄일 수 있는 최소 워커 수를 전체 작업 수로 나눈다. 같은 100개 작업이라도 순서대로 처리해야 하는 일이 많은 그래프와 독립 분기가 많은 그래프를 구별할 수 있다.

<span id="42-orchestration-planning"></span>플래너는 작업별 배정을 한 줄씩 나열하는 대신 선언형 JSON을 쓴다. 워커 그룹, 먼저 적용할 배정 규칙, 일치하는 규칙이 없을 때의 기본 배정, 전달 규칙을 적는다. 해석기는 그 규칙을 실제 노드별 담당자와 간선별 전달 목록으로 펼친다.

보존 비율을 크게 잡으면 그만큼 더 많은 토큰이 상대 컨텍스트에 들어간다. 비율을 줄이면 공간을 아낄 수 있고, 압축에 민감한 결과는 시뮬레이션 품질이 더 많이 떨어진다. 의존성이 강한 두 작업을 한 에이전트에 둘 때와 나눠서 병렬 실행할 때의 차이가 여기서 생긴다.

<span id="43-deterministic-simulation"></span>시뮬레이터는 작업을 위상 순서(앞 작업이 먼저 오는 순서)로 처리한다. 각 작업은 모든 선행 작업이 끝나고 자기 담당 에이전트가 비었을 때 시작한다. 같은 에이전트의 작업은 순차 실행하고, 서로 다른 에이전트의 독립 작업은 시간이 겹칠 수 있다.

다른 에이전트의 결과를 가져오면 보존 비율에 따라 전달 토큰과 남은 품질을 계산한다. 기본 설정에서 전달을 빠뜨리면 그 결과가 후속 작업에 기여하는 품질에 0.5를 곱한다. 이 누락에는 전달 시간이나 토큰을 추가하지 않는다. 컨텍스트 상한을 넘으면 메모리에 남아 있는 결과를 압축하고, 앞으로 쓰지 않을 결과는 해제한다. 후속 작업의 품질은 받을 수 있는 선행 결과 품질의 기하평균에서 계산한다. 이 값은 실제 답변을 채점한 값과 구별해 읽어야 한다.

## **5. Experiment Settings**

Finance Agent(금융 조사), DS-1000(데이터 과학 코딩), Qasper(논문 질의응답), BIRD-SQL(데이터베이스 질의를 만드는 text-to-SQL)에서 과제를 뽑았다. 주 실험에는 DAG 240개를 만들었고, 작업 수는 10·20·50·100개다. 확장 실험은 200·500·1,000개 작업까지 늘렸다. 표준 실행에서 허용한 에이전트 수 상한은 100명이다.

검증에는 GLM-5.1과 DeepSeek-V4-Flash 등을 포함한 모델 6개를 썼다. 주 실험에는 GPT-5.5, Gemini-3.1-Pro-Preview, Claude-Opus-4.8도 포함한다. 실제 실행과의 주 비교는 MultiAgentBench에서 Claude Code의 동적 워크플로 설정으로 수행했다.

품질은 뒤 작업이 없는 마지막 노드들의 결과 품질을 같은 비중으로 평균한 값이다. 스케줄 효율은 임계 경로 시간을 전체 완료 시간으로 나눈 값이다. 토큰 효율은 한 에이전트의 직렬 실행 토큰을 계획의 토큰으로 나눈 값이다. 두 효율 점수는 1에서 상한을 두고, 최종 점수는 품질, 시간 효율, 토큰 효율을 각각 3분의 1씩 반영한 산술평균이다.

## **6. Results and Discussion**

### 계획 점수로 실제 품질을 가늠할 수 있을까

<span id="61-benchmark-validation"></span>6개 모델의 평균을 비교했을 때, 시뮬레이션 종합 점수와 실제 Claude Code 과제 품질의 피어슨 상관계수(값의 선형 관계)는 0.816이었다. 스피어먼 상관계수(순위의 관계)는 0.771이었다. 두 검정의 p값은 각각 0.047과 0.103이다. 여섯 점에서는 양의 선형 관계가 관찰됐지만, 순위의 일치까지 5% 유의수준에서 확인되지는 않았다.

![Table 2. 시뮬레이션 지표와 실제 실행 결과의 상관계수](https://momozzing.github.io/assets/images/orchbench/table2-correlations-between-metrics.png)

*Table 2 · 시뮬레이션 지표와 실제 실행 결과의 상관계수. [원문 PDF 5쪽](https://arxiv.org/pdf/2607.25656v1#page=5)*

[Table 3](https://arxiv.org/pdf/2607.25656v1#page=5)에서 모델을 하나씩 제외하면 피어슨 상관계수는 모두 양수였다. Doubao-Mini를 뺐을 때 0.421, GLM-5.1을 뺐을 때 0.949로 범위는 넓었다. 이 점수 하나로 실제 사용할 모델의 순위를 정하기에는 표본이 작다. 시뮬레이션 시간과 실제 시간 간 피어슨 상관은 −0.264, 토큰 사용량 간 상관은 −0.607이었다. Figure 3에서 실행 도구를 Claude Code에서 OpenHands로 바꾸면 품질과의 피어슨 상관도 0.82에서 0.63으로 달라진다.

![Figure 3. 실행 프레임워크별 품질 평가의 상관관계](https://momozzing.github.io/assets/images/orchbench/fig3-correlations-between-orchbench.png)

*Figure 3 · 실행 프레임워크별 품질 평가의 상관관계. [원문 PDF 5쪽](https://arxiv.org/pdf/2607.25656v1#page=5)*

### 작업 수가 늘어날 때 빠지는 정보

<span id="62-evaluating-orchestration"></span>10개 작업에서 모델별 평균 전달 누락은 0.00~0.43건, 100개 작업에서는 0.07~22.70건이었다. 100개 작업에서 Gemini-3.1-Pro와 Doubao-Seed-2.0-Mini의 선언 에이전트 수는 각각 63.23명과 63.80명이었다. 전달 누락은 0.07건과 22.70건, 품질은 0.690과 0.443으로 벌어졌다. 종합 점수로 보면 0.573과 0.493이다. 시간과 토큰 효율까지 평균하면 전달 누락이 품질에 미친 차이가 작아 보인다.
[Table 5](https://arxiv.org/pdf/2607.25656v1#page=6)의 100개 작업 조건에서 전달 충족률과 품질 간 상관은 0.614이고, 에이전트 수와 품질 간 상관은 -0.021이다.

![Table 4. DAG 작업 수별 모델 성능과 평균 전달 누락](https://momozzing.github.io/assets/images/orchbench/table4-main-results-across.png)

*Table 4 · DAG 작업 수별 모델 성능과 평균 전달 누락. [원문 PDF 6쪽](https://arxiv.org/pdf/2607.25656v1#page=6)*

500개 작업에서 1,000개로 늘리면 Claude의 전달 충족률은 0.981에서 0.441로, DeepSeek-V4-Flash는 0.981에서 0.398로 떨어졌다. Gemini는 이 설정에서도 요구된 전달을 모두 충족했다.

![Figure 5. 작업 수가 200개에서 1,000개로 늘면서 변한 정보 전달과 효율](https://momozzing.github.io/assets/images/orchbench/fig5-extreme-scale.png)

*Figure 5 · 작업 수가 200개에서 1,000개로 늘면서 변한 정보 전달과 효율. [원문 PDF 7쪽](https://arxiv.org/pdf/2607.25656v1#page=7)*

같은 50개 DAG에서 에이전트 수 상한을 16에서 64로 올리면 에이전트 수는 두 배 넘게 늘었고, 종합 점수는 거의 그대로였다.

![Figure 4. 허용한 에이전트 수에 따른 실제 배정 인원과 품질 및 종합 점수](https://momozzing.github.io/assets/images/orchbench/fig4-agent-cap.png)

*Figure 4 · 허용한 에이전트 수에 따른 실제 배정 인원과 품질 및 종합 점수. [원문 PDF 6쪽](https://arxiv.org/pdf/2607.25656v1#page=6)*

### 컨텍스트 크기에 따라 달라지는 분업의 효과

단일 에이전트 직렬 실행과 멀티 에이전트 실행도 같은 50개 DAG에서 각각 비교했다. 단일 에이전트에서는 작업 간 결과를 로컬에서 재사용하므로 에이전트 사이의 전달이 없다.

![Table 6. 컨텍스트 한도별 단일·멀티 에이전트의 품질과 종합 점수](https://momozzing.github.io/assets/images/orchbench/table6-single-multi-agent-performance.png)

*Table 6 · 컨텍스트 한도별 단일·멀티 에이전트의 품질과 종합 점수. [원문 PDF 7쪽](https://arxiv.org/pdf/2607.25656v1#page=7)*

16k에서는 단일 에이전트 품질 0.423, 멀티 에이전트 평균 품질 0.725로 0.302 차이였다. 128k에서는 0.852와 0.859로 격차가 0.007까지 줄었다. 128k에서도 100개 작업을 포함한 전체 평균은 멀티 에이전트 쪽이 조금 높았고, 10·20·50개 작업만 보면 단일 에이전트의 품질이 앞섰다.

### 시뮬레이션으로 아끼는 비용

Table 8은 두 벤치마크에서 계획을 실행하는 비용과 시뮬레이션으로 평가하는 비용을 비교한다. WideSearch에서는 시뮬레이션에 쓴 토큰이 실제 실행의 약 389분의 1, 시간은 약 110분의 1이었다. MultiAgentBench에서는 다음과 같았다.

![Table 8. 실행과 시뮬레이션의 과제당 토큰과 경과 시간](https://momozzing.github.io/assets/images/orchbench/table8-average-resource-consumption.png)

*Table 8 · 실행과 시뮬레이션의 과제당 토큰과 경과 시간. [원문 PDF 7쪽](https://arxiv.org/pdf/2607.25656v1#page=7)*

과제당 평균 383.09K 토큰과 5.61분이 들던 실험에서, OrchBench는 5.16K 토큰과 0.58분을 썼다. 실제 실행 대비 토큰은 약 1.3%, 시간은 약 10.3%다. 이 수치는 계획을 평가할 때 든 비용이다. 최종 답을 만들려면 선택한 계획을 실행하는 비용이 별도로 든다. 이 비교는 평가를 실행하는 데 든 자원이다. 같은 계획을 실제 배포했을 때 워커들이 얼마나 빨라지는지는 별도로 확인해야 한다.

### 계획을 고치면 실제 답도 좋아질까

논문은 시뮬레이터가 찾은 역할 간 전달을 한 건 추가하는 실험도 했다.

MultiAgentBench 20개 과제에서 실행 모델은 DeepSeek-V4-Flash, 평가 모델은 DeepSeek-V4-Pro였다. 효과가 있는 추가 전달을 찾지 못하면 기존 계획을 그대로 썼다. 실제 실행 평가 평균은 5점 만점에 3.754에서 4.150으로 올랐다. 같은 표에서 속도 점수는 0.9231에서 0.9163으로, 토큰 효율은 0.6858에서 0.6421로 내려갔다. 평가 모델 한 개가 20개 과제에 매긴 결과로, 반복 실행에 따른 변동 폭은 제시되지 않았다.

![Table 9. 기존 계획과 보완 계획의 시뮬레이션 지표와 실제 실행 점수](https://momozzing.github.io/assets/images/orchbench/table9-simulator-guided-workflow-refinement.png)

*Table 9 · 기존 계획과 보완 계획의 시뮬레이션 지표와 실제 실행 점수. [원문 PDF 7쪽](https://arxiv.org/pdf/2607.25656v1#page=7)*

## **7. Conclusion**

OrchBench는 미리 정해진 그래프에서 담당자 배정과 결과 전달 계획을 빠르게 비교한다. 컨텍스트가 좁을 때 작업 상태를 나눠 든 이득이 컸고, 컨텍스트를 넓히면 단일 에이전트와의 품질 차이는 작아졌다.

평가에는 사전에 정해진 의존성과 압축 민감도가 들어간다. 런타임에 의존성이 바뀌거나 생성된 그래프 자체에서 필요한 작업이 빠지면 그 상황은 이 점수에 직접 반영되지 않는다. 전달 충족률과 품질의 관계에는 누락 때 품질을 감점하는 시뮬레이터 설계가 이미 들어 있다. 실행 품질과의 상관은 여섯 모델 평균에 근거하고, 시간과 토큰은 실제 실행 환경에 따라 달라졌다.

## **8. 지금 관점: 워커를 더 붙이기 전에 무엇을 볼까**

앞에서 본 [Scaling Discovery Paper review](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)는 같은 문제를 푸는 에이전트들이 중간 결과를 공유할 때, 독립 실행보다 나아지는 조건을 비교했다. OrchBench에서는 후속 작업이 반드시 받아야 할 결과를 의존성으로 표시한다. 계획이 그 결과를 제대로 넘기는지 실제 워커 호출 전에 검사할 수 있다.

실행 로그에서 산출물 ID와 소비한 작업 ID를 함께 남기면, 계획에 전달이 있었는지와 실행에서 실제로 소비했는지를 따로 대조할 수 있겠다. 두 작업을 한 에이전트에 둔 구성과 분리한 구성을 비교한다면, 결과를 다시 찾거나 요약하는 호출도 토큰과 경과 시간에 포함하고 싶다.

계획에서 전달이 빠지면 안 되는 산출물을 찾아내는 데는 시뮬레이션이 맞아 보인다. 압축 후 어떤 근거가 살아남는지, 실제 도구 호출 실패나 호출 제한에서 얼마나 지연되는지는 대표 과제를 같은 실행 환경에서 돌려 확인할 부분이다.
