---
date: 2026-12-18 06:00:00 +0900
title: "Argus Paper review"
excerpt: "Argus는 새 세션에 검토된 체크포인트를 넘겨 장기 작업을 이어간다. SWE-Bench Pro에서는 Direct Copilot보다 약 19%p 더 풀었고, 전체 토큰은 1.41배 썼다."
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Multi-Agent
  - Memory
  - Paper review
toc: true
toc_sticky: true
field: agent
header:
  image: /assets/images/argus/fig1-argus-runtime-breadth.png
  teaser: /assets/images/argus/fig1-argus-runtime-breadth.png
  image_description: "네 역할의 작업 흐름과 공유 작업 공간 (논문 Figure 1)"
  caption: "[원문 Figure 1](https://arxiv.org/abs/2608.05144)"
---

Argus: A General-Purpose Agentic Reasoning Runtime for Long-Horizon Tasks

[https://arxiv.org/abs/2608.05144](https://arxiv.org/abs/2608.05144)

Argus는 상하이교통대와 마이크로소프트 등이 만든 장기 작업용 에이전트 런타임이다.
Boxiu Li 등 27명이 arXiv에 올린 논문이다.
Manager, Planner, Engineer, Reviewer가 작업을 나누고, 다음 세션은 검토를 거친 프로젝트 상태에서 시작한다.
그림 가운데는 네 역할이 공유하는 작업 공간이고, 주변은 서로 다른 단위로 잰 벤치마크 결과다.

![네 역할의 작업 흐름과 공유 작업 공간 (논문 Figure 1)](https://momozzing.github.io/assets/images/argus/fig1-argus-runtime-breadth.png)

그림과 표는 Boxiu Li 외, *Argus*, [arXiv:2608.05144v2](https://arxiv.org/abs/2608.05144v2)에서 본체만 잘라 실었다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## **1. Introduction**

점수를 바로 낼 수 있는 작업은 개선 여부를 매번 확인할 수 있다.
수학 문제에서 처음 시도한 풀이가 막히거나, 소프트웨어 요청을 구현하는 도중 빠진 제약이 드러나는 경우다.

Argus는 사용자가 원한 일, 현재 목표, 알려진 제약, 성공을 판정할 기준을 작업 계약에 기록한다.
목표를 바꿔야 하면 기존 경로가 왜 막혔는지와 누가 변경을 승인했는지를 남긴다.

## **2. Related Work**
### **2.1 Autonomous Research Systems**

논문은 실행 가능한 평가기로 프로그램 개선을 반복하는 연구와, 아이디어에서 원고까지 여러 단계를 다루는 연구를 함께 검토한다.
Argus는 이런 연구 절차를 받치는 실행 환경과 작업 상태의 승계에 초점을 둔다.
### **2.2 Long-Horizon Agent Runtimes and Memory**

선행 연구는 모델에 도구를 연결하고, 관찰과 피드백이나 실행 절차를 여러 시도에 걸쳐 보관했다.
Argus는 저장 후보를 만든 역할과 실제로 반영하는 역할을 구분한다.
### **2.3 Learning from Research Trajectories**

최종 답 외에 도구 실행, 측정, 검토 결과를 남기면 다음 작업의 근거로 쓸 수 있다.
저자들은 이 기록을 이후 모델 학습에 활용할 가능성도 제시한다.
### **2.4 Evaluation of Research Agents**

기존 평가는 저장소 수준의 수정과 연구 과정의 여러 과제를 포함한다.
이 논문은 과제 점수에 더해 실행 중 검토와 재작업 기록을 분석한다.

## **3. Problem Formulation**

Argus에서 연구는 한 번의 답변으로 끝나는 일이 아니다. 가설을 세우고 실행한 뒤, 결과를 확인해 다음 시도에 반영하는 과정이다. 논문은 이를 설명하기 위해 미션이 진행되는 방식, 검토를 거쳐 남는 상태, 그 상태가 후속 과제에 주는 가치를 구분한다.

### 미션은 어떻게 진행되는가

<span id="31-dense-intelligence-tasks"></span>하나의 연구 목표를 다루는 **캠페인**은 범위와 완료 기준이 정해진 여러 **미션**으로 나뉜다. 각 미션에서 Planner가 작업과 의존성을 정하면 Engineer가 실행하고 결과를 측정한다. <span id="32-role-state-and-stage-dynamics"></span>Reviewer가 수정을 요청하면 Engineer가 같은 미션에서 다시 작업한다. 승인되거나 진행이 막히면 Manager가 결정을 넘겨받아 현재 단계에 머물지, 다음으로 넘어갈지, 이전 단계로 돌아갈지 정한다.

### 다음 미션으로 무엇을 넘기는가

<span id="34-online-life-and-runtime-evolution"></span><span id="37-the-information-advantage-of-process-data"></span>완성된 산출물만 봐서는 어떤 접근을 시도했고 왜 포기했는지 알기 어렵다. Argus는 미션의 목표, 계획, 산출물, 검토 판정, 공유 상태 변경을 실행 기록에 연결한다. <span id="310-role-resolved-vertical-traces"></span>후속 미션이 앞선 결과를 실제로 사용했는지는 이 기록을 따라가며 확인할 수 있다. 당장 필요한 근거와 미해결 질문은 짧은 체크포인트에 담아 다음 세션에 전달한다.

<span id="35-capability-set-expansion"></span>승인된 결과는 메모리, 작업 절차, 검증 기준, 역할 배정 정책을 바꾸는 데 쓰인다. 모델 가중치는 고정한다. <span id="38-reusable-state-and-compounding-intelligence"></span>저장된 절차가 오래되거나 새 과제가 더 어려우면 재사용이 오히려 손해일 수 있다. 같은 후속 과제를 갱신 전후의 상태에서 각각 실행해 실패나 자원 사용이 줄었는지 비교해야 한다.

### 실행과 검토의 가치는 어떻게 재는가

<span id="33-dense-intelligence-density"></span>논문은 시간당 토큰 처리량에 유효한 추론·실행·검증의 비중을 곱해 직접 작업에 쓰인 정도를 추정한다. 결과 재정리와 상태 동기화에 든 비용은 따로 집계한다. <span id="36-research-value"></span>연구 성과는 새로 얻은 결과, 검토를 통과할 가능성, 후속 과제에서의 재사용 가치를 함께 본다. 실험에서는 성공률이나 실행 시간처럼 과제에 맞는 단위를 유지한다.

<span id="39-review-as-selective-error-correction"></span>검토가 실제로 품질을 높이는지도 따로 본다. 저자들은 처음 제안이 맞을 확률과 Reviewer가 맞은 제안·틀린 제안을 각각 승인할 확률로, 승인된 결과의 정확도를 추정한다. 맞는 제안을 승인할 가능성이 틀린 제안을 승인할 가능성보다 높을 때 검토를 거친 결과의 정확도가 올라간다.

## **4. Argus Runtime**

### **4.1 System Overview**

Manager는 목표와 단계 전환을 맡고 Planner는 범위와 의존성을 가진 미션을 만든다.
Engineer는 도구를 실행하고 산출물과 측정값을 남긴다.
Reviewer는 실행 기록과 실제 산출물을 읽고 완료, 수정 요청, 진행 불가 중 하나를 기록한다.
아래 표는 역할별 책임과 각 역할이 확정하는 결과를 정리한다.

![네 역할이 맡는 결정과 산출물 (논문 Table 1)](https://momozzing.github.io/assets/images/argus/table1-role-separation-argus.png)

### **4.2 Bounded Missions over Durable State**

스케줄러는 의존성 순서에 따라 미션을 하나씩 배정한다.
Engineer와 Reviewer는 라운드마다 새 모델 세션을 쓰고, 같은 `CHECKPOINT.md`에서 근거와 미해결 질문, 다음 할 일을 읽는다.
Engineer가 실행 뒤 그 파일을 갱신한다.
독립 검토를 요청한 라운드에서는 Reviewer가 마지막으로 수정하고, 자체 검토로 마치면 Engineer가 남긴 파일이 인계된다.
스킬은 경로를 알려 주고, 필요한 내용을 가져오는 일은 각 역할에 맡긴다.

### **4.3 Review and Completion**

자체 검토가 허용된 저위험 작업에서는 Engineer가 검증기 결과를 보고 독립 검토를 생략할 수 있다.
단계 종료 작업이나 정책상 필수인 작업에서는 독립 Reviewer를 호출한다.
어떤 경로로 완료 판정을 내렸는지와 그때의 실행 결과는 이벤트 기록에서 확인할 수 있다.

### **4.4 Verification-Gated Fixed-Model Runtime Self-Evolution**

메모리와 스킬은 실행 과정에서 후보를 만들고 Reviewer가 보관할 형태를 확정한다.
체크리스트는 Planner, 역할 배정 정책은 Manager가 관리한다.
다음 미션은 이전에 통과한 검사법이나 다시 시도할 필요가 없는 실패 경로를 가져올 수 있다.

### **4.5 Reliability and Resource Governance**

라운드 상한이나 진척 기준에 걸리면 미션을 멈추거나 상위 결정으로 넘긴다.
목표 자체나 구체적인 계약 조항을 바꾸려면 바뀌는 조항을 명시한 확인이 필요하다.
모델 호출과 외부 작업의 예산은 실행 전에 확인하고, 끝난 뒤 사용량을 정산한다.

## **5. Empirical Methodology**
### **5.1 Research Questions**

평가는 과제별 성능, 상태가 쌓이는 동안의 비용 변화, 검토 뒤 복구를 본다.
수학 사례에서는 검토된 중간 결과가 다음 미션에 실제로 어떻게 들어갔는지를 살핀다.
### **5.2 Benchmark Suite**

SWE-Bench Pro(실제 저장소 이슈를 수정하고 공식 실행 테스트로 채점하는 벤치마크)에서는 731개 과제를 쓴다.
Argus와 Direct Copilot 모두 Copilot에서 GPT-5.5/xhigh를 사용한다.
나머지 여섯 평가는 Codex에서 GPT-5.5를 사용하고, 과제마다 정해진 점수나 실행 시간을 보고한다.
### **5.3 SWE-Bench Pro Runtime Self-Evolution Analysis**

과제 묶음인 Wave를 실행 순서대로 나누고 완료된 묶음에서 과제당 평균을 구한다.
입력 토큰에는 배정, 스킬 적용, 실행, 독립 검토가 포함된다.
활성 작업 시간에서는 오케스트레이션 대기, 환경 준비, 외부 검증과 작업 뒤 지식 정리를 뺀다.
이 구간별 비용 분석에는 Argus 실행 기록만 있다.
### **5.4 SWE-Bench Pro Reviewer Analysis**

Reviewer가 실제로 호출됐는지에 따라 검토 경로를 센다.
수정 요청이 있었다면 나중에 공식 검증기를 통과했는지와 Reviewer도 최종적으로 `done`을 냈는지를 각각 센다.
### **5.5 Representative Vertical-Trace Protocol**

에르되시–자르파시(Erdős–Gyárfás) 수학 캠페인 하나에서 역할별 행동과 보관된 결과를 추적한다.
한 접근의 반례와 증명을 동반한 결과 여섯 건이 다음 미션에 어떤 영향을 줬는지 본다.
### **5.6 Theory-to-Measurement Mapping**

리뷰의 수정 요청 이후 복구는 공식 검증으로 보고, 재사용 효과의 단서는 구간별 토큰과 시간에서 찾는다.

## **6. Results**

### **6.1 Capability Floor Across Seven Arenas**

아래 표는 소프트웨어 수정, GPU 커널 최적화, 모델 학습과 연구 과제 등 일곱 평가의 결과다.

![일곱 평가의 실행 조건과 결과 (논문 Table 4)](https://momozzing.github.io/assets/images/argus/table4-results-across-seven.png)

SWE-Bench Pro에서는 약 78%를 풀었고 Direct Copilot은 약 59%를 풀었다.
Argus 전체 토큰은 1.41배였다.
AARRI-Bench(연구 인턴이 하는 세부 과제를 평가하는 벤치마크)에서는 82개 중 63개를 풀어 76.8%를 기록했다.
원문이 비교한 기존 최고치는 68.3%다.

### **6.2 Knowing When to Stop: Verification Routing and Non-Termination**

731개 중 466개(63.7%)에 독립 Reviewer를 불렀고 265개는 Engineer 자체 검토로 갔다.
독립 검토 466개 가운데 388개는 첫 검토에서 승인됐고 35개는 진행 불가로 끝났다.
수정 요청을 받은 43개 중 34개가 나중에 공식 테스트를 통과했다.
22개는 수정한 뒤 Reviewer의 완료 판정까지 받았다.
독립 검토가 붙은 과제는 자체 검토 과제보다 평균 입력 토큰을 2.75배, 활성 작업 시간을 1.80배 썼다.
검토 경로가 과제와 정책에 따라 정해졌으므로 이 두 배수에는 과제 구성 차이가 섞여 있다.

### **6.3 Cost of the Mechanism as State Accumulates**

초기 W1–6과 성숙 구간 W19–22를 비교하면 과제당 입력 토큰이 295만에서 233만으로 21% 줄었다.
과제당 활성 작업 시간은 8.52분에서 7.25분으로 15% 줄었다.
중간 W13–18은 토큰이 147만까지 낮아졌지만 10.42분이 걸렸고, 마지막 W23–24에서는 토큰과 시간이 모두 직전 구간보다 늘었다.

![SWE-Bench Pro 전체 성능과 Argus의 구간별 토큰 및 시간 (논문 Figure 4)](https://momozzing.github.io/assets/images/argus/fig4-outcome-review-longitudinal.png)

### **6.4 Measured Process Quantities**

수정 요청을 받은 과제 중 79.1%가 공식 검증기 통과로 이어졌고, 51.2%가 Reviewer의 완료 판정까지 받았다.

### **6.5 Objective Revision in a Mathematical Campaign**

Planner는 우선 비용이 적게 드는 반례 검사를 선택했다.
Engineer가 반례를 찾아 유효 범위를 기록하고 Reviewer가 확인하자, 이 결과는 이후에 피할 경로로 남았다.
여섯 건의 증명 기반 결과에는 다시 유도한 기준 결과 두 건도 포함된다.
다음 미션은 이전 기록을 읽고 한 상한을 27에서 25로 좁혔다.

![수학 캠페인에서 보관한 반례와 증명 결과 (논문 Figure 5)](https://momozzing.github.io/assets/images/argus/fig5-reviewed-claim-frontier.png)

### **6.6 Efficiency Attribution in the Mathematical Case**

18개 미션 중 6개는 연구 결과를 진전시켰고 4개는 결과를 직접 확인했다.
7개는 기록과 검토 상태를 정리했고 1개는 채택된 결과 없이 중단됐다.
미션 개수 기준으로 직접 작업은 10/18, 성공한 보조 작업까지 합하면 17/18이다.

### **6.7 Objective Revision at Campaign Scale**

논문 제작 사례 여섯 건은 합산 640 캠페인 시간에 미션 254개, 단계 되돌림 16회를 거쳐 제출 단계까지 갔다.
대표 사례에서는 시도한 방법을 일곱 차례 반려한 뒤, 효과가 없거나 성능이 떨어지는 조건을 조사하는 4,500행짜리 실험으로 방향을 바꿨다.
한 프로젝트에서는 최종 원고가 완성됐지만 별도 품질 상태가 진행 불가로 남았다.

### **6.8 A Chip the Runtime Designed: ACE-2**

추론 가속기 사례는 Qwen2.5-0.5B의 24개 층을 연결해 두 토큰을 생성하는 시뮬레이션 범위에서 검증했다.
물리 쪽의 검증 범위는 셀 단위 합성과 정적 타이밍 분석까지다.

### **6.9 Simplifying a Published Method: Materials Generation**

다공성 소재 구조 생성에서는 모델, 적분 방식, 점수 함수, 연산 예산을 맞춰 비교했다.
989개 구조에서 예산을 8회 순전파로 맞추면 독립 생성 후 가장 좋은 후보를 고른 쪽이 55.21%, 기존 방법이 52.38%를 통과했다.
이 데이터는 후보 선택 점수를 설계하는 데에도 쓰였다.

## **7. Analysis and Discussion**

### **7.1 System-Level Performance**

SWE-Bench Pro의 약 19%p 차이는 계획, 실행, 공유 상태, 검토를 포함한 전체 런타임의 비교다.

### **7.2 Reviewer as Selective Error Correction**

Reviewer의 수정 요청은 같은 미션에서 재실행으로 이어진다.
검토 후 공식 테스트 통과 기록으로 어떤 패치가 회복됐는지 확인할 수 있다.

### **7.3 Autonomous Research Production**

여섯 사례의 제출 단계 완료는 세션을 교체하고 실험을 다시 해도 캠페인이 이어졌다는 관찰이다.
단계 상태와 별도로 저장한 품질 판정은 시점에 따라 어긋날 수 있다.

### **7.4 Persistent State and Verification-Gated Runtime Self-Evolution**

체크포인트는 새 세션의 시작점을 제공하고 실행 기록은 그 근거를 보존한다.
수학 사례에는 이전 결과를 가져다 쓴 기록이 있으며, 코딩 평가에는 여러 과제에 걸친 비용 변화가 있다.

### **7.5 Endogenous Harnessing: When a Plan Becomes a Constraint**

Planner가 세운 기술적 접근이 미션의 고정 범위에 들어가면, Reviewer가 더 나은 대안을 찾아도 그 라운드에서 범위를 직접 수정할 권한이 없다.

### **7.6 From Runtime Learning to Model Training**

저자들은 실행 궤적을 지도학습이나 선호학습, 강화학습의 데이터로 바꾸는 후속 연구를 제안한다.

### **7.7 Vertical Research in Mathematics**

검토된 반례와 보조 결과가 계획의 입력이 되면서, 후속 미션은 이미 배제한 경로를 건너뛰고 남은 문제를 다룬다.

### **7.8 Verticals Whose Verifier the Runtime Does Not Own**

가속기에서는 합성과 타이밍 도구가 제시된 범위를 평가했고, 소재에서는 외부 구조 검증기가 후보들을 채점했다.

### **7.9 Connecting Theory and Results**

논문은 반례와 증명 이력을 과정 기록의 활용 사례로, 검토 뒤 공식 테스트 통과를 오류 교정 사례로 든다.
구간별 자원 사용량은 상태가 쌓인 뒤의 운영 특성을 보여 준다.

## **8. Limitations and Future Work**

검토 여부를 무작위로 배정하지 않았고, 시간이 지나면서 저장소와 과제 난도가 바뀌었다.
같은 과제를 초기 상태와 누적 상태에서 반복 실행한 결과는 원문에서 확인 못 함.
Direct Copilot의 구간별 토큰과 시간 기록도 없어, 21%와 15%를 메모리 갱신의 효과로 돌릴 수 없다.
서로 다른 모델을 비교할 근거도 제한적이다. 별도 GLM-5.2 실행은 진행 중이었고 같은 백엔드의 대조군이 없었다.

검증기가 측정하는 속성이 요구사항과 어긋날 수 있다.
사용자와 목표를 조정하는 과정의 효과는 공개 전향 연구로 측정되지 않았다.
논문 제작 사례의 완료는 제출 단계 기준이며 학회 채택이나 독립 동료 평가를 검증하지 않았다.

## **9. Conclusion**

Argus는 역할별 판단과 결과를 프로젝트 상태에 남겨 모델 세션이 바뀐 뒤에도 장기 작업을 이어간다.

## **10. 지금 관점: 에이전트가 다음 작업에 무엇을 넘길까**

앞에서 본 [Scaling Discovery Paper review](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)는 같은 문제를 푸는 에이전트가 중간 결과를 공유할 때의 이득과 비용을 비교했다.
여기서는 앞 세션의 결론을 누가 확인해서 다음 세션의 입력으로 남기느냐가 중요하다.
실행 이력은 길게 보관하더라도 다음 에이전트가 처음 읽는 문서에는 합의된 결과, 그 근거, 미해결 질문 정도면 된다.

-> 체크포인트에 실패한 시도를 적을 때는 반례가 성립한 범위도 함께 남겨야 다음 작업이 적용 가능한 경로까지 지우지 않는다.

같은 작업 묶음에 초기 체크포인트와 누적 체크포인트를 번갈아 주면 어떤 정보가 재탐색을 줄였는지 볼 수 있다.
검토 호출의 효과는 같은 위험도의 과제에서 호출 여부를 바꿔 비교해 보고 싶다.
성공률과 토큰 외에 외부 검사와 대기를 포함한 실제 경과 시간도 같이 남기면 도입 비용을 판단하기 쉽다.
