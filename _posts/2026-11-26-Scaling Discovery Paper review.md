---
date: 2026-11-26 07:59:00 +0900
title: "[paper review] Scaling Discovery through Test-Time Communication"
excerpt: "같은 문제를 푸는 에이전트들이 중간 결과를 공유하면 언제 더 잘 풀까. 독립 실행과 비교해 이득이 난 조건과 비용이 더 든 조건을 살펴본다."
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
  image: /assets/images/scaling-discovery-through/fig1-communication-outperforms-independent.png
  teaser: /assets/images/scaling-discovery-through/fig1-communication-outperforms-independent.png
  image_description: "공개 게임 완주율, 폴리오미노 배치 점수, MNIST 압축 크기 비교 (논문 Figure 1)"
  caption: "[원문 Figure 1 · PDF 1쪽](https://arxiv.org/pdf/2609.21032v1#page=1)"
---

Scaling Discovery through Test-Time Communication

Jongho Park, Vasilis Kontonis, Shivam Garg, Akshay Krishnamurthy, Dimitris Papailiopoulos의 arXiv 프리프린트다. [논문 원문](https://arxiv.org/abs/2609.21032)

게임에서 한 에이전트가 문을 여는 규칙을 알아냈다면 언제 공유하는 편이 좋을까? ARC-AGI-3 공개 게임 25개에서 Sonnet 4.6 다섯 명이 진행 중에 소통했을 때 완주율은 **8.0%**, 독립 실행 다섯 번 중 한 번이라도 완주한 비율은 **2.2%**였다. 코드 수정 과제에서는 같은 이득이 보이지 않았다.

그림과 표는 [원문 PDF](https://arxiv.org/pdf/2609.21032v1)에서 인용했다.

## **1. Introduction**

독립 실행에서는 각 에이전트가 서로 다른 후보를 탐색한다. 검증기가 있으면 실행이 끝난 뒤 가장 나은 산출물을 고를 수 있다. 도중에 얻은 관찰이나 실패 기록을 동료가 활용할 기회는 없다.

저자들은 같은 목표를 받고 각자 탐색하되, 중간 결과를 주고받는 팀을 만든다. 논문의 질문은 통신을 추가했을 때 독립 탐색에 비해 무엇을 더 풀 수 있는가다. 하나의 정답을 여러 사람이 토론해 고르는 문제와 달리, 여기서는 도중의 실험 결과가 다음 시도를 바꾼다.

Figure 1 가운데 패널은 Opus 네 명이 72시간 동안 작업한 결과다. 뒤에서 다룰 Sonnet 세 시간 실험과 모델과 시간이 다르다.

![Figure 1. 공개 게임 완주율, 폴리오미노 배치 점수, MNIST 압축 크기 비교](https://momozzing.github.io/assets/images/scaling-discovery-through/fig1-communication-outperforms-independent.png)

*Figure 1 · 공개 게임 완주율, 폴리오미노 배치 점수, MNIST 압축 크기 비교. [원문 PDF 1쪽](https://arxiv.org/pdf/2609.21032v1#page=1)*

## **2. Agentic Communication at Test-time**

비교 단위는 에이전트 k개다.
`best@k`는 k개 독립 실행 가운데 가장 좋은 결과를 고른다.
`team@k`는 k개가 실행 중에 정보를 공유하며 도달한 결과를 본다. 팀원은 사전에 역할을 배정받지 않으며, 중앙 오케스트레이터도 없다.

팀원이 받는 모델, 도구, 과제 지시, 통신 프롬프트는 같다. 모델 컨텍스트와 작업 폴더는 에이전트마다 따로 있고, 팀은 같은 작업 컨테이너를 사용한다. 각자 번호가 붙은 슬롯을 원자적으로 선점한 뒤, 이미 등록된 접근을 보고 다른 방향을 고른다.

발견 로그는 항목을 덧붙이는 비동기 방송 채널이다. 재현할 수 있는 결과, 실패한 시도, 점수, 채택한 접근과 이유를 남긴다. 공유 산출물을 갱신할 때는 파일 잠금으로 변경을 순서대로 처리한다. 프롬프트는 더 나은 결과가 확인된 접근을 채택하더라도 탐색 방향을 하나는 다르게 유지하도록 요청한다. 슬롯 선점과 달리, 근거를 읽고 무엇을 채택하는지는 에이전트가 판단한다.

<span id="21-experimental-setup"></span>ARC-AGI-3는 규칙을 알려주지 않는 격자 게임에서 조작법과 목표를 알아내는 벤치마크다. 공개 게임 25개를 대상으로 Claude Sonnet 4.6을 썼다. 게임마다 독립 실행 64회와 팀 크기별 20회(3명, 5명)를 비교했다. 완주는 팀원 중 누구든 한 번의 실행에서 전체 레벨을 해결했을 때 집계한다.

Frontier-CS의 폴리오미노 배치는 여러 칸이 붙은 조각을 작은 직사각형에 넣는 과제다. 70개 비공개 사례의 평균 보상으로 점수를 매긴다. MNIST는 손글씨 숫자 분류 과제다. 분류 모델과 추론 코드의 제출물을 gzip으로 압축하고, 테스트 정확도 99.4% 이상인 경우에만 크기를 비교했다.

비교에서 모델과 에이전트별 자원 설정을 맞췄다. 팀은 컨테이너 자원을 공유하며, ARC와 배치 과제에서는 팀원 수에 따라 CPU·메모리 한도가 늘지 않는다. 모델이 생성한 출력 토큰, 실행 시간, 실제 작업 컨테이너의 자원은 서로 다른 비용으로 읽어야 한다.

![Table 1. 세 과제에서 에이전트 수, 시간·행동 한도와 평가 단위](https://momozzing.github.io/assets/images/scaling-discovery-through/table1-summary-table-evaluate.png)

*Table 1 · 세 과제에서 에이전트 수, 시간·행동 한도와 평가 단위. [원문 PDF 3쪽](https://arxiv.org/pdf/2609.21032v1#page=3)*

## **3. Experimental Results**

### 게임 규칙을 공유한 팀은 얼마나 더 풀었나

<span id="31-arc-agi-3"></span>표 2는 공개 게임 25개에서 완주까지 몇 레벨이 남았는지 비교한다.

![Table 2. ARC-AGI-3에서 목표까지 남은 레벨별 도달률](https://momozzing.github.io/assets/images/scaling-discovery-through/table2-arc-agi-3-per-level-solve.png)

*Table 2 · ARC-AGI-3에서 목표까지 남은 레벨별 도달률. [원문 PDF 5쪽](https://arxiv.org/pdf/2609.21032v1#page=5)*

같은 다섯 명이라도 중간에 규칙을 공유하면 완주율이 8.0%였다. 독립 실행 다섯 번 중 하나라도 성공한 비율은 2.2%였고, 독립 실행을 33번까지 늘려야 8.1%에 이르렀다. 25개 중 21개에서는 두 방식 모두 완주하지 못했다. 평균 격차는 나머지 네 게임에서 나왔다.

에이전트별 행동 한도를 맞춰도 팀 전체가 출력한 토큰 수는 달랐다. Figure 3에서 같은 인원의 팀은 독립 실행보다 대략 두 배의 토큰을 썼다. 출력 예산이 작은 구간에서는 독립 실행이 앞서는 경우도 있다. 독립 실행 33개를 뽑았을 때의 8.1%와 비슷했다. 이 33회 수치는 게임당 독립 실행 64회의 관측 결과로부터, 복원 없이 33개를 고를 경우를 계산한 값이다. 3인 팀은 4.6%로, 독립 실행 13개의 4.7%에 가까웠다.

![Figure 3. ARC-AGI-3에서 팀 전체 출력 토큰 수와 게임 완주율](https://momozzing.github.io/assets/images/scaling-discovery-through/fig3-token-efficiency.png)

*Figure 3 · ARC-AGI-3에서 팀 전체 출력 토큰 수와 게임 완주율. [원문 PDF 7쪽](https://arxiv.org/pdf/2609.21032v1#page=7)*

LP85는 독립 실행 64회에서 완주가 한 번도 없었고, 5인 팀은 20회 중 65%를 완주했다. 반대로 팀원별 행동 예산을 기본의 20%로 줄인 조건에서는 이 게임에서 팀의 이점이 사라졌다. 에이전트 수만 맞추면 어떤 예산에서도 통신 효과가 나온다고 일반화하기 어렵다.

### 더 나은 배치 방법을 이어받은 과정

<span id="32-polyomino-packing"></span>3시간 실험에서 Sonnet 3인 팀의 최고 점수는 0.945였다. 독립 실행의 최고 점수는 0.883, 저자들이 인용한 기존 최고 기록은 0.894였다. 독립 실행 60회와 3인 팀 20회를 비교했으므로 총 에이전트 실행 시간의 상한을 맞춘 비교다. 그림 6은 각 집단에서 고른 최고 실행의 궤적이다.

![Figure 6. 세 에이전트가 배치 방식을 이어서 개선한 순서와 점수](https://momozzing.github.io/assets/images/scaling-discovery-through/fig6-communicating-agents-surpass.png)

*Figure 6 · 세 에이전트가 배치 방식을 이어서 개선한 순서와 점수. [원문 PDF 9쪽](https://arxiv.org/pdf/2609.21032v1#page=9)*

장기 실행에서도 4인 팀이 앞섰지만 시도 수는 더 적다. Opus 팀은 0.922 대 0.893, Sonnet 팀은 0.910 대 0.891이었다. 이 값들은 서로 다른 모델과 실행 예산의 결과이므로 3시간 실험과 나눠 봐야 한다.

<span id="321-qualitative-case-study-on-communication"></span>첫 에이전트는 기존 조각과 더 많이 맞닿게 두면 빈틈을 줄일 수 있다고 제안했다. 첫 구현은 느려 점수가 거의 오르지 않았다. 두 번째 에이전트는 공유된 설명을 보고 그 기준을 별도로 구현했다. 이후 모든 방향을 비교하는 탐색을 실행 시간 제한 안에 넣으면서 점수가 0.90을 넘었다. 세 번째 에이전트는 조각끼리의 접촉에 더해 상자 벽과의 접촉도 보상했다. 0.945는 이렇게 방법이 바뀐 뒤 나온 점수다.

### 분류기 크기를 1,957바이트까지 줄인 과정

<span id="33-mnist-classifier-compression"></span>GPT-5.6 Sol 4인 팀은 96시간 실험에서 정확도 99.4%를 충족하는 1,957바이트 제출물을 찾았다. 팀 한 번과 독립 실행 네 번의 비교다. 팀이 공유한 컨테이너는 CPU 12개와 메모리 32GiB로, 단독 실행 하나에 배정된 자원의 네 배였다. 독립 실행 4개의 최솟값은 3,160바이트였다. 기존 공개 모델은 저자들이 같은 제출 형식으로 재현했을 때 2,461바이트였다. 팀은 처음 약 한 시간과 출력 약 10만 토큰 구간에서 뒤처졌고, 이후 앞섰다.

![Figure 10. 시간과 출력 토큰에 따른 MNIST 적격 제출물 크기](https://momozzing.github.io/assets/images/scaling-discovery-through/fig10-communication-leads-state-of-the-art.png)

*Figure 10 · 시간과 출력 토큰에 따른 MNIST 적격 제출물 크기. [원문 PDF 13쪽](https://arxiv.org/pdf/2609.21032v1#page=13)*

<span id="331-qualitative-study-on-communication"></span>팀원들은 처음엔 서로 다른 분류기를 시도했다. 한 에이전트가 정확도 조건을 충족한 후보를 올린 뒤 다른 팀원은 이를 채택해 모델의 다른 부분을 줄였다. 개별 점수로 뒤처진 가지에서도 줄일 수 있는 부분을 가져왔다. 마지막 모델은 저장할 값을 줄인 분류부와 층 일부에서 오프셋을 공유한 특징 추출부를 결합했다.

<span id="332-the-1957-byte-mnist-classifier"></span>하나의 합성곱 계산을 아홉 번 반복해 필터를 단계마다 새로 저장하는 비용을 줄였다. 숫자 점수를 계산할 때는 특징을 학습된 가중합으로 줄이고, 선택한 원래 특징 일부를 함께 사용했다. 마지막에는 특징과 그에 대응하는 가중치의 저장 순서를 바꿔 예측은 유지하고 압축 크기를 줄였다.

### 어떤 문제에서 공유가 도움이 될까

<span id="34-considerations-for-effective-multi-agent-communication"></span>저자들은 검증된 중간 결과를 팀원이 이어받는 과정을 단계별 탐색으로 모델링한다. 독립 실행에서는 한 에이전트가 모든 단계를 마쳐야 한다. 팀에서는 각 단계에서 최초로 검증된 개선을 다음 단계의 시작점으로 삼을 수 있다. 이 계산은 결과 이전에 비용이 들지 않고 각 단계의 탐색을 새로 독립적으로 시작할 수 있다고 가정한다. 실제 에이전트 실행 속도를 예측한 모형으로 해석하기는 어렵다.

다음 표는 공식 검증기를 실행 후에 적용하는 Terminal-Bench 2.0의 89개 과제 결과다.

![Table 3. Terminal-Bench 2.0에서 단독·독립 2회·통신 2인 팀의 성능](https://momozzing.github.io/assets/images/scaling-discovery-through/table3-communication-does-not.png)

*Table 3 · Terminal-Bench 2.0에서 단독·독립 2회·통신 2인 팀의 성능. [원문 PDF 17쪽](https://arxiv.org/pdf/2609.21032v1#page=17)*

평균 정확도는 단독 52.53%, 독립 두 번 중 한 번이라도 성공한 비율이 62.36%, 통신 2인 팀이 60.67%였다. 팀은 최종 컨테이너 상태 하나를 제출하고, 독립 실행은 각각의 상태를 채점한다. 팀 실행이 두 번뿐인 설명적 비교라 1.69%p 차이를 통신만의 인과 효과로 읽기는 어렵다.

## **4. Related Work**

저자들은 에이전트 토론, 독립 표본의 사후 선택, 중앙 조정자의 위임과 결과 통합을 비교 대상으로 논의한다. 이 연구에서 통신 구조는 한 가지로 고정했다. 메시지를 누구에게 전달할지, 서로 다른 모델을 섞을지, 역할을 언제 분리할지는 별도의 실험이 필요하다.

## **5. Conclusion and Future Directions**

에이전트가 도중에 개선을 확인할 수 있고 그 결과를 다른 에이전트가 이어받을 시간이 있을 때 팀의 이점이 관측됐다. 짧은 실행과 희소한 검증 피드백에서는 독립 실행의 다양성을 유지하는 편이 유리할 수 있었다. 역할별 에이전트나 특정 메시징 프로토콜을 쓰는 시스템에서 같은 효과가 나오는지는 이 논문으로 알 수 없다.

## **6. 지금 관점: 역할 에이전트끼리 무엇을 주고받을까**

역할이 다른 에이전트를 연결한다면 메시지 수보다, 받은 메시지가 다음 판단을 바꿨는지를 먼저 볼 만하다. 예를 들어 한 에이전트가 근거와 함께 이의를 올리고 다른 에이전트가 해당 근거를 확인해 계획을 수정하는 흐름이다. 본문의 배치 사례처럼 실패한 구현도 시도한 방법과 실패 조건이 남아 있어야 다시 활용할 수 있다.

같은 시간·비용에서 서로 결과를 못 보는 독립 실행과, 검증된 결과만 공유하는 실행을 비교하면 메시지 교환의 효과를 읽기 쉽다. 완료율과 함께 중복 시도 수, 근거를 재확인한 뒤 채택한 비율, 끝까지 걸린 시간을 보면 통신 비용도 같이 드러난다. 역할형 시스템에 대한 이 비교는 논문의 실험 결과를 보고 생각해 본 적용 방향이다.

그림과 표는 Park 외, [arXiv:2609.21032v1](https://arxiv.org/html/2609.21032v1), CC BY 4.0. 원본 PDF에서 해당 영역을 발췌했다.
