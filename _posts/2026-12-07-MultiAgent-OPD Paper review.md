---
date: 2026-12-07 06:00:00 +0900
title: "[paper review] MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation"
excerpt: "검색 에이전트에게 팀 정답 보상을 주자 보고서는 계속 썼지만 검색 호출은 사라졌다. 검색을 먼저 배운 모델이 검색어와 보고서의 토큰을 채점하자, 질문응답 데이터셋 7개의 평균 정답률은 38.68%였다."
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Multi-Agent
  - Tool Use
  - Paper review
toc: true
toc_sticky: true
field: agent
header:
  image: /assets/images/multiagent-opd/fig1-multiagent-opd-multi-wave-collaboration.png
  teaser: /assets/images/multiagent-opd/fig1-multiagent-opd-multi-wave-collaboration.png
  image_description: "질문 위임과 보고서 전달 흐름, 역할별 학습 신호 (논문 Figure 1)"
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2610.23234v2#page=2)"
---

MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation

[https://arxiv.org/abs/2610.23234](https://arxiv.org/abs/2610.23234)

검색 보고서가 매번 제출되는데 검색 요청은 한 번도 나가지 않았다. 검색 담당자까지 최종 정답만으로 학습시킨 조건에서 생긴 일이다. 검색어와 보고서에 별도 피드백을 준 MultiAgent-OPD는 질의응답 데이터셋 7개에서 **38.68%**를 기록했다. 같은 계층 구조에서 보고서를 프롬프트로 채점한 조건보다 4.06%p 높았다.

MultiAgent-OPD는 Alibaba Group과 Zhejiang University에서 만든 멀티 에이전트 학습 방법이다.

그림과 표는 Yuhan Sun 외 8명의 [arXiv 원문 v2](https://arxiv.org/abs/2610.23234v2)에서 캡션을 제외하고 잘라 실었다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## **1. Introduction**

검색 에이전트가 맞는 근거를 찾아도 Leader가 그 보고서를 빼고 넘기면 최종 답이 틀릴 수 있다. 반대로 검색을 하지 않아도 Answerer가 아는 질문이면 맞힐 수 있다. 최종 정답만 보면 검색을 잘한 경우와 우연히 정답이 나온 경우를 구분하기 어렵다.

보고서를 심사하는 LLM을 따로 부르면 검색 에이전트에게 직접 점수를 줄 수 있다. 다만 보고서에 붙은 점수 하나로는 어떤 검색어를 고치면 좋을지 알기 어렵다. 이 논문은 검색과 요약을 배운 모델이 현재 Searcher의 출력을 토큰(모델이 읽고 쓰는 문자열 단위)별로 채점하게 한다.

![Figure 1. 질문 위임과 보고서 전달 흐름, 역할별 학습 신호](https://momozzing.github.io/assets/images/multiagent-opd/fig1-multiagent-opd-multi-wave-collaboration.png)

*Figure 1 · 질문 위임과 보고서 전달 흐름, 역할별 학습 신호. [원문 PDF 2쪽](https://arxiv.org/pdf/2610.23234v2#page=2)*

## **2. Related Work**

M-GRPO\*는 최종 정답, 출력 형식, 하위 작업에 대한 LLM 평가를 함께 써서 에이전트 팀을 학습시킨다. SD-Search\*는 검색을 보강한 답변 학습에서 검색어를 내는 위치에 추가 학습 신호를 준다. MultiAgent-OPD에서는 Leader가 실제로 위임한 하위 질문과 Searcher가 검색 중에 본 내용을 Teacher에 넣는다.

M-GRPO는 주 에이전트와 하위 에이전트의 모델을 함께 훈련하고, 길이가 다른 하위 에이전트의 실행 기록을 맞춰 학습에 쓰는 방법이다.

SD-Search는 검색을 끝낸 뒤 알게 된 결과를 활용해 검색어 선택을 가르치는 자기 증류 방법이다.

## **3. MultiAgent-OPD**

첫 단계에서는 Searcher 한 번과 Answerer 한 번을 연결한 순차 구조를 학습한다. 둘째 단계에서는 그때 얻은 모델을 고정해 Teacher로 쓰고, Leader를 추가한 팀은 기본 모델에서 새로 학습한다.

<span id="31-preliminaries"></span>Leader는 원래 질문을 보고 하위 질문을 만든다. 한 라운드에 여러 Searcher를 병렬로 부를 수 있다. Searcher는 맡은 하위 질문에 맞춰 검색어를 쓰고, 검색기가 돌려준 문단을 읽고, 검색을 더 하거나 보고서를 쓴다. Leader는 모인 보고서를 본 뒤 다음 검색을 위임하거나 관련 보고서를 골라 Answerer에게 원래 질문과 함께 넘긴다.

세 역할은 프롬프트로 구분하고 Qwen3-4B-Instruct-2507의 가중치를 공유한다. 따라서 어느 역할의 출력으로 학습해도 다른 역할에 쓰이는 가중치가 함께 바뀐다. 학습 중에는 한 번의 답변 요청마다 후보를 다섯 개 만든다. EM(exact match, 표기를 정규화한 답이 정답 문자열과 일치하는지)의 최댓값을 팀 점수로 삼는다. Answerer는 후보마다 자기 EM을 받는다.

Leader 쪽 보상은 같은 질문에 대한 여러 팀 실행 안에서, Answerer 보상은 같은 실행에 속한 다섯 후보 안에서 GRPO\*로 각각 정규화한다. 두 단계 모두 정책 갱신에는 PPO\*의 클리핑 목적함수를 쓴다.

GRPO는 같은 질문에서 뽑은 후보들의 보상을 묶어 비교하고, 그 묶음의 평균과 표준편차로 상대적인 학습 신호를 만드는 강화학습 방법이다.

PPO는 새 정책의 확률이 샘플을 뽑을 때 쓴 정책의 확률과 너무 크게 달라지지 않도록 목적함수 일부를 잘라 갱신 폭을 제한하는 강화학습 방법이다.

### 먼저 검색을 가르치는 이유

<span id="32-stage-i-learn-a-teacher-that-searches-and-summarizes"></span>Searcher는 원래 질문 전체를 받아 검색하고, 보고서를 Answerer에게 바로 넘긴다. Searcher 보상에서 팀 정답이 90%를 차지한다. 나머지 10%는 검색 행동 보너스다. 검색 한 번 후 요약을 쓰면 보너스 항에 0.5, 두 번 이상 검색하고 요약을 쓰면 1을 넣는다. 형식이 잘못된 출력은 총 보상 -1을 받는다.

이때 학습한 모델을 같은 순차 구조로 평가한 결과가 C-MAS + RL이다. 같은 모델을 고정해 둘째 단계의 Teacher로 쓴다.

### 팀의 최종 정답과 검색 과정에 따로 보상 주기

<span id="33-stage-ii-train-the-team-with-role-specific-advantages"></span>Searcher는 검색과 관찰을 번갈아 하는 ReAct\* 방식으로 동작한다. Teacher는 Searcher가 실제로 받은 하위 질문, 검색 결과, 그 토큰 앞까지 이미 생성한 문자열을 본다. 같은 자리에서 학생이 뽑은 토큰에 Teacher와 학생이 각각 준 확률을 비교한다. Teacher의 로그 확률에서 샘플을 뽑을 때의 학생 로그 확률을 빼고 0.01을 곱한다. 값이 양수면 그 토큰을 뽑는 쪽으로, 음수면 덜 뽑는 쪽으로 학습 신호가 들어간다. 학생이 직접 쓴 출력에만 피드백을 주므로 검색기가 붙인 문단과 패딩은 빠진다. 팀 답이 틀렸거나 같은 질문의 모든 팀이 같은 점수를 받아도 Teacher의 토큰별 평가를 쓸 수 있다.

아래 그림은 같은 질문을 푼 팀들 사이의 비교와 한 팀 안의 후보 비교를 나눠 보여준다.

![Figure 2. Leader와 Answerer의 보상 비교 범위, Searcher에서 채점하는 토큰 범위](https://momozzing.github.io/assets/images/multiagent-opd/fig2-role-selective-process-supervision.png)

*Figure 2 · Leader와 Answerer의 보상 비교 범위, Searcher에서 채점하는 토큰 범위. [원문 PDF 5쪽](https://arxiv.org/pdf/2610.23234v2#page=5)*

Leader는 팀 정답에 90%, 검색이 일어난 단계 수에 10%를 건다. 검색 단계 보너스는 여섯 단계에서 상한에 닿는다. Answerer는 각 후보의 정답으로 배운다. 두 역할의 보상에는 고정된 Teacher 정책에서 멀어지는 정도에 대한 작은 벌점도 들어간다. 평가할 때는 학습된 학생 모델 하나가 세 역할을 모두 맡는다.

ReAct는 모델이 추론을 쓰고 다음 행동을 골라 실행한 뒤, 받은 관찰을 바탕으로 다음 추론을 이어가는 방법이다.

## **4. Experiments**

NQ(Natural Questions, 실제 검색 질문을 모은 데이터셋)와 HotpotQA(여러 문서의 근거를 잇는 질문응답 데이터셋)로 학습했다. 시험에는 영어 공개 질문응답 데이터셋 7개에서 고정한 5,000개 질문을 썼다. 시스템은 같은 기반 모델과 검색기를 쓰고, 검색기는 질의당 문단 세 개를 돌려준다. 순차 구조는 최대 5단계, 계층 구조는 최대 12단계까지 실행한다.

평가에서는 답변 요청마다 후보를 하나씩 만들고, 질문마다 전체 실행을 네 번 반복한다. avg@4는 네 번의 EM 평균으로, 무작위 한 번의 성공률을 추정한다. pass@4는 네 번 중 한 번이라도 맞힌 질문의 비율이다. macro는 데이터셋별로 지표를 계산한 뒤 일곱 값에 같은 가중치를 준 평균이다. 정해진 답변 형식에서 답을 꺼내지 못한 실행은 오답으로 센다.

### 같은 질문에 네 번 답하게 한 결과

<span id="41-main-results"></span>아래 표는 앞의 일곱 데이터셋에서 순차 구조, 계층 구조, 기존 강화학습 검색 에이전트의 avg@4와 pass@4를 비교한다.

![Table 1. 일곱 질의응답 데이터셋의 평균 정답률과 네 번 중 한 번 이상 맞힌 비율](https://momozzing.github.io/assets/images/multiagent-opd/table1-main-results-avg.png)

*Table 1 · 일곱 질의응답 데이터셋의 평균 정답률과 네 번 중 한 번 이상 맞힌 비율. [원문 PDF 7쪽](https://arxiv.org/pdf/2610.23234v2#page=7)*

MultiAgent-OPD의 macro avg@4는 38.68%였다. 같은 계층 구조의 보고서를 프롬프트로 평가해 훈련한 Prompted Critic은 34.62%, 검색과 답변을 순차로 연결한 C-MAS + RL은 36.07%였다. 평균 순위가 개별 데이터셋의 순위와 같지는 않았다. PopQA에서는 MemSearcher 36.8%, MultiAgent-OPD 33.6%였고, 2Wiki에서도 각각 38.3%, 34.0%였다. 외부 방법과의 수치 비교에는 문항별 차이로 계산한 신뢰구간이 없다. Table 1의 결과는 한 번 학습한 뒤 검증 점수가 가장 높았던 시점에 가까운 체크포인트로 평가했다.

같은 문항에 답한 두 대조군과 다시 비교하면, Prompted Critic과의 차이는 +4.06%p, C-MAS + RL과의 차이는 +2.61%p다. 질문을 재표집하면서 질문별 네 시도를 묶어 둔 95% 구간은 각각 +2.98~+5.12%p, +1.49~+3.73%p였다.

학습하지 않은 계층 구조 H-MAS base는 28.60%, 순차 구조 C-MAS base는 25.09%였다. 순차 학습 모델과 비교하면 여러 사실을 연결하는 Bamboogle에서 39.4%에서 46.8%로 가장 크게 올랐다. NQ에서는 순차 학습 모델이 43.7%, MultiAgent-OPD가 42.3%였다. 외부 검색 에이전트 중 macro avg@4가 가장 높은 Tree-GRPO\*는 37.37%였다. 외부 기준선은 집계 점수로 비교했다.

Tree-GRPO는 에이전트 실행 중 갈라지는 여러 선택을 트리로 샘플링하고, 최종 보상을 바탕으로 각 단계의 학습 신호를 계산하는 방법이다.

### 보고서를 쓰면서도 검색을 멈춘 이유

<span id="42-diagnostic-comparisons"></span>아래 표는 같은 일곱 데이터셋에서 계층 구조를 유지하고 Searcher 학습만 바꾼 실험이다. 모두 학습 500단계의 체크포인트(저장된 모델 상태)를 평가했다.

![Table 3. Searcher 학습 신호와 Teacher를 바꿨을 때의 avg@4와 pass@4](https://momozzing.github.io/assets/images/multiagent-opd/table3-diagnostic-comparisons-searcher.png)

*Table 3 · Searcher 학습 신호와 Teacher를 바꿨을 때의 avg@4와 pass@4. [원문 PDF 8쪽](https://arxiv.org/pdf/2610.23234v2#page=8)*

Searcher에게도 최종 정답 보상을 주자 macro avg@4가 17.78%까지 내려갔다. 시험 실행 20,000건에서 기록된 검색 호출은 0건이었다. 그런데 99.51%는 하위 질문과 보고서를 만들었고, 99.03%는 최종 답변까지 냈다. 보고서가 돌아왔는지만 보면 검색이 사라진 걸 지나칠 수 있다.

검색 학습 전의 기본 모델을 Teacher로 쓰면 29.50%, Searcher의 직접 학습 손실을 끄면 29.82%였다. 직접 손실을 끈 경우에도 Leader와 Answerer가 공유 가중치를 갱신하므로 Searcher의 동작은 바뀔 수 있다.

<span id="43-training-dynamics"></span>Figure 3의 검증 기록에서 MultiAgent-OPD는 학습 중반까지 올라갔고, 세 방법을 함께 볼 수 있는 후반 구간에서 가장 높았다. C-MAS + RL은 상승이 둔해졌고 Prompted Critic은 초반에 오른 뒤 내려갔다. 방법마다 한 번의 학습 기록을 평활화해서 그렸고, 가로축은 학습 단계 수다. 학습을 다시 했을 때 같은 차이가 나는지와 단계당 연산량은 이 그래프로 확인하기 어렵다.

![Figure 3. 각 방법의 학습 진행에 따른 검증 정답률 추이](https://momozzing.github.io/assets/images/multiagent-opd/fig3-validation.png)

*Figure 3 · 각 방법의 학습 진행에 따른 검증 정답률 추이. [원문 PDF 9쪽](https://arxiv.org/pdf/2610.23234v2#page=9)*

### 정답을 반복해서 찾는 데 든 비용

<span id="44-answer-coverage-and-consistency"></span>MultiAgent-OPD의 macro pass@4는 48.73%였다. C-MAS + RL은 45.97%, Prompted Critic은 45.96%였다. 네 번 다 맞힌 질문은 각각 29.27%, 27.05%, 23.24%였다. 실제로 네 답 중 하나를 사용자에게 고르는 규칙은 이 비교에 들어 있지 않다.

![Table 4. 한 질문을 네 번 풀었을 때 평균, 한 번 이상 정답, 모두 정답인 비율](https://momozzing.github.io/assets/images/multiagent-opd/table4-success-across-four.png)

*Table 4 · 한 질문을 네 번 풀었을 때 평균, 한 번 이상 정답, 모두 정답인 비율. [원문 PDF 10쪽](https://arxiv.org/pdf/2610.23234v2#page=10)*

<span id="45-inference-resource-usage"></span>아래 그림은 실행당 검색 호출, 입력 토큰, 출력 토큰 각각을 정확도와 나란히 놓은 것이다.

![Figure 4. 시스템별 정확도와 검색 호출·입출력 토큰 수](https://momozzing.github.io/assets/images/multiagent-opd/fig4-correctness-recorded-inference.png)

*Figure 4 · 시스템별 정확도와 검색 호출·입출력 토큰 수. [원문 PDF 10쪽](https://arxiv.org/pdf/2610.23234v2#page=10)*

MultiAgent-OPD는 실행당 검색 5.39회와 입력 9,172토큰을 썼다. Prompted Critic은 4.45회와 6,786토큰, C-MAS + RL은 2.86회와 3,886토큰이었다. Prompted Critic과 비교하면 입력 토큰은 35.2% 늘고 출력은 885토큰에서 697토큰으로 줄었다. 입력 토큰 합계는 매 호출에서 다시 들어간 이력도 센다. 이 수치로 지연 시간이나 서비스 비용을 계산하기는 어렵다.

## **5. Conclusion**

단순한 검색·답변 흐름에서 배운 정책을 Teacher로 써서 계층 구조의 검색 에이전트를 학습했다. 이 설정에서 정답률과 네 번의 답변 일관성은 올라갔고, 검색 호출과 입력 토큰도 늘었다.

<span id="limitations"></span>하나의 4B 기반 모델과 영어 공개 질문응답에 한정된 실험이다. 질문을 다시 뽑은 구간은 이미 학습한 모델들의 비교이고, 독립 학습을 반복했을 때의 차이는 알기 어렵다. 검색 횟수나 토큰 예산을 맞춘 비교도 없다. EM은 문자열에 의존하므로 다른 표현의 정답이나 근거의 타당성까지 평가하기 어렵다.

Teacher는 원래 질문 전체로 학습했고, 실제 둘째 단계에서는 쪼갠 하위 질문을 본다. 토큰 점수는 Teacher가 그 선택을 얼마나 선호하는지 보여준다. 그 선택이 최종 정답에 얼마나 기여했는지 알려면 별도 비교가 필요하다. Teacher도 틀릴 수 있고, Teacher와 학생이 같은 토큰을 기준으로 확률을 비교할 수 있어야 한다.

## **6. 지금 관점: 검색 보고서를 어디부터 점검할까**

앞에서 본 [ReAct Paper review](https://momozzing.github.io/paper%20review/ReAct-Paper-review/)는 행동과 관찰을 다음 판단에 다시 넣는 흐름을 다뤘다. 여기서는 그 흐름을 하위 에이전트에 넣고, 밖으로는 보고서만 보낸다. 보고서만 저장하면 처음부터 검색을 안 한 건지, 검색했는데 필요한 문단을 못 찾은 건지 나중에 가려내기 어렵다. 위임한 하위 질문, 실제 검색어와 반환 문단, Leader가 채택한 보고서 ID를 함께 남기면 어느 지점에서 근거가 빠졌는지 따라갈 수 있다.

보고서에 제대로 찾은 사실이 있는데도 최종 답이 틀렸다면 먼저 그 보고서가 Answerer에게 전달됐는지 보고 싶다. 전달됐다면 답변이 그 근거를 썼는지, 전달되지 않았다면 Leader가 어떤 기준으로 뺐는지 볼 수 있다. 계층 구조를 도입할지는 호출 수나 입력 토큰 상한을 맞춰 두고 같은 질문으로 비교해 보고 싶다. 정답률과 함께 근거가 보고서에 들어온 비율, 그 보고서를 채택한 비율, 요청이 끝날 때까지 걸린 시간을 보면 어느 단계에 예산을 쓸지 판단하기 쉬워진다.
