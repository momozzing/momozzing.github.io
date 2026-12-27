---
date: 2026-12-28 06:00:00 +0900
title: "[paper review] Decision Protocols in Multi-Agent Large Language Model Conversations"
excerpt: "Llama 3 8B로 StrategyQA를 풀면 단일 응답 51.7%, 단일 모델의 단계별 풀이 55.5%, 토론 뒤 누적 투표 61.2%, 심판 53.7%였다. 투표와 합의의 평균은 각각 58.6%, 58.4%로 비슷했다."
categories: [Paper review]
tags: [Large Language Model, NLP, Agent, Multi-Agent, Paper review]
toc: true
toc_sticky: true
field: agent
header:
  image: https://momozzing.github.io/assets/images/decision-protocols-in/fig4-v1.png
  teaser: https://momozzing.github.io/assets/images/decision-protocols-in/fig4-v1.png
  image_description: "합의에 이르지 못하거나 투표가 동점일 때 토론으로 돌아가는 경로와 심판이 답을 쓰는 경로"
  caption: "[Lars Benedikt Kaesberg · Figure 4 · v1 PDF 15쪽](https://arxiv.org/pdf/2607.05477v1#page=15) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)"
---

Decision Protocols in Multi-Agent Large Language Model Conversations

[Lars Benedikt Kaesberg · arXiv 2607.05477v1](https://arxiv.org/abs/2607.05477v1) · [PDF](https://arxiv.org/pdf/2607.05477v1)

세 에이전트가 같은 답을 냈다.
셋이 따로 풀어서 같은 결론에 도달했을까, 첫 번째 답을 읽고 나머지 둘이 동의했을까?

괴팅겐대의 Lars Benedikt Kaesberg가 2024년 12월에 쓴 석사 논문이다.
2026년 7월에 arXiv에 올라왔다.
Llama 3 8B로 StrategyQA(여러 단서를 연결해 예·아니요로 답하는 문제)를 풀 때, 단일 모델이 바로 답하면 정답률이 51.7%, 단계별로 풀면 55.5±1.3%였다.
토론 뒤 누적 투표로 정하면 61.2±1.6%, 별도 심판이 답을 쓰면 53.7±2.0%였다.
± 뒤는 세 번 실행한 정답률의 표준편차다.
같은 토론 틀에서도 마지막에 답을 정하는 방식에 따라 단일 모델보다 높기도, 낮기도 했다.

대표 이미지와 본문 도표는 위 논문의 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 원본에서 도표 영역만 잘랐다.
쪽수는 표지부터 센 PDF 기준이다.

## **1. Introduction**

### 따로 풀어 모으기, 혼자 고치기, 토론은 어떻게 다를까

한 문제에 계산 시간을 더 쓴다고 해도 그 시간을 쓰는 방법은 다르다.
각자 답을 낸 뒤 모을 수도 있고, 한 사람이 쓴 답을 계속 고칠 수도 있다.
토론에서는 남이 쓴 답을 보고 자기 답을 고친 다음에 다시 하나를 고른다.

![독립적으로 만든 풀이를 모으는 과정과 한 답의 반복 수정, 여러 에이전트의 토론 (논문 Figure 1)](https://momozzing.github.io/assets/images/decision-protocols-in/fig1-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig1-v1.png)

[Kaesberg · Figure 1 · v1 PDF 4쪽](https://arxiv.org/pdf/2607.05477v1#page=4)

그림 오른쪽에는 두 갈래의 선택이 있다.
어떤 의견을 언제 공유할지, 공유한 뒤 어느 시점에 누구의 답으로 끝낼지다.
논문은 특히 두 번째 선택을 바꿔 가며 첫 번째 선택과 어떤 관계가 있는지 살펴본다.

## **2. Related Work**

### 합의에 이르는 과정과 표를 세는 방식

합의에서는 누군가 반대하면 다음 사람이 읽을 초안 자체가 바뀔 수 있다.
투표에서는 같은 후보 목록을 놓고도 한 개만 고를 때와 여러 개를 승인할 때 결과가 달라진다.
Jones가 관찰한 시민 위원회는 공공주택 제안을 두고 첫해에는 합의를, 이듬해에는 3분의 2 찬성 투표를 썼다.
합의까지 시간이 오래 걸렸고 투표에서는 전략적으로 표를 던지는 문제가 생겼다.
Yang 등은 언어 모델에 승인·순위·누적 투표를 시켜 후보가 제시된 순서에도 표가 흔들리는 것을 관찰했다.

### 모델과 역할도 함께 바뀌면 무엇을 비교하게 될까

선행 연구 중에는 서로 다른 모델을 한 토론에 참여시킨 사례도 있다.
그렇게 얻은 결과에는 모델마다 알고 있는 내용의 차이도 들어간다.
이 연구에서는 한 토론 안에 같은 모델을 쓰고 프롬프트로 역할을 나눈다.
저자는 기존 도구로 대화형 과제를 여러 개 병렬로 처리하기 어렵다고 봤다.
그래서 토론을 병렬로 실행하면서 결정 규칙도 바꿀 수 있는 MALLM을 만들었다.

## **3. Methodology**

### 누가 발언하고 어느 기록까지 읽을까

MALLM(Multi-Agent LLM)은 역할을 만드는 모듈, 대화 순서와 공개 범위를 정하는 모듈, 응답을 만드는 모듈, 결정을 내리는 모듈로 나뉜다.
기본 참여자는 세 명이다.
주요 비교에 쓴 Memory 방식에서는 앞사람이 낸 풀이에 의견을 붙이거나 개선안을 낸다.
[Figure 3 · v1 PDF 14쪽](https://arxiv.org/pdf/2607.05477v1#page=14)은 발언을 중재자에게만 보내는 방식 등과 이 구조를 비교한다.
[기본 설정 Listing 1 · v1 PDF 59쪽](https://arxiv.org/pdf/2607.05477v1#page=59)의 `visible_turns_in_memory` 값은 2다.
[본문의 자유 형식 대화 설명 · v1 PDF 13쪽](https://arxiv.org/pdf/2607.05477v1#page=13)은 기억 범위를 라운드로 설명하지만 논문은 턴과 라운드를 혼용한다.
이 값이 개별 발언 두 건을 뜻하는지는 분명하지 않고, 실험에 따라 설정값도 바뀐다.

### 동의가 이어질 때와 표가 갈릴 때는 언제 멈출까

합의 방식은 현재 답에 연이어 동의한 비율을 확인한다.
논문은 문턱을 50%, 66%, 전원 동의로 나눈다.
투표와 심판 방식에서는 기본적으로 세 라운드 동안 토론한 뒤 각자 최종 답을 쓴다.

![합의 기준 미달과 투표 동점 때의 반복 경로 및 심판의 최종 답안 작성 단계 (논문 Figure 4)](https://momozzing.github.io/assets/images/decision-protocols-in/fig4-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig4-v1.png)

[Kaesberg · Figure 4 · v1 PDF 15쪽](https://arxiv.org/pdf/2607.05477v1#page=15)

단순 투표는 한 표를 던지고, 순위 투표는 후보 순위를 합산한다.
누적 투표는 점수를 여러 후보에게 나눠 준다.
[본문 · v1 PDF 16쪽](https://arxiv.org/pdf/2607.05477v1#page=16)은 한 명당 최대 25점으로 설명하고 [부록 Figure 28의 지시문 · v1 PDF 56쪽](https://arxiv.org/pdf/2607.05477v1#page=56)은 합계 10점을 배분하라고 한다.
실제 실험에 쓴 배점은 두 설명만으로 확정하기 어렵다.
승인 투표는 괜찮다고 생각한 후보를 모두 고를 수 있다.
동점이면 다시 토론한 뒤 투표한다.
심판 방식에서는 새로 들어온 중립 에이전트가 후보들의 근거를 읽고 최종 답을 직접 쓴다.

### 어떤 문제를 몇 번 풀었을까

저자는 MMLU(다분야 객관식), MMLU-Pro(고난도 다분야 객관식), GPQA(전문 과학 문항)를 지식 문제로 묶었다.
추론 문제에는 StrategyQA, MuSR(긴 이야기에서 단서를 찾는 문제), Math-lvl-5(고난도 수학), SQuAD 2.0(답이 없는 경우도 포함한 독해)을 넣었다.
[Table 1 · v1 PDF 17쪽](https://arxiv.org/pdf/2607.05477v1#page=17)에 따르면 한 번에 MMLU 375문항, StrategyQA 330문항을 사용했다.

기본 모델이 바로 답한 경우와 CoT\*로 푼 경우를 비교 기준으로 삼았다.
세 번 독립 실행한 평균과 표준편차를 보고했다.
SQuAD 2.0은 F1(정답과 예측 답에 겹치는 단어를 바탕으로 정밀도와 재현율을 종합한 값), 나머지는 정답률이다.

CoT(Chain of Thought): 답을 내기 전에 중간 풀이 과정을 차례로 쓰게 하는 방법이다.

## **4. Experiments**

### 8B에서 지식 문제와 추론 문제의 최고점은 어디서 나왔을까

Llama 3 8B에 같은 일곱 과제를 주고 결정 규칙별 점수를 비교했다.
표에서 투표 평균은 결정에 자주 실패한 승인 투표를 제외한 값이다.

![Llama 3 8B의 일곱 과제별 단일 응답, 단계별 풀이, 투표, 심판, 합의 점수와 표준편차 (논문 Table 2)](https://momozzing.github.io/assets/images/decision-protocols-in/table2-task-performance-mallm.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/table2-task-performance-mallm.png)

[Kaesberg · Table 2 · v1 PDF 21쪽](https://arxiv.org/pdf/2607.05477v1#page=21)

MMLU-Pro에서는 CoT가 32.2%, 과반 합의가 36.4%였다.
StrategyQA에서는 누적 투표가 CoT보다 5.7%p 높았다.
그러나 승인 투표를 뺀 투표 평균은 58.6%, 합의 평균은 58.4%로 비슷했다.
MuSR에서 심판 59.3%와 CoT 29.5%의 차이는 29.8%p다.
[본문 · v1 PDF 22쪽](https://arxiv.org/pdf/2607.05477v1#page=22)에 적힌 개선 폭 19.8%와 계산이 맞지 않는다.
저자는 8B의 단일 모델과 합의 방식이 이 과제의 지시를 제대로 따르지 못해 격차가 커졌다고 설명한다.
추론 문제 중에서도 수학은 만장일치가 10.8%로 가장 높았다.

[4.1.1의 첫 요약 · PDF 26쪽](https://arxiv.org/pdf/2607.05477v1#page=26)은 지식에 투표, 논리와 답이 없는 문제에 합의가 유리하다고 적었다.
지식과 논리에 대한 이 문구는 초록과 4.1 본문, 결론의 설명과 방향이 반대다.
Table 2의 지식 세 열에서는 모두 합의 방식 중 하나가 최고점이다.

### 70B에서도 토론이 단일 모델의 단계별 풀이를 앞설까

모델을 Llama 3 70B로 바꿔 같은 과제별 점수를 비교했다.

![Llama 3 70B의 과제별 단일 모델과 결정 규칙별 평균 및 표준편차 (논문 Table 3)](https://momozzing.github.io/assets/images/decision-protocols-in/table3-task-performance-mallm.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/table3-task-performance-mallm.png)

[Kaesberg · Table 3 · v1 PDF 22쪽](https://arxiv.org/pdf/2607.05477v1#page=22)

StrategyQA에서는 심판이 82.9%로 CoT 78.2%보다 높았다.
8B에서 심판이 특히 잘했던 MuSR에서는 오히려 CoT 66.8%, 심판 64.2%였다.
저자에 따르면 70B에서는 MuSR의 지시를 따르는 문제가 해소돼 8B에서 보였던 큰 격차가 사라졌다.
StrategyQA의 누적 투표는 70B에서도 80.0%로 CoT보다 높았다.

CoT는 MMLU에서 단순 투표와 75.5%로 동률이고 MMLU-Pro, MuSR, 수학에서 가장 높았다.
일곱 과제 중 네 개에서 최고 또는 공동 최고다.
특히 수학은 CoT 26.7%, 단순 투표 12.0%였다.
세 번의 표준편차만으로 작은 차이까지 확실한 순위로 해석하기는 어렵다.

### 독해 지문에 답이 없을 때도 투표가 유리할까

SQuAD 2.0을 전체, 지문에 답이 있는 문항, 답이 없는 문항으로 나눠 F1을 비교했다.
결정 실패가 잦은 승인 투표는 제외했다.

![SQuAD 2.0 전체와 답이 있는 문항, 없는 문항에서 결정 규칙별 F1 (논문 Figure 5)](https://momozzing.github.io/assets/images/decision-protocols-in/fig5-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig5-v1.png)

[Kaesberg · Figure 5 · v1 PDF 23쪽](https://arxiv.org/pdf/2607.05477v1#page=23)

전체와 답이 있는 문항에서는 투표 세 방식이 합의 세 방식보다 높았다.
답이 없다고 판단해야 하는 오른쪽 묶음에서는 순서가 뒤집혔다.
만장일치가 약 0.45로, 투표 중 가장 높은 순위 투표의 약 0.28을 웃돌았다.

### 승인 투표는 첫 표결에서 얼마나 자주 끝났을까

Table 2와 같은 8B 결과인 [MMLU의 종료 시점 · Table 4, v1 PDF 24쪽](https://arxiv.org/pdf/2607.05477v1#page=24)을 보면 과반 합의는 첫 라운드에 80%가 끝났다.
처음 표결할 수 있는 세 번째 라운드에 순위 투표는 91.17%, 승인 투표는 26.67%가 끝났다.
여러 후보를 함께 승인하면 동점이 생기기 쉽다.
승인 투표는 59%가 다섯 번째 라운드까지 갔다.
저자는 이 경우 상한에 걸려 중단된다고 설명한다.

### 첫 투표를 미루면 정답률이 오를까

StrategyQA에서 단순 투표를 사용하고 첫 투표가 가능한 라운드를 1부터 10까지 바꿨다.
Figure 6(a)의 세로축은 50~75%다.
첫 라운드에 표결을 허용하면 약 66~67%, 여덟 번째면 약 60%, 열 번째면 약 65%였다.
변동이 크지만 점선은 아래로 향한다.
Figure 6부터 13까지는 모델 크기가 명확하지 않아 각 그림 안에서 조건을 비교했다.

![StrategyQA 단순 투표에서 첫 표결 시점과 참여자 수를 각각 바꾼 정답률 및 세 번의 표준편차 (논문 Figure 6)](https://momozzing.github.io/assets/images/decision-protocols-in/fig6-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig6-v1.png)

[Kaesberg · Figure 6 · v1 PDF 25쪽](https://arxiv.org/pdf/2607.05477v1#page=25)

### 같은 단순 투표에 참여하는 에이전트 수를 늘리면 어떨까

Figure 6(b)는 참여 에이전트를 1명에서 10명까지 늘린 별도 실험이다.
추세선은 위로 향하지만 5명일 때는 3명일 때보다 낮다.
[부록 Listing 3 · v1 PDF 62쪽](https://arxiv.org/pdf/2607.05477v1#page=62)부터 [Listing 4 · v1 PDF 64쪽](https://arxiv.org/pdf/2607.05477v1#page=64)까지 보면 두 실험 모두 기억 범위 설정이 10이다.
다만 (b)에서만 전원이 첫 초안을 따로 쓰도록 설정했다.
따라서 두 추세선의 차이를 인원수만으로 설명하기 어렵다.
(a)의 세 번째 값도 Table 2의 단순 투표와 같은 조건으로 볼 수 없다.

### 각자 초안을 쓰게 하면 어느 결정 방식이 달라질까

StrategyQA에서 첫 사람이 쓴 답을 다른 에이전트가 고칠 수 있는 조건과 모두 첫 답을 따로 써야 하는 조건을 비교했다.
둘 다 이후에는 다른 답을 고칠 수 있다.
여기서 파란 막대는 한 초안에서 시작하는 토론이다.

![StrategyQA에서 한 초안으로 시작한 토론과 전원이 초안을 쓴 토론의 결정 방식별 정답률 (논문 Figure 7)](https://momozzing.github.io/assets/images/decision-protocols-in/fig7-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig7-v1.png)

[Kaesberg · Figure 7 · v1 PDF 27쪽](https://arxiv.org/pdf/2607.05477v1#page=27)

여덟 방식 중 일곱 방식에서 평균이 올랐다.
심판 방식은 약 54%에서 67%로 올랐다.
과반 합의는 반대로 약 63%에서 60%로 내려갔고 저자는 이 차이가 표준편차 안이라고 설명한다.
Figures 7·9의 과반 합의 기본 막대는 약 63%인데 Table 2와 [부록 Table 9 · v1 PDF 49쪽](https://arxiv.org/pdf/2607.05477v1#page=49)의 값은 59.9%다.
이 차이가 생긴 이유는 확인하기 어렵다.
첫 답을 따로 써도 이후 대화는 남아 있으므로 이 비교로 통신 자체의 효과를 분리할 수는 없다.

### 발언 순서를 없애고 직전 라운드의 답만 보여 주면 어떨까

이번에는 같은 라운드 안에서 앞사람의 발언을 바로 읽지 못하게 했다.
대신 모두 직전 라운드의 답을 보고 새로 쓴다.
연이어 동의하는 절차를 적용할 수 없어 합의는 빼고 투표와 심판만 비교했다.

![StrategyQA에서 기존 대화와 직전 라운드의 답만 공유하는 방식의 정답률 (논문 Figure 8)](https://momozzing.github.io/assets/images/decision-protocols-in/fig8-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig8-v1.png)

[Kaesberg · Figure 8 · v1 PDF 28쪽](https://arxiv.org/pdf/2607.05477v1#page=28)

단순·누적·순위 투표와 심판은 평균이 올랐지만 승인 투표는 거의 그대로였다.
이 조건에서도 각자 초안을 쓰므로 공개 시점만 바꾼 효과로 보기는 어렵다.

### 오류를 지적하게 하거나 결론 없이 근거만 전하면 어떨까

다른 답의 오류를 지적하라는 조건과 자기 결론을 빼고 풀이 근거만 전하라는 조건을 기본 응답과 비교했다.

![StrategyQA에서 기본 응답과 오류 지적, 근거만 공유한 응답의 결정 방식별 정답률 (논문 Figure 9)](https://momozzing.github.io/assets/images/decision-protocols-in/fig9-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig9-v1.png)

[Kaesberg · Figure 9 · v1 PDF 29쪽](https://arxiv.org/pdf/2607.05477v1#page=29)
오류를 지적하면 투표 네 방식과 심판의 평균은 올랐고 합의 세 방식에서는 내렸다.
근거만 공유하면 여덟 방식 모두 기본 응답보다 낮았다.
[Table 5 · v1 PDF 29쪽](https://arxiv.org/pdf/2607.05477v1#page=29)에서 오류 지적은 최종 답 사이의 평균 코사인 유사도를 0.8880에서 0.8431로 낮췄다.
정답률은 평균 58.3%에서 59.4%로 1.1%p 올랐지만 저자는 결론에서 긍정적인 효과로 평가하지 않았다.
직전 라운드만 공유한 조건에는 합의가 빠지는 등 평균에 들어간 방식도 달라서 평균만으로 순위를 매기기 어렵다.
서로 다르게 말하기만 하면 정답률이 오른다는 인과 실험은 아니다.

### 투표 직전에 확신도와 대화 기록을 주면 선택이 나아질까

결정 단계가 따로 있는 투표와 심판만 남기고, 결정 실패가 잦은 승인 투표도 뺐다.
답안 작성자를 가리거나 공개하고, 답에 대한 확신도를 직접 묻거나 토큰 확률로 계산해 보여 줬다.
추가 지식이나 전체 토론 기록을 주는 조건도 비교했다.
[Figure 10 · v1 PDF 31쪽](https://arxiv.org/pdf/2607.05477v1#page=31)의 StrategyQA 평균을 보면 조건별 오차 막대가 크게 겹친다.
저자는 MMLU, MMLU-Pro, SQuAD 2.0까지 살펴봐도 일관된 개선을 찾지 못했다.

### 최종 답에 이의를 제기하는 것과 답을 고치는 것은 얼마나 다를까

같은 네 과제에서 최종 답에 동의하는지 다시 묻고, 반대하면 새 답을 쓰게 했다.
답만 줄 때보다 대화 이력까지 주면 이의를 제기하는 일이 줄었다.
일부러 엉뚱한 답이나 틀린 답을 보여 주는 대조 조건도 뒀다.
[Figure 12 · v1 PDF 34쪽](https://arxiv.org/pdf/2607.05477v1#page=34)는 이의를 제기한 비율을 보여 준다.

아래 그림은 실제 토론 결과를 재검토한 뒤 점수가 오른 비율에서 내린 비율을 뺀 값이다.
틀린 답을 일부러 넣은 대조 조건은 빠졌다.

![답만 제공하거나 토론 기록 또는 추가 정보를 줬을 때 네 과제에서 재검토 후 개선된 답의 순비율 (논문 Figure 13)](https://momozzing.github.io/assets/images/decision-protocols-in/fig13-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig13-v1.png)

[Kaesberg · Figure 13 · v1 PDF 34쪽](https://arxiv.org/pdf/2607.05477v1#page=34)

[부록 Figures 23·24 · v1 PDF 54쪽](https://arxiv.org/pdf/2607.05477v1#page=54)에서 StrategyQA는 답만 줬을 때 약 31%가 오르고 약 34%가 내렸다.
세 조건의 순변화는 약 −3~−2%p지만, 답만 준 조건에서 양방향으로 점수가 바뀐 비율을 합치면 절반을 넘는다.
SQuAD 2.0에서 추가 정보를 줬을 때는 F1이 하락한 비율이 상승한 비율보다 약 7%p 높았다.
반면 MMLU와 MMLU-Pro의 변화는 0에 가까웠다.

### 8B에서 전체 데이터셋의 평균 계산 시간은 얼마나 달랐을까

Llama 3 8B에서 과제 전체에 걸쳐 평균을 낸 계산 시간이다.
세로축 단위는 초다.

![Llama 3 8B에서 단일 응답과 결정 방식별 시작부터 종료까지의 평균 시간 비교 (논문 Figure 14)](https://momozzing.github.io/assets/images/decision-protocols-in/fig14-v1.png)

[원본 크기로 보기](https://momozzing.github.io/assets/images/decision-protocols-in/fig14-v1.png)

[Kaesberg · Figure 14 · v1 PDF 36쪽](https://arxiv.org/pdf/2607.05477v1#page=36)

과반 합의와 66% 합의는 약 450초, 단순 투표와 심판은 약 2,000초다.
첫 라운드에 끝낼 수 있는 합의와 달리 투표와 심판에는 기본 세 라운드와 별도의 결정 단계가 들어간다.
저자는 CoT 대비 투표와 심판이 약 15배, 합의가 약 5배 걸렸다고 요약한다.
여러 토론을 동시에 처리하면서 생긴 API 대기 시간도 포함한 집계다.
이 값으로 챗봇이 질문 하나에 응답하는 시간을 바로 예측하기는 어렵다.

## **5. Epilogue**

### 어떤 조건에서 다시 비교해야 할까

저자는 모델이 작을 때 여러 답을 모아 얻는 개선이 더 자주 보였다고 정리한다.
모든 설정 조합을 돌리지는 못했고, 표본을 뽑아 세 번씩 평가했다.
같은 계산량만큼 단일 모델을 여러 번 호출한 조건과의 차이도 주요 결과표에서는 알 수 없다.

### 응답을 짧게 해도 토론의 이점이 남을까

긴 답을 서로 반복하면 다음 발언자가 읽어야 할 내용도 늘어난다.
저자는 반복을 줄이고 짧게 쓰게 했을 때 비용을 낮추면서 성능을 유지할 수 있을지를 후속 과제로 남겼다.

## **6. 지금 관점: 챗봇이 첫 답에 동의한 이유를 확인하려면**

### 독립 초안과 토론의 효과를 어떻게 나눌까

-> [Reflexion 리뷰](https://momozzing.github.io/paper%20review/Reflexion-Paper-review/)에서는 실패한 뒤 남긴 기록이 다음 시도에 쓰였다.
여기서는 아직 정답인지 모르는 첫 풀이가 다음 사람의 입력이 된다.
챗봇 평가라면 같은 질문과 모델로 세 답을 따로 받아 바로 투표하는 경우, 세 답을 따로 쓴 뒤 토론하는 경우, 첫 답부터 함께 보는 경우를 나란히 두겠다.
투표 규칙과 총 생성 토큰 상한을 맞춰 세 조건의 정답률을 비교하겠다.
토론한 두 조건에서는 첫 답이 틀린 문항 중 나머지 둘이 그 오답으로 옮겨 간 비율도 따로 보겠다.

### 한 번 더 묻는 비용은 어디까지 셀까

-> 재검토 전후로 오답을 정답으로 고친 건수와 정답을 오답으로 바꾼 건수를 따로 남기겠다.
동점으로 끝난 요청도 분모에 넣고, 같은 동시 요청 수에서 대기 시간과 실제 생성 시간을 나눠 재면 어떨까.
정답 한 건당 토큰 수와 느린 쪽 5%가 시작되는 응답 시간을 같이 보면 어느 질문에 한 번 더 물을 만한지 판단할 수 있다.
