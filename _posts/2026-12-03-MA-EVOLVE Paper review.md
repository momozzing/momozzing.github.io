---
date: 2026-12-03 06:00:00 +0900
title: "[paper review] At Equal Inference Cost, Multi-Agent Structure Does Not Beat a Single Frozen Agent"
excerpt: "프롬프트를 다듬는 동안 쓸 모델 호출 예산을 비슷하게 맞추면 계획·실행·교정 팀이 단일 실행기보다 잘할까. ALFWorld에서 팀은 평가 호출을 과제당 1.79배 썼고, 성공률은 1.5%p 높았다(p=0.80)."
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
  image: /assets/images/at-equal-inference/fig1-team-does-not.png
  teaser: /assets/images/at-equal-inference/fig1-team-does-not.png
  image_description: "ALFWorld와 WebShop에서 기본 실행기, 최적화한 실행기, 세 역할 팀의 점수와 평가 호출 수 (논문 Figure 1)"
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2609.04217v1#page=2)"
---

At Equal Inference Cost, Multi-Agent Structure Does Not Beat a Single Frozen Agent

[https://arxiv.org/abs/2609.04217](https://arxiv.org/abs/2609.04217)

계획과 교정을 별도 역할에 맡기면 호출을 늘릴 만큼 더 잘 풀까? ALFWorld 134개 과제에서 프롬프트를 다듬은 실행기 하나는 **75.4%**, 세 역할을 둔 팀은 **76.9%**를 풀었다. 두 설정의 차이는 통계적으로 뚜렷하지 않았다(p=0.80). 팀은 평가 때 과제당 모델을 32.2회, 단일 실행기는 18.0회 호출했다.

MA-EVOLVE는 Trinity College Dublin, University College Dublin, Dublin City University 연구진이 만든 역할별 프롬프트 탐색 방법이다.

이 글의 그림과 표는 David Dylan, Aoife Brennan, Cian Murphy, Niamh O’Sullivan, Conor Kelly, Saoirse Walsh의 [arXiv 논문](https://arxiv.org/abs/2609.04217)에서 캡션을 제외하고 잘라 실었다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## **1. Introduction**

실행기 앞에 계획을 짜는 모델을 붙이고, 막혔을 때 교정하는 모델도 붙인다. 그러면 환경에 행동을 한 번 보낼 때 모델은 여러 번 호출될 수 있다. 단일 실행기와 팀에 같은 수의 과제를 풀게 해도 프롬프트를 탐색하는 동안 쓸 호출 수는 달라진다.

논문은 먼저 단일 실행기의 프롬프트를 다듬는다. 그때 사용한 호출 수를 팀 탐색 예산의 기준으로 삼는다. 백본(모든 역할이 공유하는 기본 모델)을 고정하고, 역할의 지시문만 바꾼다. 설정을 고른 뒤 처음 보는 과제에서 팀의 점수와 추가 호출을 함께 잰다.

![Figure 1. ALFWorld와 WebShop에서 기본 실행기, 최적화한 실행기, 세 역할 팀의 점수와 평가 호출 수](https://momozzing.github.io/assets/images/at-equal-inference/fig1-team-does-not.png)

*Figure 1 · ALFWorld와 WebShop에서 기본 실행기, 최적화한 실행기, 세 역할 팀의 점수와 평가 호출 수. [원문 PDF 2쪽](https://arxiv.org/pdf/2609.04217v1#page=2)*

## **2. Related Work**

<span id="21-multi-agent-llm-frameworks"></span><span id="22-multi-agent-and-system-evolution"></span><span id="23-population-co-evolution-and-quality-diversity"></span><span id="24-multi-agent-reinforcement-learning"></span><span id="25-benchmarks-and-goodhart"></span><span id="26-distinction-from-concurrent-single-locus-and-co-evolution-studies"></span>여러 모델이 대화하는 AutoGen이나 앞선 모델들의 답을 다음 모델에 넘기는 Mixture-of-Agents에서는 참여자와 전달 방식을 바꿀 수 있다. 이 논문은 계획·실행·교정의 순서를 고정한다. 실행기는 ReAct처럼 관찰과 행동을 번갈아 수행하고, 막혔을 때는 Reflexion에서처럼 교정 문장을 다음 입력에 붙인다.

그 상태에서 실행 기록과 피드백을 읽고 새 프롬프트 후보를 만드는 GEPA를 역할별로 적용한다. 모델 가중치나 역할 간 연결을 바꾸지 않으므로, 어느 역할의 지시문을 고쳤을 때 점수가 올랐는지 따로 시험할 수 있다.

여기서 조심할 부분은 프롬프트를 고르는 데 쓴 예산이다. 팀에 더 많은 후보를 시험할 기회를 주면, 가장 좋은 조합을 골랐을 때 팀 구성의 효과와 탐색 기회의 효과가 섞인다. 저자들은 탐색 호출을 세고, 탐색에 쓰지 않은 과제에서 점수와 실행 호출을 다시 잰다.

## **3. Problem Formulation**

단일 에이전트는 실행기 프롬프트 하나를 바꾼다. 팀은 계획기, 실행기, 교정기의 프롬프트를 바꾼다. 양쪽 모두 환경에서 관측을 받고 다음 행동 하나를 보낸다. 과제를 시작해 끝낼 때까지의 실행을 롤아웃 한 번으로 센다.

먼저 단일 에이전트를 탐색해 모델을 몇 번 불렀는지 기록한다. 팀도 그 호출 수를 기준으로 탐색을 멈춘다. 논문에서는 이 설정을 iso-call이라고 부른다. 평가할 때는 고른 프롬프트를 고정하고, 과제당 호출 수와 입력·출력 토큰 합계를 잰다. 롤아웃 수를 맞춘 추가 실험도 두어, 같은 수의 실행 경험이 팀 성능을 바꾸는지 본다.

## **4. Method: MA-EVOLVE**

<span id="41-the-team-genome"></span>계획기는 첫 스텝과 정해진 주기에 과제와 현재 관측을 읽고, 짧은 하위 목표를 쓴다. 다음 계획이 나올 때까지 그 문장을 실행기의 입력 앞에 둔다. 교정기는 관측이 반복되거나 행동의 효과가 없을 때 직전 행동과 관측을 읽는다. 교정기가 쓴 한 줄은 다음 스텝의 실행기 입력에 들어간다.

실행기는 매 스텝에 그동안의 행동과 관측, 현재 하위 목표와 최근 교정 문장을 읽는다. 환경에 보낼 행동은 실행기만 고른다. 세 역할 모두 같은 Qwen2.5-7B-Instruct를 호출한다.

<span id="42-per-role-coordinate-ascent"></span>두 역할의 프롬프트를 고정하고 남은 역할 하나의 프롬프트를 바꾼다. 같이 수행한 기록을 모델에 주고, 그 역할의 지시를 어떻게 바꾸면 결과가 나아질지 묻는다. 검증 점수가 떨어지지 않을 때 새 지시문을 남긴다. 이렇게 한 역할씩 차례로 바꾸는 과정을 좌표 상승이라고 부른다. 알고리즘 설명에서 각 역할의 기준 예산은 전체의 3분의 1이다.

<span id="43-callmeter-enforcing-the-iso-call-budget"></span>CallMeter는 롤아웃 묶음 전후의 모델 호출 카운터와 입출력 토큰을 읽는다. 설계상 단일 실행기의 탐색 호출 수에 도달하면 멈춘다. 집계된 ALFWorld 탐색 호출은 단일 실행기 2,448회와 팀 2,673회였다. 팀 쪽이 약 9% 더 썼지만, 수행한 롤아웃은 64회로 단일 실행기의 132회보다 적었다. 본문의 공통 예산 표기는 제어 기준이고, 실험의 실측 호출 수에는 이 차이가 있다.

![Figure 2. 한 모델을 세 역할에 쓰면서 역할별 프롬프트를 탐색하는 구조](https://momozzing.github.io/assets/images/at-equal-inference/fig2-ma-evolve-architecture-one.png)

*Figure 2 · 한 모델을 세 역할에 쓰면서 역할별 프롬프트를 탐색하는 구조. [원문 PDF 6쪽](https://arxiv.org/pdf/2609.04217v1#page=6)*

## **5. Experimental Setup**

ALFWorld(텍스트로 가정 내 물체를 찾아 옮기는 환경)는 성공 여부를 0 또는 1로 채점한다. 평가 과제는 134개이고 과제당 최대 30스텝이다. WebShop(상품을 찾아 조건에 맞춰 구매하는 환경)은 상품 속성 일치도를 0에서 1까지 채점한다. 평가 세션은 80개이고 최대 15스텝이다.

Stock은 시작 지시문이 비어 있는 단일 실행기다. single은 그 실행기 지시문을 탐색한 설정이다. team은 세 역할을 함께 구성하고 각 프롬프트를 탐색한다. LOI(leave-one-in, 한 역할만 탐색하는 비교)에서는 계획기, 실행기, 교정기를 각각 고른다.

탐색, 검증, 시험 과제를 겹치지 않게 나누고, 설정당 온도 0으로 평가를 한 번 했다. ALFWorld에서는 같은 과제에서 두 설정의 성공과 실패가 엇갈린 횟수로 McNemar 검정(짝지은 이진 결과의 차이를 보는 검정)을 한다. WebShop에서는 과제 쌍을 다시 뽑아 점수 차이를 추정하는 짝지은 부트스트랩을 쓴다. 95% 신뢰구간은 시험 과제를 다시 뽑았을 때의 변동을 담는다.

## **6. Results**

ALFWorld 시험 134개에서 성공률, 과제당 평가 호출과 토큰, 환경에서 밟은 스텝 수를 함께 잰 표다. 마지막 열의 점수 차이와 검정은 Stock과 비교한 값이다.

![Table II. ALFWorld에서 여섯 설정의 시험 성공률과 탐색·평가 비용](https://momozzing.github.io/assets/images/at-equal-inference/table2-alfworld-results.png)

*Table II · ALFWorld에서 여섯 설정의 시험 성공률과 탐색·평가 비용. [원문 PDF 8쪽](https://arxiv.org/pdf/2609.04217v1#page=8)*

단일 실행기는 프롬프트를 다듬은 뒤 성공률이 65.7%에서 75.4%가 됐다(p=0.021). 닫힌 수납함은 물건을 집기 전에 열고, 물건을 놓기 전에 먼저 들어야 한다는 지시가 포함됐다. 환경이 받는 명령 형식에 맞춰 행동을 쓰는 규칙도 들어갔다. 빛 아래서 물건을 살피는 과제는 기본 설정 11.1%에서 최적화한 단일 실행기 44.4%로 올라갔다.

팀은 76.9%였다. 단일 실행기와의 차이는 1.5%p였다. 팀만 성공한 과제 9개와 단일 실행기만 성공한 과제 7개로, 유의한 차이는 확인되지 않았다(p=0.80). 과제당 환경 스텝은 18.2 대 18.0으로 비슷했다. 평가 호출은 32.2 대 18.0회였고 토큰은 9,700 대 5,400개였다.

WebShop에서는 Stock 0.242, single 0.245, team 0.185였다. 팀과 단일 실행기의 점수 차이는 −0.060이었다(p=0.12). 팀은 과제당 7.6회, 단일 실행기는 5.1회 호출했다.

## **7. Analysis: Localization, Both Regimes, and Collapse**

### 어느 역할을 고쳤을 때 성능이 올랐나

<span id="71-the-value-localizes-to-the-executor"></span>그림의 가로축은 ALFWorld에서 Stock 대비 성공률 변화다. 가로선은 같은 과제를 짝지어 다시 뽑아 구한 95% 신뢰구간이다.

![Figure 4. ALFWorld에서 기본 실행기 대비 설정별 성공률 변화와 신뢰구간](https://momozzing.github.io/assets/images/at-equal-inference/fig4-role-comparison.png)

*Figure 4 · ALFWorld에서 기본 실행기 대비 설정별 성공률 변화와 신뢰구간. [원문 PDF 9쪽](https://arxiv.org/pdf/2609.04217v1#page=9)*

실행기 하나의 프롬프트를 탐색한 설정은 팀 평균에 가까웠다. 한 역할씩 프롬프트를 바꾼 LOI에서 실행기만 바꾸면 성공률은 73.1%였고, 과제당 16.7회로 호출이 가장 적었다. 기본 실행기보다 7.5%p 높았지만 p=0.10으로 차이가 뚜렷하지 않았다. 별도 탐색에서 실행기 하나를 다듬어 얻은 75.4%와도 2.3%p 차이가 난다. 교정기 LOI는 Stock 대비 9.7%p 높았고(p=0.037), 성공률 75.4%에 평가 호출은 22.3회였다. 계획기 LOI는 72.4%였다(p=0.15). 교정기 LOI의 검정 기준은 Stock이다. 이미 다듬은 실행기에 교정기를 더 붙였을 때의 효과는 이 비교로 추정하기 어렵다.

<span id="72-both-budget-regimes-agree"></span>팀에 더 많은 호출을 허용하고 롤아웃 수를 맞춘 실험에서도 팀과 단일 실행기의 ALFWorld 성공률은 각각 73.9%였다. 이 조건에서 계획기 쪽 하위 목표 키를 읽는 경로에 오류가 나 역할별 LOI 비교는 끝내지 못했다.

### 계획과 교정이 실제 행동을 바꿨나

<span id="73-why-the-roles-do-not-pay-collapse-and-starvation"></span>최종 팀 프롬프트를 열어 보니 실행기에 약 420자의 지시가 들어갔고 계획기와 교정기의 최적화 슬롯은 비어 있었다. 기본 지시로 두 역할을 호출하는 로직은 동작했다.

논문은 시험 기록을 다시 재생하면서 역할 메시지를 뺐을 때 실행기가 다른 행동을 고르는지 보았다. 보고된 행동 변경 비율은 계획기 14%, 교정기 41%다. 교정기가 내용 자체를 바꾸지 않았다는 본문 설명도 있다. 행동 변경과 내용 변경의 구분은 원문에서 확인하기 어렵다. 메시지 때문에 행동이 달라지는 빈도와 그 변화로 과제를 더 많이 푸는지는 별개다.

## **8. Discussion**

저자들은 작은 공유 모델로 역할을 특화하기 어렵고, 정해진 호출 예산을 나눠 쓰면 좋은 지시를 찾을 기회도 준다고 해석한다. 팀이 적은 롤아웃으로 탐색했다는 결과는 확인된다. 모델 크기, 역할별 예산, 탐색 방식 각각이 결과에 얼마나 기여했는지는 별도 실험이 필요하다.

## **9. Conclusion**

한 가지 고정 7B 모델과 계획·실행·교정 파이프라인에서 팀의 추가 평가 호출에 상응하는 성공률 향상은 확인되지 않았다. 실험은 두 환경과 한 가지 프롬프트 탐색 방식에 한정된다. 시험 과제 단위 신뢰구간에는 탐색을 다른 시드로 다시 했을 때의 변동이 담기지 않는다. 더 큰 모델이나 서로 다른 모델의 조합, 토론형 구조에서 결과가 어떻게 바뀔지는 남아 있다.

## **10. 지금 관점: 계획 호출을 붙이기 전에**

[Graph-of-Agents](https://momozzing.github.io/paper%20review/Graph-of-Agents-Paper-review/)에서는 질문마다 어떤 모델의 답을 누구에게 넘길지 바꿨다. 이 논문에서는 연결을 그대로 두고, 하위 목표나 교정 문장을 써 주는 역할을 붙일 때 운영 중 호출이 얼마나 늘어나는지 봤다. 둘을 이어 읽으면 누가 누구의 말을 듣는지와, 그 말을 만들려고 모델을 몇 번 더 부르는지를 한 실험에서 보고 싶어진다.

계획기나 교정기를 붙이는 실험이라면 먼저 같은 개발 예산으로 단일 실행기 지시문을 다듬어 볼 만하다. 그다음 같은 과제에서 메시지를 넣고 뺐을 때 행동이 달라지는지, 달라진 행동으로 과제를 더 많이 푸는지 본다. 호출이 늘어난다면 입력·출력 토큰과 끝까지 걸린 시간도 같이 재고 싶다. 여기서는 운영 지연을 직접 비교하지 않았다.
