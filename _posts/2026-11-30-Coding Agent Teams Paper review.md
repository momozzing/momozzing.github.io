---
date: 2026-11-30 06:00:00 +0900
title: "[paper review] Scaling Inference-Time Compute with Teams of Coding Agents"
excerpt: "코딩 에이전트의 계획·구현·검증 중 어디에 워커를 붙일까. ProgramBench에서는 계획에만 위임해도 세 단계에 모두 위임한 팀과 비슷한 점수를 절반가량의 비용으로 냈다."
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
  image: /assets/images/scaling-inference-time/fig1-overview-multi-agent-harness.png
  teaser: /assets/images/scaling-inference-time/fig1-overview-multi-agent-harness.png
  image_description: "리드와 워커의 구성, 결과를 기다리는 방식, 단계별 위임 조건 (논문 Figure 1)"
  caption: "[원문 Figure 1 · PDF 3쪽](https://arxiv.org/pdf/2610.17471v1#page=3)"
---

Scaling Inference-Time Compute with Teams of Coding Agents

[https://arxiv.org/abs/2610.17471](https://arxiv.org/abs/2610.17471)

코딩 에이전트에게 동료를 붙인다면 언제 일을 나눌까? ProgramBench에서 Sol 리드가 워커의 답을 기다리는 구성은 계획에만 위임해도 세 단계 모두 위임했을 때와 표에 표시된 평균 점수가 **0.63**으로 같았다. 과제당 추론 비용은 각각 **1.12달러와 2.29달러**였다. 두 방식이 어떤 일을 나눴는지 실행 기록을 따라가 봤다.

Cohere Labs와 Cohere의 Keenan Samway, Daniel D’souza, Omar Darwiche Domingues, Marzieh Fadaee, Tan Yi-Chern, Nouha Dziri가 쓴 논문이다.

그림과 표는 위에 링크한 Samway 외의 arXiv:2610.17471v1 PDF에서 해당 영역을 잘라 옮겼다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## **1. Introduction**

코딩 에이전트 하나에 추론 비용을 더 쓸 때는 한 번 더 오래 생각하게 하거나 독립적으로 여러 번 풀게 할 수 있다. 이 논문에서 팀은 한 번의 시도 안에서 작업을 나눈다. 예를 들어 워커들이 범위를 나눠 동작을 조사하고, 리드가 보고를 받아 한 구현으로 합친다.

조사 범위가 겹치면 여러 에이전트가 같은 사실을 알아내는 데 비용을 쓴다. 서로 다른 코드를 쓰더라도 인터페이스가 맞는지 확인하고 합치는 일은 리드에게 남는다. 저자들은 위임 단계, 리드와 워커의 모델, 워커 수를 바꿔 어디에 추론 비용을 더 쓸 때 점수가 오르는지 봤다. 리드가 워커의 결과를 기다리는 방식과 실행 중에 직접 메시지를 보낼 수 있는지도 비교했다.

## **2. Team Design as Budget-Constrained Optimization**

팀 구성은 네 가지로 정한다. 어느 단계에 일을 나눌지, 워커 모델은 무엇인지, 워커를 몇 명 둘지, 리드 모델은 무엇인지다. 하나의 구성마다 과제에서 얻은 평균 점수와 전체 추론 비용을 잰다.

어떤 구성이 더 싸면서 점수도 같거나 높으면, 비싼 구성에 예산을 쓸 이유가 줄어든다. 이렇게 비교해 남은 구성으로 비용과 점수의 파레토 경계(한쪽을 개선하려면 다른 쪽을 양보해야 하는 경계)를 근사한다. 실험에서는 예산을 똑같이 맞추지 않았다. 같은 지시를 받은 단독 에이전트를 기준으로 추가 비용 100달러당 오른 점수를 효율로 계산했다. 구성을 하나씩 바꿔 본 결과라 모든 조합에서 최적인 팀을 찾았다고 볼 수는 없다. 실행 시간도 따로 재지만 이 효율 계산에는 넣지 않는다.

![Figure 1. 리드와 워커의 구성, 결과를 기다리는 방식, 단계별 위임 조건](https://momozzing.github.io/assets/images/scaling-inference-time/fig1-overview-multi-agent-harness.png)

*Figure 1 · 리드와 워커의 구성, 결과를 기다리는 방식, 단계별 위임 조건. [원문 PDF 3쪽](https://arxiv.org/pdf/2610.17471v1#page=3)*

## **3. Experimental Setup**

하네스(모델 호출, 도구 실행, 메시지 전달을 관리하는 실행 환경)는 mini-SWE-agent\*의 최소 구성을 참고했다. 에이전트는 Bash를 도구로 부르고, ReAct\* 방식으로 명령 실행과 결과 확인을 반복한다. 리드가 전체 요청을 받고, 새 워커는 자신에게 맡겨진 하위 과제만 받는다. 기존 워커의 ID로 다시 맡기면 그 워커의 대화 이력이 이어진다. 팀은 같은 샌드박스(격리된 작업 환경)를 쓰지만 각자 별도 대화 문맥을 가지고 있다.

Blocking에서는 위임 호출이 워커의 작업 완료까지 리드를 기다리게 한다. 한 턴에 여러 워커를 부르면 그 워커들은 병렬로 실행할 수 있다. Async push에서는 리드가 바로 다음 일을 할 수 있고, 워커가 종료하면 리드가 받는 다음 도구 결과에 최종 보고가 붙는다. 기본 구성에서 정보는 위임할 때의 지시와 종료 시점의 보고로 오간다. 실행 중 직접 메시지를 보내는 비교는 8장에서 따로 한다.

최소 지시는 도구 사용법과 충돌하지 않는 작업을 나누라는 지시를 준다. 단계 지시는 계획·탐색(P), 구현(I), 검증(V) 중 지정된 단계에만 위임하도록 한다. PIV는 세 단계 전체를 대상으로 하는 구성이다.

주 실험은 ProgramBench(실행 파일과 문서를 보고 같은 동작을 하는 프로그램을 재구현하는 벤치마크)의 200개 과제를 사용한다. 과제별로 구현을 마친 뒤 에이전트에게 공개하지 않은 동작 테스트로 평가한다. Commit0-Lite(파일 구조, 함수 틀, 단위 테스트가 주어진 Python 라이브러리 재구현 벤치마크) 16개 과제도 비교했다. 주 실험 모델은 추론 강도를 medium으로 맞춘 GPT-5.6 Sol, Terra, Luna다. 동종 팀은 리드와 워커 모두 같은 모델을 쓰고, 이종 팀은 Sol 또는 Terra 리드에 Luna 워커를 붙인다.

mini-SWE-agent는 간단한 셸 인터페이스로 저장소를 읽고 수정하는 코딩 에이전트다.

ReAct는 행동을 정하는 추론과 도구 실행을 번갈아 수행하고, 얻은 관찰을 다음 판단에 넣는 방식이다.

## **4. Does a team of agents outperform a solo agent?**

Figure 2는 Sol 단독과 Sol 동종 팀의 ProgramBench 점수를 총 추론 비용과 총 실행 시간에 놓은 그림이다. 각 점은 세 번 실행한 평균이고, 오차 막대는 같은 지시를 받은 단독 에이전트와의 과제별 점수 차이에 대한 95% 구간이다.

![Figure 2. Sol 단독과 동종 팀의 ProgramBench 점수, 총 추론 비용과 실행 시간](https://momozzing.github.io/assets/images/scaling-inference-time/fig2-teams-outperform-solo.png)

*Figure 2 · Sol 단독과 동종 팀의 ProgramBench 점수, 총 추론 비용과 실행 시간. [원문 PDF 5쪽](https://arxiv.org/pdf/2610.17471v1#page=5)*

Sol 팀은 최소 지시와 PIV 양쪽에서 대응하는 단독 에이전트보다 평균 점수가 높았다. 논문이 요약한 동종 팀의 추론 비용은 단독의 약 3~7배다. 과제당 도구 호출은 단독 19~22회, 팀 44~140회였다. 시간을 보면 blocking 팀이 단독보다 최소 지시에서 3.5배, PIV에서 3.8배 걸렸다. 비동기 팀의 실행 시간은 각 조건에서 단독의 1.4배와 3.1배였다.

최소 지시에서는 비동기 팀이 blocking 팀보다 약 6점 낮았다. 실행 기록을 보니 리드가 일부 결과만 받아 움직이거나 워커가 끝나기 전에 작업을 마치는 경우가 있었다. 모든 보고를 수집하라고 지시한 PIV에서는 이 점수 차이가 줄었다.

## **5. Where should workers be utilized?**

P에서는 워커가 명세와 동작을 조사하고 리드가 구현·검증을 맡는다. I에서는 워커가 코드를 쓰고 리드가 계획·통합·검증을 맡는다. V에서는 리드가 만든 코드를 워커가 테스트한다.

아래 그림은 단독 Sol PIV와 비교해 추론 비용을 100달러 더 쓸 때 Sol 팀이 얻은 점수다. Blocking에서는 P가 3.8점, I가 2.4점, V가 1.7점, PIV가 1.4점이었다. 계획에만 위임한 조건의 추정치가 가장 크지만, Figure 4에서 계획과 구현의 오차 막대는 서로 겹친다. 비동기에서도 P가 3.4점으로 가장 높았다.

![Figure 4. Sol 팀에서 위임 단계에 따른 추가 비용 100달러당 점수](https://momozzing.github.io/assets/images/scaling-inference-time/fig4-efficiency-sol-teams.png)

*Figure 4 · Sol 팀에서 위임 단계에 따른 추가 비용 100달러당 점수. [원문 PDF 6쪽](https://arxiv.org/pdf/2610.17471v1#page=6)*

아래 표는 ProgramBench 세 번의 실행을 합쳐 과제당 점수, 비용, 실행 시간, 도구 호출을 정리한 것이다. Sol blocking 팀의 P와 PIV는 표에서 둘 다 0.63점이다. 비용은 과제당 각각 1.12달러와 2.29달러였다.

![Table 4. GPT-5.6 구성별 ProgramBench 과제당 활동과 비용](https://momozzing.github.io/assets/images/scaling-inference-time/table4-team-activity.png)

*Table 4 · GPT-5.6 구성별 ProgramBench 과제당 활동과 비용. [원문 PDF 29쪽](https://arxiv.org/pdf/2610.17471v1#page=29)*

저자들은 실제 파일 수정 시점을 기준으로 위임이 언제 일어났는지도 확인했다. Sol blocking의 P는 한 번의 전체 평가에서 평균 674회를 위임했고 모두 첫 소스 수정 전에 일어났다. PIV는 첫 수정 전 평균 794회, 그 뒤 약 830회를 더 위임했다. I 지시를 받은 팀도 위임 호출의 약 74%는 첫 소스 수정 전에 완료했다. 프롬프트에서 정한 역할과 실행 기록의 수정 전·수정 중·수정 후 구간이 정확히 일치하는 것은 아니다.

ProgramBench에서는 목표 실행 파일을 여러 방향으로 실행해 봐야 명세가 드러난다. Commit0-Lite에서는 함수 틀과 테스트가 이미 주어져 구현 위임이 가장 효과적인 단일 단계로 나타났다. 어느 단계의 정보가 과제 시작 시점에 주어져 있는지에 따라 비교가 달라진다.

## **6. Can Heterogeneous Teams Scale More Efficiently?**

Sol 리드에 Luna 워커를 붙이고 어느 단계에 위임하는지가 여전히 중요한지 확인했다. 비동기 P 구성은 단독 Sol 대비 올랐던 전원 Sol P 팀의 점수 증가분 중 47.5%를 얻었다. 그때 지불한 추가 비용은 전원 Sol P 팀의 추가 비용 중 13.9%였다. 이 비율의 분모는 각각 단독 Sol 대비 증가분이다.

리드가 계획을 기다리는 조건에서도 차이가 컸다. 계획 워커에게 추가로 쓴 100달러당 점수 증가분은 Luna가 51.0점, Sol이 3.8점이었다. 같은 돈으로 얻은 점수는 약 13배 차이다.

Luna 워커를 구현에 배치했을 때는 비용이 늘고 점수는 단독 Sol보다 낮았다. 검증에만 넣었을 때는 점수가 거의 그대로였다. 워커를 Luna로 고정한 비교에서는 리드를 Luna에서 Terra, Terra에서 Sol로 바꿀수록 점수가 올랐다. Terra 리드와 Luna 워커를 묶은 계획 팀은 단독 Sol보다 점수가 10.3% 낮았다.

![Figure 7. 리드와 워커 조합에 따른 전체 추론 비용과 평균 점수](https://momozzing.github.io/assets/images/scaling-inference-time/fig7-strong-leads-paired.png)

*Figure 7 · 리드와 워커 조합에 따른 전체 추론 비용과 평균 점수. [원문 PDF 8쪽](https://arxiv.org/pdf/2610.17471v1#page=8)*

## **7. How Many Workers Should a Team Have?**

리드가 워커 수를 정하게 둔 앞선 실험과 달리 이번에는 Sol 리드에 Luna 워커를 2, 4, 8, 16명씩 고정했다. 전부 비동기로 실행했다. Figure 8의 왼쪽은 워커 수별 점수, 오른쪽은 총 추론 비용과 점수다. 고정 규모 팀은 구성당 한 번씩 평가했다.

![Figure 8. Sol 리드와 Luna 워커의 인원별 점수 및 비용](https://momozzing.github.io/assets/images/scaling-inference-time/fig8-where-additional-agents.png)

*Figure 8 · Sol 리드와 Luna 워커의 인원별 점수 및 비용. [원문 PDF 9쪽](https://arxiv.org/pdf/2610.17471v1#page=9)*

계획 워커를 2명 뒀을 때 점수는 단독보다 3.2%, 16명일 때는 7.1% 높았다. 계획 워커 16명과 Sol 리드 한 명으로 구성한 팀은 강한 동종 팀에 1.4점 차이까지 접근했고 비용은 70% 적었다. 이때 Luna 워커 16명을 고정한 팀은 한 번 실행했고, 비교 대상인 전원 Sol 팀은 고유 워커를 최대 다섯 명으로 제한해 세 번 실행한 평균을 썼다. 모델 단가와 배정 방식이 함께 달라졌다. 구현과 검증은 워커 2명에서 4명으로 늘릴 때 개선됐지만 그 뒤에는 더 좋아지지 않았다. 구현 워커들이 같은 파일에 쓰는 일은 드물었다. 저자들은 추가 계획 워커가 실행 파일에 대한 새 정보를 가져오는 동안, 구현 워커 증원은 이미 세운 계획을 더 작은 단위로 나누는 데 그쳤다고 해석했다.

## **8. Does inter-agent communication help?**

비동기 동종 팀에 실행 중인 다른 에이전트로 메시지를 보낼 수 있는 도구를 추가했다. 대조군도 위임 지시, 종료 보고, 공유 작업 공간을 쓴다. 그래서 이 비교가 묻는 것은 실행 중 직접 메시지가 추가로 도움이 되는가다.

Sol PIV 팀에서 메시지의 84%는 워커에서 리드로 갔다. 주로 조사 중간 결과, 인터페이스 제안, 검증 실패, 질문을 보냈다. 워커끼리 주고받은 메시지는 과제당 평균 한 건 미만이었다. 최소 지시에서 모델별 메시지 수는 과제당 7~9건이었고, Sol은 Luna보다 메시지 본문을 3.4배 길게 썼다.

![Figure 9. 모델별 직접 메시지 양과 메시지 도구를 추가한 뒤의 점수 변화](https://momozzing.github.io/assets/images/scaling-inference-time/fig9-stronger-models-communicate.png)

*Figure 9 · 모델별 직접 메시지 양과 메시지 도구를 추가한 뒤의 점수 변화. [원문 PDF 10쪽](https://arxiv.org/pdf/2610.17471v1#page=10)*

도구를 추가한 뒤 Sol과 Terra의 점수 차이는 불확실성 범위 안에 있었다. Luna는 지시에 따라 4.4~7.1점 낮았다. Figure 9의 빗금은 워커가 호출했지만 도구가 거부한 건이다. 도구 호출과 실제 전달을 같은 건수로 세면 팀이 정보를 얼마나 주고받았는지 다르게 보일 수 있다.

## **9. Related Work**

CAID\*는 작업 의존성을 반영한 위임과 분리된 작업 공간을 쓴다. Agensh\*는 코딩 에이전트의 자기 조직화와 더 큰 팀 규모를 조사한다. 이 논문은 동일한 리드·워커 계층에서 위임 단계, 모델, 팀 규모를 바꿔 비교했다.

CAID는 의존 관계에 맞춰 소프트웨어 작업을 나누고 워커를 별도 작업 공간에서 비동기로 실행하는 방식이다.

Agensh는 여러 코딩 에이전트가 작업을 스스로 나누도록 하고 팀 규모에 따른 변화를 보는 시스템이다.

## **10. Discussion and Conclusion**

ProgramBench에서 Sol 팀은 단독보다 높은 평균 점수를 냈고 비용도 늘었다. 부록에서 최소한의 지시만 받은 Opus 4.7 팀은 단독과 거의 같았고, Haiku 4.5 팀은 단독을 넘지 못했다. 위임의 이득은 리드가 실제로 어떤 일을 맡기는지에 따라 달라졌다. 팀을 쓴다면 어떤 단계에 위임하고 어느 역할에 강한 모델을 놓는지에 따라 그 비용이 크게 달라졌다.

실험은 하나의 리드·워커 계층과 공유 샌드박스를 사용했다. 서로 의존하는 에이전트가 대등하게 협업하거나 리드 하나가 전체 상황을 따라가기 어려운 프로젝트에서는 메시지의 효과가 달라질 수 있다. 두 벤치마크 모두 프로그램을 새로 구현하는 과제다. Commit0-Lite는 16개 과제라 차이를 단정하기 어렵고, 비용과 점수의 비교에 팀의 안전성 평가는 포함되지 않았다.

## **11. 지금 관점: 워커에게 언제 일을 넘길까**

앞서 본 [Scaling Discovery Paper review](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)에서는 같은 문제를 푸는 에이전트들의 중간 공유를 독립 실행과 비교했다. 이번 논문은 위임과 종료 보고가 있는 팀에서 실행 중 메시지의 추가 효과를 본다. 중간에 새 정보가 넘어가는지 알려면 평소의 종료 보고와 얼마나 겹치는지도 확인해야 한다.

동작을 조사하는 데 오래 걸리는 과제라면 워커별로 확인할 범위를 나누고, 재현 입력과 관찰한 출력을 적어 달라고 할 만하다. 리드가 어떤 구현 결정을 내리기 전에 그 보고가 도착했는지, 보고를 받아 결정이 바뀌었는지도 실행 기록에서 볼 수 있다. 같은 과제에서 단독과 계획 위임, 계획 위임과 직접 메시지 추가를 각각 비교하면 어떤 변경에 비용이 들었는지 추적하기 쉽다.

함수 틀과 테스트가 이미 있는 일에서는 계획 워커가 확인할 새 정보가 적을 수 있다. 구현을 나눴다면 워커 숫자와 함께 리드의 통합·재검증 시간도 재고 싶다. 과제당 추론 비용과 끝날 때까지의 시간을 동시에 기록해야, 워커를 더 붙였을 때의 차이를 실제 운영 조건에 대입할 수 있다.
