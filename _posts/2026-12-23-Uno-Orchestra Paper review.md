---
date: 2026-12-23 06:00:00 +0900
title: "[paper review] Uno-Orchestra: Parsimonious Agent Routing via Selective Delegation"
excerpt: "질문을 쪼갤지, 누구에게 어떤 일을 맡길지 한 모델이 정한다. 13개 벤치마크에서 한 번에 맞힌 비율은 평균 77.0%였다. 비용을 아꼈다는데 응답 시간도 줄었을까?"
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Multi-Agent
  - Planning
  - Paper review
toc: true
toc_sticky: true
field: agent
header:
  image: /assets/images/uno-orchestra/fig1-llm-orchestration-paradigms.png
  teaser: /assets/images/uno-orchestra/fig1-llm-orchestration-paradigms.png
  image_description: "질문마다 모델을 고르는 방식, 하위 에이전트를 쓰는 방식, 하위 작업마다 모델과 동작을 고르는 Uno-Orchestra (논문 Figure 1)"
  caption: "[Cui 외, Uno-Orchestra v1, Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2605.05007v1#page=2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)"
---

Uno-Orchestra: Parsimonious Agent Routing via Selective Delegation

[arXiv 2605.05007v1](https://arxiv.org/abs/2605.05007v1)

사라진 커밋을 찾아 병합해 달라고 했더니 에이전트 셋이 달라붙었다.
둘은 저장소를 한 번도 열어 보지 않고 Git 사용법을 설명했다.
나머지 하나는 커밋을 찾아냈지만 충돌을 해결하면서 자기소개 내용을 바꿔 버렸다.
저자들이 학습 자료를 만들다 만난 [실패 사례](https://arxiv.org/pdf/2605.05007v1#page=31)다.
이 문제는 강화학습용으로 옮겼고, 교사 모델에게는 다음부터 검증 작업을 따로 맡기라는 지침을 추가했다.
세 번 호출할 수 있다면 그중 한 번은 병합 결과를 확인하는 데 쓰는 편이 낫지 않을까?

Uno-Orchestra는 질문에 직접 답할지, 일을 쪼개서 어느 모델에 어떤 동작을 맡길지 결정하는 라우터다.
13개 벤치마크에서 pass@1(한 번 시도해 맞힌 비율)을 단순 평균하면 Uno-Orchestra는 77.0%, AgentOrchestra\*는 66.2%다.
논문이 보고한 질문당 평균 추론 비용은 각각 0.1011달러와 1.2118달러다.
두 방식의 응답 시간 차이는 원문에서 확인할 수 없다.

AgentOrchestra: 상위 에이전트가 과제를 나누고 하위 에이전트의 작업을 조율하는 계층형 시스템이다.

## **1. Introduction**

### 두 지역의 검색을 따로 맡길 수 있을까

[Figure 2(A)](https://arxiv.org/pdf/2605.05007v1#page=4)에는 에펠탑과 자유의 여신상에서 각각 반경 10km 안에 있는 장소를 찾아 달라는 질문이 나온다.
두 지역을 동시에 검색할 수 있지만 두 목록을 합치려면 양쪽 결과를 기다려야 한다.
질문 전체를 한 모델에 넘기는 라우터는 어느 검색을 동시에 실행할지 정하지 않는다.

검색과 취합을 누가 맡을지 미리 정해 놓으면 일을 나누는 방식이 달라져도 배정 규칙은 그대로다.
아래 Figure 1의 C에서는 하위 작업마다 모델과 동작을 한 쌍으로 고른다.
A와 B의 가위표는 저자들이 그린 예시다.

[![질문 단위 라우팅과 계층형 위임, 하위 작업별 모델·동작 선택의 차이 (논문 Figure 1)](https://momozzing.github.io/assets/images/uno-orchestra/fig1-llm-orchestration-paradigms.png)](https://momozzing.github.io/assets/images/uno-orchestra/fig1-llm-orchestration-paradigms.png)
[대표 이미지와 본문 그림 출처 · Cui 외, Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2605.05007v1#page=2)

## **2. Related Work**

### 작업을 나누는 쪽과 담당자를 고르는 쪽이 다르면

모델의 능력 설명을 보고 별도 학습 없이 고르기도 하고, 여러 번 호출한 결과로 배정을 학습하기도 한다.
일부 연구는 호출 비용도 함께 고려했다.
계층형 시스템에서는 계획기가 작업을 나누고 정해 둔 규칙이나 프롬프트로 담당자를 고르는 경우가 많았다.
저자들은 일을 몇 개로 나눌지에 따라 호출 비용도 달라지니 두 결정을 같은 기준으로 학습하자고 제안한다.

### 마지막에 받은 점수를 어느 결정에 돌릴까

GRPO\*를 여러 차례 호출하는 작업에 그대로 쓰면 한 실행의 모든 턴이 같은 상대 평가를 받는다.
첫 검색은 적절했는데 취합을 너무 일찍 끝냈다면 두 결정에 같은 점수를 주기 어렵다.
선행 연구에서는 같은 시점의 행동끼리 비교하거나, 앞부분이 같은 실행을 여러 갈래로 이어서 뒷부분만 비교했다.

GRPO: 같은 질문에 대해 여러 번 시도한 결과를 그룹 안에서 비교해 상대적으로 보상이 높은 행동의 확률을 높이는 강화학습 방법이다.

## **3. Preliminary**

### 모델이 할 수 있는 동작은 어디까지인가

작업을 받는 모델을 워커, 워커에게 맡길 수 있는 동작 하나를 primitive라고 한다.
문서 읽기, 데이터베이스 조회, 파이썬 실행처럼 동작별로 입력과 기대하는 결과가 정해져 있다.
라우터는 [Table 6의 동작 목록](https://arxiv.org/pdf/2605.05007v1#page=17) 중 해당 워커가 지원하는 것만 고를 수 있다.

### 워커가 보낸 결과와 채점 결과는 어떻게 다른가

워커가 돌려준 검색 결과나 실행 기록은 다음 결정을 내릴 때 읽는 관찰값이다.
라우터는 원래 질문과 지금까지의 결정, 관찰값을 보고 다음 행동을 고른다.
최종 답이 나오면 수학은 식의 동치 여부, 코드는 테스트 통과 여부, 도구 호출은 정해진 형식과의 일치 여부 등으로 채점한다.
이때 나온 성공 여부와 누적 호출 비용이 한 번의 실행을 평가하는 기준이 된다.

## **4. Method**

### 나눌 일과 맡길 곳을 한 번에 적는다

라우터가 직접 답할 수 있으면 워커를 호출하지 않고 끝낸다.
위임할 때는 같은 턴에 하위 작업과 선행 작업 번호를 적고 각 작업의 모델, 동작, 지시문을 이어 쓴다.
앞에서 정한 계획을 별도 모델에 다시 읽힐 필요가 없다.

그림 A의 두 지역 검색처럼 서로의 답이 필요 없는 작업은 병렬로 보낸다.
두 결과가 모두 있어야 하는 취합 작업에는 앞선 작업 두 개의 번호를 붙인다.
결과를 받아 확인하다가 누락을 발견하면 다시 계획할 수 있다.
그림 B는 이런 실행 기록을 따라 하는 단계와 직접 여러 경로를 시도하는 단계를 보여 준다.

[![두 지역 검색을 나눠 맡기고 결과를 받는 과정과 지도학습·강화학습 단계 (논문 Figure 2)](https://momozzing.github.io/assets/images/uno-orchestra/fig2-overview-uno-orchestra-multi-turn.png)](https://momozzing.github.io/assets/images/uno-orchestra/fig2-overview-uno-orchestra-multi-turn.png)
[Cui 외, Figure 2 · PDF 4쪽](https://arxiv.org/pdf/2605.05007v1#page=4)

### 교사가 풀어 준 문제와 끝내 못 푼 문제를 나눈다

기본 규칙은 초기 라우터가 푼 문제를 빼고 교사 모델이 성공한 과정을 지도 미세조정(SFT)에 쓰는 것이다.
다른 교사로 재시도해 성공한 경우까지 합쳐 실행 기록 61,201건을 모았고 강화학습용 질문 2,976개가 남았다.
[Table 14](https://arxiv.org/pdf/2605.05007v1#page=26)에서 직접 답한 15.6%와 한 번에 병렬로 맡긴 49.5%는 지도학습 기록의 구성비다.
실제 평가 중 위임을 생략한 비율은 알 수 없다.
[부록 E](https://arxiv.org/pdf/2605.05007v1#page=25)는 직접 답한 예로 초기 라우터가 풀 수 있는 문제를 든다.
앞의 제외 규칙과 어떻게 양립하는지는 설명하지 않는다.

[부록 사례 1](https://arxiv.org/pdf/2605.05007v1#page=30)에서는 조건이 서로 맞지 않는다는 걸 발견하고 재검토한 과정을 가르치려고 최종 채점에 실패한 기록도 남겼다.

### 교사가 남긴 관찰값은 모두 실행 결과일까

저자들은 코드와 도구를 실제 환경에서 실행했다고 설명한다.
그런데 [교사용 프롬프트](https://arxiv.org/pdf/2605.05007v1#page=28)는 교사에게 정답을 미리 준다.
근거 자료가 있으면 그 자료를 바탕으로, 없으면 정답과 맞는 그럴듯한 워커 응답을 만들어 쓰라고 한다.
합성한 관찰값의 비율은 제시하지 않았다.

### 싸게 틀린 답도 보상을 받을까

본문 식 5에서 정답을 맞히면 정규화한 비용에 0.1을 곱해 1에서 뺀다.
비용이 0에서 1 사이이므로 정답 보상은 0.9에서 1 사이다.
틀리면 비용을 아낀 보상은 없고, 계획과 배정 형식을 지킨 데 대해 최대 0.1만 받을 수 있다.

### 같은 차례에 내린 결정끼리 비교한다

Agentic-GRPO는 마지막 보상을 앞선 턴에 할인해 돌려주고 형식 준수나 수정 행동에 작은 점수를 더한다.
같은 질문에서 턴 번호와 행동 유형이 맞는 시도끼리 비교해 그 결정의 상대 점수를 구한다.
학습 때는 라우터가 직접 생성한 토큰(모델이 텍스트를 처리하는 단위)에만 이 점수를 적용한다.
워커가 보내온 문장은 다음 결정을 위한 입력으로만 쓴다.

## **5. Experimental Setup**

### 어떤 모델에 일을 맡길 수 있었나

기본 라우터는 Qwen2.5-7B-Instruct다.
워커는 Google, Moonshot, OpenAI, Anthropic의 모델 9종이고 가중치는 고정했다.
강화학습 때는 모델 이름을 가리고 매 실행마다 익명 번호와 모델의 대응을 다시 섞었다.
질문마다 8번 실행해 비교하고 라우터는 한 번의 실행에서 최대 8턴까지 쓸 수 있었다.

### 13개 벤치마크를 어떻게 평균 냈나

수학 2개, 코드와 소프트웨어 공학 4개, 지식과 과학 추론 2개, 독해와 긴 문맥 2개, 에이전트와 도구 사용 3개다.
분야 안에서는 해당 과제끼리 평균을 내고 전체 점수는 별도 라우팅 진단을 뺀 벤치마크 13개에 같은 가중치를 준다.

pass@2는 독립적으로 두 번 시도해 한 번 이상 성공한 비율이다.
비용은 공시된 토큰 단가를 적용해 질문당 달러로 계산했다.
비교 방식마다 적용할 수 있는 범위에서 워커 후보와 추론 예산을 맞췄다.

### 학습과 평가에 같은 문항이 쓰였을까

저자들은 학습 자료와 평가 자료를 분리했다고 썼다.
그런데 [사례 3](https://arxiv.org/pdf/2605.05007v1#page=31)은 평가에도 쓰인 MMLU(여러 전공의 객관식 문제)에서 계량경제학 문제를 골라 지도학습에 넣은 예다.
학습용과 평가용으로 나눈 데이터 중 어느 쪽을 썼는지, 실제 평가 문항이 겹쳤는지는 이 예만으로 확인할 수 없다.

## **6. Experimental Analysis**

### 정답률과 질문당 비용은 얼마나 차이 났나

Table 1의 마지막 행을 보면 Uno-Orchestra가 한 번에 맞힌 비율은 수학 79.2%, 독해 79.7%, 에이전트와 도구 사용 70.3%다.
AgentOrchestra의 같은 열은 53.1%, 65.0%, 68.6%다.
저자들은 에이전트와 독해에서 개선 폭이 가장 컸다고 썼다.
그런데 AgentOrchestra를 기준으로 보면 수학에서 26.1%p로 가장 크고 에이전트와 도구 사용에서 1.7%p로 가장 작다.

AgentOrchestra의 1,724토큰과 1.2118달러에 비해 Uno-Orchestra는 411토큰과 0.1011달러를 기록했다.
비용은 약 12분의 1이다.
[Figure 3](https://arxiv.org/pdf/2605.05007v1#page=7)도 정확도와 비용을 함께 그렸지만, 그림 A의 눈금에서 읽히는 값은 표와 맞지 않아 수치는 Table 1을 따랐다.
다만 [부록 Table 12](https://arxiv.org/pdf/2605.05007v1#page=24)는 MasRouter에서 끝나서 Uno-Orchestra의 비용 평균을 개별 항목으로 다시 계산할 수 없다.

[![다섯 분야별 pass@1과 pass@2, 평균 문맥 토큰 수와 질문당 달러 비용 (논문 Table 1)](https://momozzing.github.io/assets/images/uno-orchestra/table1-main-results-five-domain.png)](https://momozzing.github.io/assets/images/uno-orchestra/table1-main-results-five-domain.png)
[Cui 외, Table 1 · PDF 7쪽](https://arxiv.org/pdf/2605.05007v1#page=7)

### 모델 하나에 바로 물으면 어느 정도일까

Table 1의 설명에는 외부 비교군이 22개라고 적혀 있지만 표에서 Uno 계열을 빼면 19개다.
Claude Opus에 바로 물은 결과는 [부록 Table 7](https://arxiv.org/pdf/2605.05007v1#page=21)에서 볼 수 있다.
이 표에서는 직접 응답이 74.30%, 질문당 약 5.58달러로 AgentOrchestra의 67.20%, 약 1.23달러보다 정확도와 비용 모두 높다.
과제를 일곱 그룹으로 다시 묶은 표라 아래의 13개 벤치마크 평균 77.0%와 직접 비교하기 어렵다.

### 평균과 반대로 나온 두 과제는 무엇일까

Table 2에서 방법별로 13개 열을 더해 13으로 나누면 Uno-Orchestra 77.0%, AgentOrchestra 66.2%다.
두 방법의 차이는 약 10.8%p다.
초록의 약 16%는 이 차이를 AgentOrchestra의 정답률로 나눈 상대 개선율이다.
수학 경시 문제인 AIME에서는 66.5%와 31.2%로 차이가 크다.

반면 여러 도구를 써서 질문을 푸는 GAIA에서는 Uno-Orchestra가 82.0%, AgentOrchestra가 83.4%였다.
실제 저장소의 이슈를 해결하는 SWE-bench Verified에서도 각각 81.8%, 82.4%였다.
표 마지막 줄은 여기에 실린 네 비교군 중 각 열의 가장 높은 값을 기준으로 한 상대 변화율이다.
AIME에서 이 기준은 36.9%지만 [전체 결과인 Table 10](https://arxiv.org/pdf/2605.05007v1#page=23)에는 39.6%인 방법도 있다.

[![13개 과제의 한 번 시도 성공률과 열별 비교군 대비 상대 변화율 (논문 Table 2)](https://momozzing.github.io/assets/images/uno-orchestra/table2-per-benchmark-pass-against.png)](https://momozzing.github.io/assets/images/uno-orchestra/table2-per-benchmark-pass-against.png)
[Cui 외, Table 2 · PDF 8쪽](https://arxiv.org/pdf/2605.05007v1#page=8)

### 라우터끼리 비교하면 학습 영역 밖에서도 앞설까

저자들은 학습에 필요한 능력과 평가에 필요한 능력이 얼마나 겹치는지에 따라 13개 과제를 세 그룹으로 나눴다.
그림 왼쪽부터 학습 영역 안, 인접 영역, 영역 밖이다.
저자들은 세 그룹에서 모두 Uno-Orchestra가 앞섰고 영역 밖에서 격차가 더 컸다고 설명한다.
그림에 나온 네 라우터는 Uno-Orchestra와 비교군 세 종류다.
앞에서 GAIA와 SWE-bench 점수가 높았던 AgentOrchestra는 빠져 있다.

[![학습 영역과의 거리별로 나눈 세 과제군에서 라우터 네 종류의 비교 (논문 Figure 4)](https://momozzing.github.io/assets/images/uno-orchestra/fig4-performance-under-three.png)](https://momozzing.github.io/assets/images/uno-orchestra/fig4-performance-under-three.png)
[Cui 외, Figure 4 · PDF 8쪽](https://arxiv.org/pdf/2605.05007v1#page=8)

-> [Table 10](https://arxiv.org/pdf/2605.05007v1#page=23)에서 AgentOrchestra와의 점수 차이를 그림과 같은 세 그룹으로 나눠 평균을 내 봤다.
학습 영역 안에서 8.2%p, 인접 영역에서 23.9%p, 영역 밖에서는 1.1%p다.
누구와 비교하느냐에 따라 격차가 가장 큰 그룹이 바뀐다.

### 학습 단계를 바꾸면 점수와 비용은 어떻게 달라질까

같은 라우터와 워커, 프롬프트 형식, 추론 예산을 두고 학습 방법을 바꿨다.
Table 3에서 초기 라우터의 pass@1은 48.1%다.
교사 기록을 따라 배우면 61.3%, 실행 전체에 점수를 주는 GRPO를 적용하면 74.5%다.

앞부분을 공유하고 그 뒤의 선택을 여러 갈래로 나눠 비교한 Uno-tree-GRPO는 76.0%였다.
턴별 평가와 과정 보상을 더한 최종 모델은 77.0%로 올랐고 pass@2는 80.9%에서 81.7%가 됐다.
이때 질문당 비용은 0.1712달러에서 0.1011달러로 줄었다.
표에는 호출 횟수가 없어 어떤 호출이 얼마나 줄었는지는 알 수 없다.

[![같은 라우터의 학습 단계별 13개 과제 평균 성능과 비용, 대표 과제별 성능 (논문 Table 3)](https://momozzing.github.io/assets/images/uno-orchestra/table3-stage-ablation-uno-orchestra.png)](https://momozzing.github.io/assets/images/uno-orchestra/table3-stage-ablation-uno-orchestra.png)
[Cui 외, Table 3 · PDF 9쪽](https://arxiv.org/pdf/2605.05007v1#page=9)

[부록 Table 8](https://arxiv.org/pdf/2605.05007v1#page=21)은 과제를 일곱 그룹으로 다시 묶어 집계했다.
여기서는 Uno-GRPO 72.97%, Uno-tree-GRPO 72.39%로 두 방법의 순서가 바뀐다.
트리 방식에서 최종 모델로 갈 때 문맥 길이도 Table 3에서는 419에서 411토큰으로 줄지만 Table 8에서는 441.7에서 484.0토큰으로 늘었다.

### 워커 이름을 알려 주면 질문당 비용이 달라질까

[6.3절](https://arxiv.org/pdf/2605.05007v1#page=8)에서는 중간 단계인 Uno-GRPO에서 익명 처리를 풀어 봤다.
정확도는 분야마다 1%p 미만 올랐지만 질문당 비용은 0.1610달러에서 0.8163달러로 늘었다.
평균 문맥 길이도 391토큰에서 548토큰으로 늘었다.

### 워커 후보를 바꾸면 점수와 격차가 얼마나 줄까

저자들은 Table 4에서 두 라우터에 같은 워커 후보를 줬다고 설명한다.
크기가 다른 Qwen2.5 모델 7종과 DeepSeek-V3, GPT-4o다.
이 조건에서 Uno-GRPO와 R2-Reasoner\*의 다섯 분야 pass@1 차이는 0.6∼0.7%p로 작다.
질문당 비용은 각각 0.3480달러와 0.3564달러다.
Table 1에서 두 라우터 사이에 18.0∼39.8%p였던 차이가 이렇게 좁혀진 건 Uno-GRPO의 점수가 분야별로 17.4∼39.2%p 낮아졌기 때문이다.
에이전트와 도구 사용에서 66.6%가 27.4%로 떨어졌고 질문당 평균 비용은 0.1610달러에서 0.3480달러로 올랐다.
반면 R2-Reasoner는 두 표에서 정확도 열 10개와 문맥 길이, 비용이 모두 같다.
비교군을 바뀐 후보로 다시 실행했는지 확인하기 어려워 이 차이만으로 라우팅 정책의 효과를 가리기는 어렵다.

[![워커 후보를 교체한 조건에서 두 라우터의 분야별 성공률과 비용 (논문 Table 4)](https://momozzing.github.io/assets/images/uno-orchestra/table4-weak-worker-pool-ablation-qwen2.png)](https://momozzing.github.io/assets/images/uno-orchestra/table4-weak-worker-pool-ablation-qwen2.png)
[Cui 외, Table 4 · PDF 9쪽](https://arxiv.org/pdf/2605.05007v1#page=9)

R2-Reasoner: 문제를 풀면서 다른 모델에 요청을 보내는 결정을 강화학습으로 익히는 라우터다.

### Qwen2.5-7B 대신 Qwen3-4B를 쓰면

워커 후보와 프롬프트 형식, 추론 예산을 유지하고 Qwen3-4B-Instruct로 다시 학습했다.
그림에서 점선은 pass@1, 실선은 pass@2다.
지도학습 직후 두 모델의 점수는 비슷하지만 강화학습 뒤에는 다섯 분야 모두 7B 쪽이 높다.
범례를 보면 4B는 GRPO, 7B는 Agentic-GRPO다.
모델 세대와 학습법까지 달라서 크기만의 효과를 분리하기 어렵다.
7B 지도학습 모델의 수학 pass@1도 그림에서는 약 76%로 보이지만 [Table 10](https://arxiv.org/pdf/2605.05007v1#page=23)의 두 수학 점수 84.5%와 42.0%를 평균하면 63.25%다.
그림과 표의 수치가 다른 이유는 원문에서 확인하지 못했다.

[![라우터 네 설정의 다섯 분야 정확도와 시도 횟수별 차이 (논문 Figure 5)](https://momozzing.github.io/assets/images/uno-orchestra/fig5-router-backbone-comparison-pass.png)](https://momozzing.github.io/assets/images/uno-orchestra/fig5-router-backbone-comparison-pass.png)
[Cui 외, Figure 5 · PDF 9쪽](https://arxiv.org/pdf/2605.05007v1#page=9)

## **7. Conclusion**

저자들은 직접 답할지 위임할지와 작업별 담당자를 함께 학습하면 호출 비용을 고려해 계획을 세울 수 있다고 결론 내린다.
[부록 H](https://arxiv.org/pdf/2605.05007v1#page=32)에서는 자동 채점기가 사용자 의도를 놓칠 수 있고 모델의 요금과 가용성이 달라지면 결과도 달라질 수 있다고 설명한다.

## **8. Authors**

NUIST의 Zhiqing Cui, SUFE의 Haotong Xie 등 14명이 2026년 5월 6일 arXiv에 공개한 첫 판을 읽었다.
대표 이미지와 본문 도표는 [Cui 외의 원문](https://arxiv.org/pdf/2605.05007v1)에서 해당 영역만 잘라 인용했다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## **9. 지금 관점: 세 번째 호출을 어디에 쓸까**

### 같은 세 번을 쓰고도 병합 결과가 달라질까

-> [Scaling Discovery](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)에서는 서로 중간 결과를 주고받는 실행과 독립 실행을 비교했다.
앞의 Git 사례라면 같은 저장소 사본과 같은 워커를 두고 마지막에 무엇을 전달했는지부터 바꿔 보고 싶다.
한쪽은 사용법 설명 두 번과 복구 한 번에, 다른 쪽은 상태 확인과 복구, 독립 검증에 한 번씩 쓴다.
검증 담당자에게는 원래 보존해야 할 문장과 병합 전후 차이를 준다.
커밋 복구 여부와 요청에 없던 문장 변경 여부를 따로 채점하면 어디서 실패했는지 알 수 있다.

### 질문당 10센트면 기다리는 시간도 줄어들까

저자들은 외부 모델의 응답 시간이 수시로 달라져 [학습 보상에서 시간을 뺐다](https://arxiv.org/pdf/2605.05007v1#page=32).
[Table 9](https://arxiv.org/pdf/2605.05007v1#page=22)의 일곱 방법에는 Uno-Orchestra와 AgentOrchestra가 모두 빠져 있다.
[Figure 3](https://arxiv.org/pdf/2605.05007v1#page=7)의 p95(요청 100건 중 약 95건이 끝나는 시점)도 방향 표시뿐이다.

-> 같은 질문 묶음을 직접 응답, 고정 위임, 선택 위임으로 각각 실행해 봐야겠다.
요청을 받은 시각부터 최종 검증이 끝날 때까지 재고, 병렬 호출 중 가장 늦게 끝난 작업과 재시도 횟수도 남긴다.
실패한 요청에 든 비용까지 합쳐 검증을 통과한 건수로 나누면, 작업 한 건을 제대로 마치는 데 얼마가 드는지도 알 수 있다.
