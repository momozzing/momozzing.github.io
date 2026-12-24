---
date: 2026-12-18 06:00:00 +0900
title: "[paper review] Argus: A General-Purpose Agentic Reasoning Runtime for Long-Horizon Tasks"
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
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2608.05144v2#page=2)"
---

Argus: A General-Purpose Agentic Reasoning Runtime for Long-Horizon Tasks

[https://arxiv.org/abs/2608.05144](https://arxiv.org/abs/2608.05144)

다음 세션에 ‘이 접근은 실패했다’고만 남기면 어디까지 다시 시도해도 될지 알 수 없다. Argus는 반례가 성립한 조건과 검토 판정까지 함께 넘긴다. SWE-Bench Pro 731개 과제에서 전체 런타임은 약 **78%**, Direct Copilot은 약 **59%**를 풀었다. Argus가 쓴 전체 토큰은 1.41배였다.

Argus는 상하이교통대와 마이크로소프트 등이 만든 장기 작업용 에이전트 런타임이다.

상단 Figure 1의 가운데에는 Manager, Planner, Engineer, Reviewer가 함께 쓰는 작업 공간이 있고, 그 주변에는 과제별로 다른 척도로 잰 평가 결과가 있다.

그림과 표는 Boxiu Li 외, *Argus*, [arXiv:2608.05144v2](https://arxiv.org/abs/2608.05144v2)에서 본체만 잘라 실었다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## **1. Introduction**

점수를 바로 낼 수 있는 작업은 개선 여부를 매번 확인할 수 있다. 수학 문제에서 처음 시도한 풀이가 막히거나, 소프트웨어 요청을 구현하는 도중 빠진 제약이 드러나는 경우다.

Argus는 사용자가 원한 일, 현재 목표, 알려진 제약, 성공을 판정할 기준을 작업 계약에 기록한다. 목표를 바꿔야 하면 기존 경로가 왜 막혔는지와 누가 변경을 승인했는지를 남긴다.

## **2. Related Work**

<span id="21-autonomous-research-systems"></span><span id="22-long-horizon-agent-runtimes-and-memory"></span><span id="23-learning-from-research-trajectories"></span><span id="24-evaluation-of-research-agents"></span>실행 가능한 평가기가 있으면 코드를 고칠 때마다 점수를 확인할 수 있다. 연구 주제를 정하고 실험을 설계해 논문을 쓰는 과정에서는 앞 단계의 가정부터 다시 검토할 일이 생긴다. 이때 다음 세션이 알아야 하는 건 최종 산출물과 그 결론을 뒷받침한 과정이다.

Argus는 어떤 역할이 기록을 제안했고 누가 이를 다음 작업에 쓰도록 승인했는지 남긴다. 저자들은 이 기록에서 수정 요청 이후의 재작업과 다음 미션의 계획을 추적하고, 장기적으로는 이런 기록을 모델 학습 자료로 쓸 가능성도 논의한다.

## **3. Problem Formulation**

Argus에서 연구는 한 번의 답변으로 끝나는 일이 아니다. 가설을 세우고 실행한 뒤, 결과를 확인해 다음 시도에 반영하는 과정이다. 논문은 이를 설명하기 위해 미션이 진행되는 방식, 검토를 거쳐 남는 상태, 그 상태가 후속 과제에 주는 가치를 구분한다.

### 미션은 어떻게 진행되는가

<span id="31-dense-intelligence-tasks"></span>하나의 연구 목표를 다루는 **캠페인**은 범위와 완료 기준이 정해진 여러 **미션**으로 나뉜다. 각 미션에서 Planner가 작업과 의존성을 정하면 Engineer가 실행하고 결과를 측정한다. <span id="32-role-state-and-stage-dynamics"></span>Reviewer가 수정을 요청하면 Engineer가 같은 미션에서 다시 작업한다. 승인되거나 진행이 막히면 Manager가 결정을 넘겨받아 현재 단계에 머물지, 다음으로 넘어갈지, 이전 단계로 돌아갈지 정한다.

![Figure 2. 연구 단계의 이동과 미션 안에서 반복되는 역할별 검토](https://momozzing.github.io/assets/images/argus/fig2-operational-model-long-horizon.png)

*Figure 2 · 연구 단계의 이동과 미션 안에서 반복되는 역할별 검토. [원문 PDF 6쪽](https://arxiv.org/pdf/2608.05144v2#page=6)*

### 다음 미션으로 무엇을 넘기는가

<span id="34-online-life-and-runtime-evolution"></span><span id="37-the-information-advantage-of-process-data"></span>완성된 산출물만 봐서는 어떤 접근을 시도했고 왜 포기했는지 알기 어렵다. Argus는 미션의 목표, 계획, 산출물, 검토 판정, 공유 상태 변경을 실행 기록에 연결한다. <span id="310-role-resolved-vertical-traces"></span>후속 미션이 앞선 결과를 실제로 사용했는지는 이 기록을 따라가며 확인할 수 있다. 당장 필요한 근거와 미해결 질문은 짧은 체크포인트에 담아 다음 세션에 전달한다.

<span id="35-capability-set-expansion"></span>승인된 결과는 메모리, 작업 절차, 검증 기준, 역할 배정 정책을 바꾸는 데 쓰인다. 모델 가중치는 고정한다. <span id="38-reusable-state-and-compounding-intelligence"></span>저장된 절차가 오래되거나 새 과제가 더 어려우면 재사용이 오히려 손해일 수 있다. 같은 후속 과제를 갱신 전후의 상태에서 각각 실행해 실패나 자원 사용이 줄었는지 비교해야 한다.

### 실행과 검토의 가치는 어떻게 재는가

<span id="33-dense-intelligence-density"></span>논문은 시간당 토큰 처리량에 유효한 추론·실행·검증의 비중을 곱해 직접 작업에 쓰인 정도를 추정한다. 결과 재정리와 상태 동기화에 든 비용은 따로 집계한다. <span id="36-research-value"></span>연구 성과는 새로 얻은 결과, 검토를 통과할 가능성, 후속 과제에서의 재사용 가치를 함께 본다. 실험에서는 성공률이나 실행 시간처럼 과제에 맞는 단위를 유지한다.

<span id="39-review-as-selective-error-correction"></span>검토가 실제로 품질을 높이는지도 따로 본다. 저자들은 처음 제안이 맞을 확률과 Reviewer가 맞은 제안·틀린 제안을 각각 승인할 확률로, 승인된 결과의 정확도를 추정한다. 맞는 제안을 승인할 가능성이 틀린 제안을 승인할 가능성보다 높을 때 검토를 거친 결과의 정확도가 올라간다.

## **4. Argus Runtime**

<span id="41-system-overview"></span>Manager는 목표와 단계 전환을 맡고 Planner는 범위와 의존성을 가진 미션을 만든다. Engineer는 도구를 실행하고 산출물과 측정값을 남긴다. Reviewer는 실행 기록과 실제 산출물을 읽고 완료, 수정 요청, 진행 불가 중 하나를 기록한다. 아래 표는 역할별 책임과 각 역할이 확정하는 결과를 정리한다.

![Table 1. 네 역할이 맡는 결정과 산출물](https://momozzing.github.io/assets/images/argus/table1-role-separation-argus.png)

*Table 1 · 네 역할이 맡는 결정과 산출물. [원문 PDF 9쪽](https://arxiv.org/pdf/2608.05144v2#page=9)*

### 세션이 바뀌어도 이어지는 작업 기록

<span id="42-bounded-missions-over-durable-state"></span>스케줄러는 의존성 순서에 따라 미션을 하나씩 배정한다. Engineer와 Reviewer는 라운드마다 새 모델 세션을 쓰고, 같은 `CHECKPOINT.md`에서 근거와 미해결 질문, 다음 할 일을 읽는다. Engineer가 실행 뒤 그 파일을 갱신한다. 독립 검토를 요청한 라운드에서는 Reviewer가 마지막으로 수정하고, 자체 검토로 마치면 Engineer가 남긴 파일이 인계된다. 스킬은 경로를 알려 주고, 필요한 내용을 가져오는 일은 각 역할에 맡긴다.

<span id="43-review-and-completion"></span>자체 검토가 허용된 저위험 작업에서는 Engineer가 검증기 결과를 보고 독립 검토를 생략할 수 있다. 단계 종료 작업이나 정책상 필수인 작업에서는 독립 Reviewer를 호출한다. 어떤 경로로 완료 판정을 내렸는지와 그때의 실행 결과는 이벤트 기록에서 확인할 수 있다.

### 검증된 절차를 남기고 멈출 시점 정하기

<span id="44-verification-gated-fixed-model-runtime-self-evolution"></span>메모리와 스킬은 실행 과정에서 후보를 만들고 Reviewer가 보관할 형태를 확정한다. 체크리스트는 Planner, 역할 배정 정책은 Manager가 관리한다. 다음 미션은 이전에 통과한 검사법이나 다시 시도할 필요가 없는 실패 경로를 가져올 수 있다.

<span id="45-reliability-and-resource-governance"></span>라운드 상한이나 진척 기준에 걸리면 미션을 멈추거나 상위 결정으로 넘긴다. 목표 자체나 구체적인 계약 조항을 바꾸려면 바뀌는 조항을 명시한 확인이 필요하다. 모델 호출과 외부 작업의 예산은 실행 전에 확인하고, 끝난 뒤 사용량을 정산한다.

## **5. Empirical Methodology**

### 성공률과 실행 비용의 비교 조건

<span id="51-research-questions"></span>평가는 과제별 성능, 상태가 쌓이는 동안의 비용 변화, 검토 뒤 복구를 본다. 수학 사례에서는 검토된 중간 결과가 다음 미션에 실제로 어떻게 들어갔는지를 살핀다.

<span id="52-benchmark-suite"></span>SWE-Bench Pro(실제 저장소 이슈를 수정하고 공식 실행 테스트로 채점하는 벤치마크)에서는 731개 과제를 쓴다. Argus와 Direct Copilot 모두 Copilot에서 GPT-5.5/xhigh를 사용한다. 나머지 여섯 평가는 Codex에서 GPT-5.5를 사용하고, 과제마다 정해진 점수나 실행 시간을 보고한다.

<span id="53-swe-bench-pro-runtime-self-evolution-analysis"></span>과제 묶음인 Wave를 실행 순서대로 나누고 완료된 묶음에서 과제당 평균을 구한다. 입력 토큰에는 배정, 스킬 적용, 실행, 독립 검토가 포함된다. 활성 작업 시간에서는 오케스트레이션 대기, 환경 준비, 외부 검증과 작업 뒤 지식 정리를 뺀다. 이 구간별 비용 분석에는 Argus 실행 기록만 있다.

### 수정 요청과 다음 미션의 기록을 추적하는 법

<span id="54-swe-bench-pro-reviewer-analysis"></span>Reviewer가 실제로 호출됐는지에 따라 검토 경로를 센다. 수정 요청이 있었다면 나중에 공식 검증기를 통과했는지와 Reviewer도 최종적으로 `done`을 냈는지를 각각 센다.

<span id="55-representative-vertical-trace-protocol"></span>에르되시–자르파시(Erdős–Gyárfás) 수학 캠페인 하나에서 역할별 행동과 보관된 결과를 추적한다. 한 접근의 반례와 증명을 동반한 결과 여섯 건이 다음 미션에 어떤 영향을 줬는지 본다.

<span id="56-theory-to-measurement-mapping"></span>리뷰의 수정 요청 이후 복구는 공식 검증으로 보고, 재사용 효과의 단서는 구간별 토큰과 시간에서 찾는다.

## **6. Results**

### 일곱 평가에서 확인한 성과

<span id="61-capability-floor-across-seven-arenas"></span>아래 표는 소프트웨어 수정, GPU 커널 최적화, 모델 학습과 연구 과제 등 일곱 평가의 결과다.

![Table 4. 일곱 평가의 실행 조건과 결과](https://momozzing.github.io/assets/images/argus/table4-results-across-seven.png)

*Table 4 · 일곱 평가의 실행 조건과 결과. [원문 PDF 14쪽](https://arxiv.org/pdf/2608.05144v2#page=14)*

SWE-Bench Pro에서는 약 78%를 풀었고 Direct Copilot은 약 59%를 풀었다. Argus 전체 토큰은 1.41배였다. AARRI-Bench(연구 인턴이 하는 세부 과제를 평가하는 벤치마크)에서는 82개 중 63개를 풀어 76.8%를 기록했다. 원문이 비교한 기존 최고치는 68.3%다. 이 값은 선행 연구의 보고치다. 같은 백본으로 대조군을 직접 실행한 SWE-Bench Pro와 비교 조건이 다르다.

### 수정 요청을 받은 43건의 결말

<span id="62-knowing-when-to-stop-verification-routing-and-non-termination"></span>731개 중 466개(63.7%)에 독립 Reviewer를 불렀고 265개는 Engineer 자체 검토로 갔다.

![Figure 3. 과제에 따라 자체 검토와 독립 검토로 나뉘는 경로](https://momozzing.github.io/assets/images/argus/fig3-adaptive-reviewer-routing.png)

*Figure 3 · 과제에 따라 자체 검토와 독립 검토로 나뉘는 경로. [원문 PDF 15쪽](https://arxiv.org/pdf/2608.05144v2#page=15)*

독립 검토 466개 가운데 388개는 첫 검토에서 승인됐고 35개는 진행 불가로 끝났다. 수정 요청을 받은 43개 중 34개(79.1%)가 이후 공식 테스트를 통과했다. 같은 43개 중 검토 절차의 엄격한 복구 기준까지 충족한 건 22개(51.2%)였다. 테스트 통과와 검토 완료를 같은 수치로 세면 이 차이가 사라진다. 독립 검토가 붙은 과제는 자체 검토 과제보다 평균 입력 토큰을 2.75배, 활성 작업 시간을 1.80배 썼다. 검토 경로가 과제와 정책에 따라 정해졌으므로 이 두 배수에는 과제 구성 차이가 섞여 있다. Reviewer만 제외한 대조 실험이 없으므로, 전체 시스템이 Direct Copilot보다 약 19%p 앞선 이유를 검토 한 단계의 효과로 돌릴 수는 없다.

![Figure 4. SWE-Bench Pro 전체 성능과 Argus의 구간별 토큰 및 시간](https://momozzing.github.io/assets/images/argus/fig4-outcome-review-longitudinal.png)

*Figure 4 · SWE-Bench Pro 전체 성능과 Argus의 구간별 토큰 및 시간. [원문 PDF 16쪽](https://arxiv.org/pdf/2608.05144v2#page=16)*

<span id="63-cost-of-the-mechanism-as-state-accumulates"></span>초기 W1–6과 성숙 구간 W19–22를 비교하면 과제당 입력 토큰이 295만에서 233만으로 21% 줄었다. 과제당 활성 작업 시간은 8.52분에서 7.25분으로 15% 줄었다. 중간 W13–18은 토큰이 147만까지 낮아졌지만 10.42분이 걸렸고, 마지막 W23–24에서는 토큰과 시간이 모두 직전 구간보다 늘었다.

<span id="64-measured-process-quantities"></span>구간마다 과제 구성이 바뀌었다. 후반의 토큰 감소를 상태 재사용의 효과로 해석하려면, 같은 과제를 초기 상태와 누적 상태에서 각각 돌린 결과가 필요하다.

### 반례 하나가 다음 미션을 바꾼 과정

<span id="65-objective-revision-in-a-mathematical-campaign"></span>Planner는 우선 비용이 적게 드는 반례 검사를 선택했다. Engineer가 반례를 찾아 유효 범위를 기록하고 Reviewer가 확인하자, 이 결과는 이후에 피할 경로로 남았다. 여섯 건의 증명 기반 결과에는 다시 유도한 기준 결과 두 건도 포함된다. 다음 미션은 이전 기록을 읽고 한 상한을 27에서 25로 좁혔다.

![Figure 5. 수학 캠페인에서 보관한 반례와 증명 결과](https://momozzing.github.io/assets/images/argus/fig5-reviewed-claim-frontier.png)

*Figure 5 · 수학 캠페인에서 보관한 반례와 증명 결과. [원문 PDF 17쪽](https://arxiv.org/pdf/2608.05144v2#page=17)*

<span id="66-efficiency-attribution-in-the-mathematical-case"></span>18개 미션 중 6개는 연구 결과를 진전시켰고 4개는 결과를 직접 확인했다. 7개는 기록과 검토 상태를 정리했고 1개는 채택된 결과 없이 중단됐다. 미션 개수 기준으로 직접 작업은 10/18, 성공한 보조 작업까지 합하면 17/18이다.

### 원고 제출, 칩 설계, 소재 생성의 서로 다른 완료 기준

<span id="67-objective-revision-at-campaign-scale"></span>논문 제작 사례 여섯 건은 합산 640 캠페인 시간에 미션 254개, 단계 되돌림 16회를 거쳐 제출 단계까지 갔다. 대표 사례에서는 시도한 방법을 일곱 차례 반려한 뒤, 효과가 없거나 성능이 떨어지는 조건을 조사하는 4,500행짜리 실험으로 방향을 바꿨다. 한 프로젝트에서는 최종 원고가 완성됐지만 별도 품질 상태가 진행 불가로 남았다.

<span id="68-a-chip-the-runtime-designed-ace-2"></span>추론 가속기 사례는 Qwen2.5-0.5B의 24개 층을 연결해 두 토큰을 생성하는 시뮬레이션 범위에서 검증했다. 물리 쪽의 검증 범위는 셀 단위 합성과 정적 타이밍 분석까지다.

<span id="69-simplifying-a-published-method-materials-generation"></span>다공성 소재 구조 생성에서는 모델, 적분 방식, 점수 함수, 연산 예산을 맞춰 비교했다. 989개 구조에서 예산을 8회 순전파로 맞추면 독립 생성 후 가장 좋은 후보를 고른 쪽이 55.21%, 기존 방법이 52.38%를 통과했다. 후보 선택 점수를 설계할 때도 같은 989개 구조를 썼다. 새 구조를 따로 떼어 같은 개선 폭이 나오는지 확인할 필요가 있다.

## **7. Analysis and Discussion**

<span id="71-system-level-performance"></span><span id="72-reviewer-as-selective-error-correction"></span><span id="73-autonomous-research-production"></span><span id="74-persistent-state-and-verification-gated-runtime-self-evolution"></span><span id="75-endogenous-harnessing-when-a-plan-becomes-a-constraint"></span><span id="76-from-runtime-learning-to-model-training"></span><span id="77-vertical-research-in-mathematics"></span><span id="78-verticals-whose-verifier-the-runtime-does-not-own"></span><span id="79-connecting-theory-and-results"></span>SWE-Bench Pro의 약 19%p 차이에는 계획, 도구 실행, 공유 상태, 검토가 모두 들어 있다. **검토가 몇 문제를 더 풀게 했는지** 알려면 같은 과제에서 독립 검토만 껐다 켜는 비교가 필요하다. 논문이 남긴 기록으로는 수정 요청 뒤 어떤 패치가 공식 검증을 통과했는지까지 확인할 수 있다.

수학 사례에서는 기록을 재사용한 경로가 더 잘 보인다. Reviewer가 확인한 반례를 다음 Planner가 읽고 탐색 범위를 좁혔다. 반대로 Planner가 고른 접근이 미션의 고정 조건으로 들어가면, Reviewer가 더 나은 방법을 발견해도 같은 라운드에서 범위를 직접 바꿀 수 없다. 다음 세션에 넘길 때 이미 검증한 제약과 다시 검토할 가정을 구분할 이유다.

완료의 의미도 과제에 따라 달랐다. 원고는 제출 단계, 가속기는 합성과 타이밍 분석, 소재 후보는 외부 구조 검증기에서 평가가 끝났다. 이 기록을 후속 모델의 학습에 쓴다면 각 판정이 무엇을 확인했는지도 함께 남겨야 한다.

## **8. Limitations and Future Work**

검토 여부를 무작위로 배정하지 않았고, 시간이 지나면서 저장소와 과제 난도가 바뀌었다. 원문은 한 과제 묶음을 초기 상태와 누적 상태에서 각각 다시 실행해 비교하지 않았다. Direct Copilot의 구간별 토큰과 시간 기록도 없어, 21%와 15%를 메모리 갱신의 효과로 돌릴 수 없다. 서로 다른 모델을 비교할 근거도 제한적이다. 별도 GLM-5.2 실행은 진행 중이었고 같은 백엔드의 대조군이 없었다.

검증기가 측정하는 속성이 요구사항과 어긋날 수 있다. 사용자와 목표를 조정하는 과정의 효과는 공개 전향 연구로 측정되지 않았다. 논문 제작 사례의 완료는 제출 단계 기준이며 학회 채택이나 독립 동료 평가를 검증하지 않았다.

## **9. Conclusion**

Argus의 체크포인트는 다음 작업자가 다시 확인할 수 있는 근거를 남긴다. 수학 사례에서 그 근거는 반례가 성립한 범위였고, 코드 수정에서는 검토 판정과 테스트 결과였다. 이 기록으로 다음 결정을 설명할 수 있다는 점과 기록을 쌓으면 성능이 얼마나 오르는지는 별도로 검증해야 한다.

## **10. 지금 관점: 에이전트가 다음 작업에 무엇을 넘길까**

앞에서 본 [Scaling Discovery Paper review](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)는 같은 문제를 푸는 에이전트가 중간 결과를 공유할 때의 이득과 비용을 비교했다. 여기서는 앞 세션의 결론을 누가 확인해서 다음 세션의 입력으로 남기느냐가 중요하다. 실행 이력은 길게 보관하더라도 다음 에이전트가 처음 읽는 문서에는 합의된 결과, 그 근거, 미해결 질문 정도면 된다.

체크포인트에 실패한 시도를 적을 때는 반례가 성립한 범위도 함께 남겨야 다음 작업이 적용 가능한 경로까지 지우지 않는다.

같은 작업 묶음에 초기 체크포인트와 누적 체크포인트를 번갈아 주면 어떤 정보가 재탐색을 줄였는지 볼 수 있다. 검토 호출의 효과는 같은 위험도의 과제에서 호출 여부를 바꿔 비교해 보고 싶다. 성공률과 토큰 외에 외부 검사와 대기를 포함한 실제 경과 시간도 같이 남기면 도입 비용을 판단하기 쉽다.
