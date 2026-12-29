---
date: 2026-12-30 06:00:00 +0900
title: "[paper review] GoAgent: Group-of-Agents Communication Topology Generation for LLM-based Multi-Agent Systems"
excerpt: "풀이와 검산을 한 그룹으로 묶으면 전체 토큰 수는 얼마나 줄어들까? 개별 역할을 연결하는 ARG-Designer와 비교해 GoAgent에서 LLM이 처리한 전체 토큰 수는 GSM8K에서 약 17%, MMLU에서 약 9.5% 적었다."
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
  image: https://momozzing.github.io/assets/images/goagent/fig1-comparison-two-paradigms.png
  teaser: https://momozzing.github.io/assets/images/goagent/fig1-comparison-two-paradigms.png
  image_description: "개별 역할과 그룹을 단위로 통신 구조를 만드는 방식 비교"
  caption: "[Chen et al., GoAgent v1, Figure 1 (PDF 2쪽)](https://arxiv.org/pdf/2603.19677v1#page=2) · 원문 도표 발췌"
---

GoAgent: Group-of-Agents Communication Topology Generation for LLM-based Multi-Agent Systems

[arXiv:2603.19677v1](https://arxiv.org/abs/2603.19677v1)

문제를 분석한 사람이 풀이를 넘기면 누가 검산할까?
셋을 매번 따로 고를 때와 분석부터 검산까지 한 묶음으로 고를 때, 답을 맞히는 비율과 언어 모델(LLM)이 처리한 전체 토큰 수이 얼마나 달라질까?

GoAgent는 Hangzhou Dianzi University, RMIT University, Griffith University 연구진이 만든 에이전트 통신 구조 생성 방법이다.
주로 GPT-4o를 쓴 여섯 평가의 평균 점수는 개별 역할을 연결하는 ARG-Designer\*가 92.62%, GoAgent가 93.84%였다.
산수 문장제인 GSM8K에서는 LLM이 처리한 전체 토큰 수가 약 410만 개에서 340만 개로 줄었다.

ARG-Designer: 지금까지 만든 그래프에 에이전트를 하나씩 추가하면서 역할과 다른 에이전트와의 연결을 정하는 방법

## **1. Introduction**

### **풀이 담당을 골라도 검산까지 이어진다는 보장은 없다**

문제를 쪼개는 역할과 계산하는 역할, 답을 검증하는 역할을 준비했다고 하자.
검증 담당이 계산 결과만 받으면 처음에 어떤 식을 세웠는지 모를 수 있다.
어떤 역할을 쓸지와 그 역할에 무엇을 보여 줄지는 별개의 결정이다.

모두에게 앞선 답을 전부 보내면 같은 내용이 여러 입력에 반복된다.
잘못된 중간 답도 여러 곳으로 퍼질 수 있다.

### **역할 사이의 전달 순서를 미리 정해 두면 어떨까**

Figure 1의 위쪽에서는 에이전트를 하나씩 연결한다.
아래쪽에서는 코드 작성, 추론, 평가 그룹 안에 이미 화살표가 그려져 있다.
생성기가 고르는 단위가 바뀌면서 그룹 밖으로 결과를 보낼 곳만 별도로 정하면 된다.

[![개별 에이전트와 그룹을 단위로 통신 구조를 만드는 과정 (논문 Figure 1)](https://momozzing.github.io/assets/images/goagent/fig1-comparison-two-paradigms.png)](https://momozzing.github.io/assets/images/goagent/fig1-comparison-two-paradigms.png)

*출처 [Chen et al., GoAgent v1, Figure 1 (PDF 2쪽)](https://arxiv.org/pdf/2603.19677v1#page=2)*

## **2. Preliminaries**

### **화살표 하나가 다음 모델의 입력을 어떻게 바꾸나**

같은 언어 모델에 서로 다른 시스템 프롬프트를 주면 수학 풀이 담당이나 코드 검토 담당으로 쓸 수 있다.
A에서 B로 화살표가 있으면 A의 응답을 B의 입력에 덧붙인다.
방향을 뒤집으면 앞선 답을 읽는 쪽도 바뀐다.

그룹은 참여할 역할과 내부 전달 규칙을 함께 담는다.
그룹끼리 연결할 때는 앞서 만든 그룹 중 어디에서 새 그룹으로 정보를 보낼지 정한다.

### **다음 그룹과 연결을 예측하는 데 필요한 이력은 얼마나 될까**

정보 병목(Information Bottleneck)\*을 쓰면 과거 정보를 얼마나 남길지 학습할 수 있다.
여기에 현재 질문을 조건으로 넣은 방법이 조건부 정보 병목(CIB)\*이다.
같은 그룹들이 자주 함께 등장해도 지금 풀 문제가 달라지면 그 조합이 유용한지도 달라진다.

정보 병목: 입력 정보를 적게 담으면서도 목표를 예측하는 데 필요한 정보는 보존하도록 표현을 학습하는 방법

조건부 정보 병목: 주어진 조건에서 입력을 얼마나 압축하고 예측에 유용한 정보를 얼마나 유지할지 함께 최적화하는 방법

## **3. Methodology**

### **질문과 후보 그룹을 같은 방식으로 표현한다**

먼저 언어 모델에 분야별로 필요한 그룹을 제안하게 한다.
그룹마다 이름, 전문 분야, 역할 목록, 내부 연결 구조를 적어 둔다.
논문 3.1절의 코드 디버깅 예시에서는 코드 검토, 문법 확인, 논리 검증을 차례로 맡긴다.
Figure 2 왼쪽의 디버깅 그룹은 별 모양으로 역할을 연결한 별개의 예시다.

질문과 후보 설명을 같은 문장 인코더로 읽어 숫자 벡터로 바꾼다.
Figure 2 왼쪽의 후보 네 개 중 오른쪽 실행 예시에 쓰인 것은 코드 작성, 추론, 평가 그룹이다.
가운데에는 다음 그룹을 고르는 단계와 연결을 예측하는 단계가 따로 그려져 있다.

[![후보 준비부터 그룹 및 연결 예측과 실행까지 (논문 Figure 2)](https://momozzing.github.io/assets/images/goagent/fig2-overview-proposed-goagent.png)](https://momozzing.github.io/assets/images/goagent/fig2-overview-proposed-goagent.png)

*출처 [Chen et al., GoAgent v1, Figure 2 (PDF 4쪽)](https://arxiv.org/pdf/2603.19677v1#page=4)*

### **다음 그룹을 고른 뒤 어느 결과를 받을지 정한다**

생성기는 GRU\*로 지금까지 고른 그룹의 순서를 요약한다.
이 요약과 질문 벡터를 섞는 비율을 매 단계 조절한다.
후보 중 점수가 가장 높은 그룹을 추가하고 종료 기호가 뽑히면 생성을 끝낸다.

새 그룹이 정해지면 기존 그룹마다 연결 확률을 계산한다.
추론할 때는 이 확률에 따라 연결 여부를 뽑는다.
이전 그룹이 있는데도 하나도 뽑히지 않으면 확률이 가장 높은 연결을 추가한다.

GRU: 순서대로 들어오는 입력을 읽으면서 이전 상태의 어느 부분을 유지하고 갱신할지 학습하는 순환 신경망

### **다음 그룹과 연결을 예측할 때 CIB는 어떤 이력을 압축하나**

논문의 식 (9)와 (10)에서 CIB를 거치는 값은 다음 그룹과 연결을 예측할 때 쓰는 벡터다.
이 시점에는 아직 각 그룹이 문제를 풀기 전이다.
실행 중에 오간 답변을 한 문장씩 요약하는 과정과 구분할 필요가 있다.

질문마다 기준 분포를 만들고 압축한 표현의 분포가 이 기준에서 멀어질수록 학습 손실을 더한다.
그룹 선택과 연결 예측에 적용할 강도는 따로 조절한다.
처음 10회 학습 주기 동안 두 가중치를 서서히 높인다.

### **답을 맞힌 후보 중 작은 그래프를 학습 예시로 남긴다**

연구진은 그룹 조합과 연결 수를 바꿔 가며 같은 문제를 여러 구조로 풀었다.
정답을 낸 구조 중 그룹과 연결이 적은 것을 남겼다.
이렇게 찾은 예시가 학습의 기준이므로 탐색한 후보 범위에 영향을 받는다.

데이터셋마다 학습 질문은 40개 또는 60개였다.
Teacher Forcing\*으로 다음 그룹과 연결을 맞히도록 학습한다.
실제 질문을 받으면 생성기가 앞 단계에서 직접 고른 그룹을 이어받는다.

Teacher Forcing: 순서를 학습할 때 이전 단계의 정답을 입력으로 주고 그다음 항목을 예측하게 하는 방법

## **4. Experiments**

### **단독 풀이와 고정 연결, 학습한 연결을 어떤 조건에서 비교했나**

주로 gpt-4o-2024-08-06을 사용했다.
상호작용은 최대 세 라운드로 제한하고 요약 담당이 대화 기록을 모아 최종 답을 만들었다.
한 모델에 바로 묻는 조건부터 일렬로 결과를 넘기는 구조, 모두 연결한 구조, 문제에 따라 연결을 학습하는 구조까지 비교했다.

수학 과제 네 종류에는 후보 그룹을 16개 준비했다.
그룹 내부의 여러 역할을 한 번의 모델 호출로 수행하도록 프롬프트를 작성했다.
따라서 그림에 등장하는 역할 수만 세면 실제 호출 수와 차이가 날 수 있다.

### **여섯 평가에서 개별 역할을 연결할 때와 얼마나 차이 났나**

MMLU(여러 분야의 객관식 문제)와 수학 문제 네 종류는 정답률을 썼다.
HumanEval(코드 생성 문제)은 pass@1(한 번 생성한 코드가 테스트를 통과하는 비율)을 썼다.
Table 1에서 각 점수 옆의 화살표는 바로 질문한 Vanilla와의 차이다.

[![일반 추론과 수학 및 코드 생성 여섯 평가의 방법별 점수 (논문 Table 1)](https://momozzing.github.io/assets/images/goagent/table1-overall-performance-comparison.png)](https://momozzing.github.io/assets/images/goagent/table1-overall-performance-comparison.png)

*출처 [Chen et al., GoAgent v1, Table 1 (PDF 7쪽)](https://arxiv.org/pdf/2603.19677v1#page=7)*

마지막 두 행을 비교하면 MMLU는 89.54%에서 91.50%로 1.96%p 올랐다.
[Table 3(Chen et al., GoAgent v1, PDF 13쪽)](https://arxiv.org/pdf/2603.19677v1#page=13)에 적힌 MMLU 평가 문항은 153개다.
1.96%p를 이 표본 크기로 환산하면 약 세 문항이다.
HumanEval은 91.74%에서 94.21%로 2.47%p 올랐다.
반면 산수 문제인 MultiArith는 98.93%와 99.11%로 차이가 0.18%p였다.
여섯 점수의 평균 차이 1.22%p가 모든 과제에서 비슷하게 나온 건 아니다.

### **그룹을 풀거나 압축을 끄면 세 평가의 평균은 어떻게 달라지나**

Table 2에서는 MMLU, GSM8K, HumanEval만 다시 비교했다.
세 평가 평균은 전체 구성에서 93.67%, 그룹을 개별 역할로 바꾸면 91.46%, CIB를 빼면 91.58%였다.
둘 다 빼면 89.55%까지 내려갔다.

[![그룹 구성과 조건부 정보 병목을 각각 또는 함께 제거한 결과 (논문 Table 2)](https://momozzing.github.io/assets/images/goagent/table2-ablation-study-goagent.png)](https://momozzing.github.io/assets/images/goagent/table2-ablation-study-goagent.png)

*출처 [Chen et al., GoAgent v1, Table 2 (PDF 7쪽)](https://arxiv.org/pdf/2603.19677v1#page=7)*

MMLU에서 그룹을 풀면 2.61%p, CIB를 빼면 3.27%p 낮아졌다.
두 조건의 정답률은 각각 88.89%와 88.23%다.
차이는 약 한 문항에 해당해 둘 중 어느 요소가 더 중요한지 가리기 어렵다.
두 요소를 각각 뺐을 때 성능이 떨어졌지만 어느 메시지가 불필요했는지까지 이 표에서 알 수는 없다.

### **그룹과 연결의 압축 강도를 바꾸면 MMLU 점수는 얼마나 흔들리나**

Figure 5(a)의 세로는 그룹 선택에 쓰는 압축 강도 βg, 가로는 연결 예측에 쓰는 압축 강도 βe다.
36개 조합 중 βg가 0.1이고 βe가 0.3일 때만 91.5%였다.
나머지는 모두 89.5% 이하다.
같은 위치에서 오른쪽 (b)를 읽으면 이 조합에서 쓴 토큰은 약 19만 개다.

[![압축 강도 조합별 MMLU 정답률과 전체 토큰 수 천 개 단위 (논문 Figure 5)](https://momozzing.github.io/assets/images/goagent/fig5-heatmap-model-performance.png)](https://momozzing.github.io/assets/images/goagent/fig5-heatmap-model-performance.png)

*출처 [Chen et al., GoAgent v1, Figure 5 (PDF 14쪽)](https://arxiv.org/pdf/2603.19677v1#page=14)*

별도 검증셋에서 이 조합을 골랐는지, 각 설정을 몇 번 반복했고 점수가 얼마나 달라졌는지는 분명하지 않다.
Table 1에서 본 1.96%p 차이를 다른 설정에서도 기대하기 어려운 이유다.

### **LLM이 처리한 전체 토큰 수가 약 17% 줄어든 건 어느 과제였나**

Figure 3의 위 두 패널에서 가로는 정답률, 세로는 평가 중 LLM이 처리한 전체 토큰 수다.
왼쪽은 백만 단위, 오른쪽은 천만 단위다.
Figure 3(b)의 일부 점은 가로축 위치가 Table 1의 정답률과 맞지 않는다.
정답률은 Table 1을 따랐고 전체 토큰 수는 Figure 3(a), (b)에 표기된 반올림 값을 썼다.

[![두 과제의 정확도와 전체 토큰 총량 및 공격 전후 정답률 (논문 Figure 3)](https://momozzing.github.io/assets/images/goagent/fig3-experiments-token-consumption.png)](https://momozzing.github.io/assets/images/goagent/fig3-experiments-token-consumption.png)

*출처 [Chen et al., GoAgent v1, Figure 3 (PDF 7쪽)](https://arxiv.org/pdf/2603.19677v1#page=7)*

ARG-Designer와 GoAgent를 비교하면 GSM8K에서는 410만 개에서 340만 개로 약 17% 줄었다.
MMLU에서는 21만 개에서 19만 개로 약 9.5% 줄었다.
MMLU에서 일렬로 전달하는 Chain은 17만 개로 더 적게 썼지만 정답률도 83.01%로 낮았다.

GSM8K에서 정답률이 가장 가까운 비교 대상은 EIB-LEARNER\*다.
95.20%와 95.30%로 차이는 0.10%p인데 전체 토큰 수는 각각 약 880만 개와 340만 개였다.

부록 F.2에 따르면 GSM8K를 포함한 수학 과제 네 종류에서는 한 번의 호출로 그룹 안의 여러 역할을 수행한다.
따라서 이 비교에는 그룹 간 연결을 바꾼 효과와 여러 역할을 한 번에 처리한 효과가 섞일 수 있다.
MMLU에서도 같은 방식으로 역할을 묶었는지는 해당 설명만으로 알기 어렵다.

EIB-LEARNER: 오류가 퍼지는 경로를 분석하고 연결이 많은 그래프와 적은 그래프의 연결 패턴을 조합하는 방법

### **한 에이전트의 지시문을 바꾸면 정답률이 얼마나 떨어지나**

연구진은 에이전트 하나에 적대적인 지시를 넣었다.
위 Figure 3(c)의 막대를 보면 GoAgent는 91.5%에서 89.5%로, ARG-Designer는 89.5%에서 87.3%로 내려갔다.
공격 뒤 점수 차이는 2.2%p지만 하락 폭의 차이는 약 0.2%p다.
공격 전부터 두 방법의 점수가 달랐다.
EIB-LEARNER는 88.9%에서 87.7%로 1.2%p 내려갔다.
공격 뒤 점수는 GoAgent가 높았고 하락 폭은 EIB-LEARNER가 더 작았다.
논문은 이 패널의 평가 과제명을 명시하지 않았다.

### **문화 적응 문제에서 두 구조는 누구에게 답을 넘겼나**

미국에서 영어를 배우는 이민자의 사례에 해당하는 개념을 묻는 문제다.
Figure 4 왼쪽에는 역사가와 의사, 수학 풀이 담당까지 등장한다.
역사가의 결과는 가운데 두 전문가에게 전달된다.
왼쪽 전문가는 수학 풀이 담당과 오른쪽 전문가에게, 오른쪽 전문가는 의사와 아래 전문가에게 결과를 보낸다.
오른쪽 그림에서는 분석 그룹의 결과를 풀이 그룹에 전달했다.
왼쪽은 D를 골랐고 오른쪽은 정답인 C를 골랐다.
한 문항의 사례만으로 어느 연결 때문에 오답이 나왔는지는 알 수 없다.

[![같은 객관식 문항에서 생성한 역할과 전달 경로 및 선택지 (논문 Figure 4)](https://momozzing.github.io/assets/images/goagent/fig4-cases-arg-designer-goagent.png)](https://momozzing.github.io/assets/images/goagent/fig4-cases-arg-designer-goagent.png)

*출처 [Chen et al., GoAgent v1, Figure 4 (PDF 8쪽)](https://arxiv.org/pdf/2603.19677v1#page=8)*

## **5. Related Work**

### **연결을 줄이는 방법과 처음부터 만드는 방법**

기존 연구에는 미리 정한 그래프에서 연결을 덜어 내는 방식이 있다.
ARG-Designer는 빈 상태에서 시작해 역할과 연결을 차례로 추가한다.
두 방식 모두 개별 역할 사이의 연결을 다룬다.

### **큰 묶음부터 정하고 세부 연결을 만드는 방법**

그래프 생성 연구에서는 큰 부분 구조를 먼저 정하고 세부 연결을 만드는 방법도 연구해 왔다.
GoAgent는 이 아이디어를 가져와 함께 일하는 역할과 그 안의 전달 순서를 하나의 후보로 만들었다.

## **6. Conclusion**

저자들은 협업 그룹을 단위로 고르고 질문에 맞춰 이전 선택 이력을 압축하는 방법을 제안했다.
여섯 평가에서 비교한 방법 중 가장 높은 점수를 기록했고 두 과제에서 LLM이 처리한 전체 토큰 수를 비교했다.

## **Limitations**

후보 그룹은 실행 전에 만든다.
새 질문에 필요한 역할이나 내부 전달 방식이 목록에 없으면 실행 도중 새로 만들 수 없다.
평가도 주로 문제가 처음부터 주어지는 환경에서 이뤄졌다.
행동에 따라 환경이 변하고 다음 판단도 달라지는 상황에서의 효과는 더 확인해야 한다.

## **Ethics Statement**

저자들은 사람이나 동물을 대상으로 한 연구가 아니며 환경에 민감한 재료도 쓰지 않았다고 밝혔다.
예상되는 윤리적 위험이나 이해충돌이 없다고 보고했다.

## **7. 지금 관점: 그룹으로 묶은 효과와 메시지를 보낸 효과를 어떻게 나눌까**

-> 앞에서 본 [Latent Channels](https://momozzing.github.io/paper%20review/Latent-Channels-Paper-review/)에서는 메시지를 끊거나 다른 문제의 메시지로 바꿔 봤다.
GoAgent에는 같은 그룹과 호출 수를 유지한 채 전달만 차단한 대조군이 없다.
그룹 안에서 여러 역할을 한 번에 수행한 효과와 그룹 사이에 답을 넘긴 효과가 얼마나 되는지 궁금하다.

-> 챗봇에서라면 같은 질문을 분석 그룹과 답변 그룹에 주고 분석 결과를 답변 그룹에 보여 줄 때와 가릴 때를 비교해 보겠다.
최종 요약 담당에게도 가린 내용이 새어 들어가지 않도록 입력 기록을 확인해야 한다.
그다음에는 전달 조건을 고정하고 분석과 검산을 한 번에 시킬 때와 따로 호출할 때를 비교해 볼 수 있다.

-> 같은 질문을 여러 번 돌려 정답이 오답으로 바뀐 경우와 그 반대 경우를 따로 세고 싶다.
이때 입력과 출력 토큰, 호출 횟수, 요청부터 최종 답까지 걸린 시간의 중앙값과 95백분위도 함께 기록한다.
논문에는 지연 시간 측정값이 없어 전체 토큰 수가 줄어든 만큼 응답이 빨라졌는지 알 수 없다.
