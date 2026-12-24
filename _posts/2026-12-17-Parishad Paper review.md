---
date: 2026-12-17 06:00:00 +0900
title: "[paper review] Two Calls Beat Five Agents: Evaluating Multi-Agent Pipelines Against Self-Refinement for Local Language Models"
excerpt: "GSM8K 500문제에서 자기 검토는 다섯 역할이 평문을 주고받는 방식보다 21문제를 더 맞혔다. 코드 문제에서는 정답까지 다시 쓰게 한 탓에 성능이 떨어졌다."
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
  image: /assets/images/two-calls-beat-five-agents/fig1-accuracy-average-tokens.png
  teaser: /assets/images/two-calls-beat-five-agents/fig1-accuracy-average-tokens.png
  image_description: "Figure 1. 직접 호출, 에이전트 파이프라인과 자기 수정의 정확도 및 평균 토큰 비교"
  caption: "[원문 Figure 1 · PDF 5쪽](https://arxiv.org/pdf/2607.26922v1#page=5)"
---

Two Calls Beat Five Agents: Evaluating Multi-Agent Pipelines Against Self-Refinement for Local Language Models

[https://arxiv.org/abs/2607.26922](https://arxiv.org/abs/2607.26922)

다섯 역할을 거친 수학 풀이와 초안을 한 번 더 검토한 풀이 중 어느 쪽이 나았을까? 같은 로컬 7B 모델로 GSM8K 500문제를 풀었을 때 평문으로 소통한 팀은 **82.0%**, 두 번 호출한 자기 검토는 **86.2%**를 맞혔다. 코드 문제에서는 이미 통과한 답까지 다시 쓰게 하는 비용이 컸다.

Parishad는 독립 연구자 Ashish Prajapati와 Om Mohite가 실험에 사용한 다섯 역할의 에이전트 파이프라인이다.

그림과 표는 [원문 PDF](https://arxiv.org/pdf/2607.26922v1)에서 인용했다.

## **1. Introduction**

역할을 나누면 풀이 계획, 실행, 검토를 각각 다른 프롬프트로 맡길 수 있다. 이 설계가 작동하려면 각 역할이 지시를 따르고, 다음 역할에 필요한 정보를 전달해야 한다. 저자들은 역할을 모두 동일한 로컬 7B 모델에 맡겼을 때 이 가정이 성립하는지 물었다.

과제는 GSM8K(초등 수준의 산술 문장제)와 HumanEval(함수 명세에 맞춰 Python 코드를 작성하는 벤치마크)이다. 수학에서는 정답 수치를 뽑아 채점한다. 코드에서는 처음 생성한 후보 하나가 제공된 테스트를 통과했는지로 pass@1을 잰다.

## **2. Related Work**

<span id="21-multi-agent-llm-systems"></span><span id="22-self-refinement"></span><span id="23-small-model-reasoning"></span><span id="24-gap-addressed"></span>여러 역할이 초안을 고치는 방식과 한 모델이 자기 답을 다시 읽는 방식에는 공통점이 있다. 다음 호출이 앞선 답에서 무엇을 보존하고 무엇을 바꿀지 결정한다는 점이다. 다섯 역할을 두면 중간에 계획을 점검할 기회가 늘지만, 앞선 제약을 메시지로 옮기는 과정도 길어진다.

저자들은 작은 로컬 모델 하나로 이 차이를 살폈다. 역할을 나눈 조건에서는 다음 단계가 메시지를 제대로 읽었는지를, 두 번 호출한 조건에서는 첫 답이 맞았는데도 고쳤는지를 따로 셌다. 이 두 기록이 있어야 최종 정답률이 떨어진 지점을 찾을 수 있다.

## **3. System and Methods**

### 역할 사이에 어떤 형식으로 답을 넘겼나

<span id="31-the-parishad-pipeline"></span>Darbari는 질문을 읽고 과제 유형, 제약, 난이도, 원하는 출력 형식을 정리한다. Majumdar는 그 명세를 단계별 계획으로 바꾼다. Sainik은 질문과 명세, 계획을 받아 초안을 작성한다. Prerak은 초안과 앞선 출력을 보면서 정확성, 완결성, 일관성을 확인한다. Raja는 전체 출력을 보고 풀이와 검토 의견이 어긋나는 부분을 조정해 최종 답을 낸다.

<span id="32-communication-variants"></span>Pipeline V1에서는 역할마다 정해진 필드를 가진 JSON 객체를 생성하도록 요구한다. 파싱에 성공하면 구조화된 객체를 전달하고, 실패하면 원문 텍스트를 그대로 넘긴다. Pipeline V2는 같은 역할 순서를 사용한다. 대신 프롬프트에 번호 목록이나 제목 같은 표기만 지정하고 출력 문자열을 파싱 없이 넘긴다. 이 비교에는 메시지 직렬화 형식, 역할 프롬프트, 파싱과 실패 처리의 차이가 함께 들어 있다.

![Figure 2. 다섯 역할 사이에 JSON과 평문으로 정보를 전달한 조건 비교](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/fig2-json-communication-plain.png)

*Figure 2 · 다섯 역할 사이에 JSON과 평문으로 정보를 전달한 조건 비교. [원문 PDF 6쪽](https://arxiv.org/pdf/2607.26922v1#page=6)*

### 두 번째 호출에서 무엇을 고치게 했나

<span id="33-self-refinement"></span>두 버전의 첫 번째 호출은 같은 프롬프트로 초안을 쓴다. V1은 모든 문제에서 두 번째 호출을 실행한다. 검토한 뒤 지정된 형식으로 최종 답을 다시 내도록 요구한다. V2는 코드 블록이 닫혀 있으면 검토 호출을 건너뛴다. 검토가 실행되면 구체적인 버그가 있을 때만 코드를 고친다. 수정 사항이 없으면 첫 응답을 유지한다. V2의 실험 결과는 HumanEval에만 있다.

<span id="34-direct-baseline"></span>수학 문제는 단계별로 풀고 마지막에 답을 적도록 한 번 요청한다. 코드 문제는 완성된 Python 함수를 코드 블록에 넣도록 한 번 요청한다.

<span id="35-experimental-setup"></span>llama.cpp에서 Qwen2.5-7B-Instruct의 GGUF Q4_K_M(4비트 양자화 형식) 모델을 구동했다. 컨텍스트는 4,096토큰이고, 모델의 모든 층을 GPU에 올렸다. 논문에 적힌 실행 환경은 Windows, 12세대 Intel Core i7, RAM 31GB이며 난수 시드는 42다.

GSM8K는 Direct, 평문 파이프라인, Self-Refine V1에서 500문제를 썼다. JSON 파이프라인은 200문제를 썼다. HumanEval은 164문제 평가를 기본으로 하지만, 본문 4.4절과 결과 표를 보면 JSON 파이프라인은 50문제에서 종료했다.

## **4. Results**

### 수학과 코드에서 갈린 정답률과 비용

<span id="41-main-results"></span>아래 표는 두 과제의 정답률, 문제당 평균 생성 토큰, 평균 실행 시간을 비교한다.

![Table 1. GSM8K와 HumanEval에서 방법별 정답률, 토큰 수와 실행 시간](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/table1-main-results-across.png)

*Table 1 · GSM8K와 HumanEval에서 방법별 정답률, 토큰 수와 실행 시간. [원문 PDF 4쪽](https://arxiv.org/pdf/2607.26922v1#page=4)*

GSM8K에서 평문으로 넘긴 다섯 역할은 82.0%를 기록했다. 직접 답한 경우는 75.0%였다. JSON 파이프라인은 200문제에서 45.0%였다. 평문 조건과는 표본 크기가 다르다. HumanEval에서도 JSON 조건은 50문제에서 56.0%를 기록했다. 나머지 조건의 164문제와 분모가 다르다. Self-Refine V1은 86.2%로 평문 파이프라인보다 4.2%p 높았다. 두 조건은 각각 500문제를 풀었다. 논문에는 시드 42가 적혀 있고 반복 실험에 따른 신뢰구간은 없다. 이 차이는 21문제에 해당한다. 자기 검토 안에서 첫 답을 다시 읽어 얻은 순증가는 네 문제로, 비교 기준이 다르다.

![Figure 1. 방법별 평균 토큰 사용량과 정답률](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/fig1-accuracy-average-tokens.png)

*Figure 1 · 방법별 평균 토큰 사용량과 정답률. [원문 PDF 5쪽](https://arxiv.org/pdf/2607.26922v1#page=5)*

HumanEval에서는 직접 답한 경우 96.3%, 평문 파이프라인 81.7%, Self-Refine V1 66.5%였다. V2에서 코드 블록이 닫혔는지 보고 검토를 생략하자 95.1%를 기록했다.

<span id="42-token-efficiency"></span>수학에서 Self-Refine V1은 문제당 평균 416토큰을 생성했다. 평문 파이프라인은 3,098토큰을 생성했다. 평문 파이프라인이 약 7.4배 많은 토큰을 썼다. 평균 실행 시간은 각각 6.5초와 30.4초였다. HumanEval에서는 Self-Refine V1이 1,260토큰을 쓰고 직접 호출은 466토큰을 썼다. 토큰을 더 쓴 V1의 통과율이 더 낮았다.

### 두 번째 호출이 고친 답과 망친 답

<span id="43-self-refine-detailed-analysis"></span>GSM8K에서 Self-Refine V1의 첫 호출만 채점하면 85.4%였다. 두 번째 호출이 오답 5개를 고치고 정답 1개를 틀리게 바꿔 최종 86.2%가 됐다. HumanEval의 첫 호출은 95.1%였다. V1의 두 번째 호출은 오답 4개를 고치고 정답 51개를 깨뜨렸다. V2는 164문제 중 163개에서 검토를 건너뛰고, 남은 하나에서도 원래 답을 유지했다.

![Table 2. 두 번째 호출로 고친 오답, 깨뜨린 정답, 검토를 생략한 건수](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/table2-self-refinement-call-by-call-analysis.png)

*Table 2 · 두 번째 호출로 고친 오답, 깨뜨린 정답, 검토를 생략한 건수. [원문 PDF 4쪽](https://arxiv.org/pdf/2607.26922v1#page=4)*

<span id="44-pipeline-v1-runtime"></span>HumanEval의 JSON 파이프라인은 처음 50문제에서 문제당 평균 920초가 걸렸다. 164문제에 약 42시간이 걸린다는 값은 그 평균으로 계산한 추정치다.

## **5. Analysis**

### 다음 역할에 깨진 메시지가 전달되는 경우

<span id="51-why-json-communication-fails"></span>저자들은 닫는 괄호 누락, 이스케이프 오류, 잘린 응답, JSON 밖 설명을 실패 형태로 든다. 이 경우 다음 역할은 구조화된 필드 대신 깨진 JSON 조각과 설명이 섞인 원문을 받는다. 역할을 여러 번 거치며 앞선 문제의 맥락이나 제약을 놓칠 수 있다는 것이 논문의 설명이다.

### 이미 맞힌 코드까지 다시 쓰면 생기는 일

<span id="52-why-self-refine-v1-fails-on-code-and-how-v2-fixes-it"></span>매번 함수를 다시 출력하게 하면 이미 테스트를 통과한 코드도 수정 대상이 된다. 공유된 첫 답변은 164문제 중 156문제에서 이미 맞았다. V2는 코드 블록의 끝을 검사하고 검토 프롬프트에서 수정하지 않을 선택지를 준다. 원문 3.3절은 V1을 무조건 호출로 설명하고 5.2절은 불확실성 표현을 찾는 게이트가 전부 통과시켰다고 설명한다. 결과에서 V1의 검토 생략 건수는 0이다.

<span id="53-ablation-what-actually-matters-in-self-refine"></span>아래 표는 HumanEval에서 검토의 실행 여부와 재작성 지시를 바꿨을 때 첫 답변보다 얼마나 고쳤고 얼마나 틀렸는지 보여준다.

![Table 3. HumanEval에서 검토 생략과 재작성 지시에 따른 수정 및 회귀 건수](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/table3-self-refine-ablation-humaneval.png)

*Table 3 · HumanEval에서 검토 생략과 재작성 지시에 따른 수정 및 회귀 건수. [원문 PDF 7쪽](https://arxiv.org/pdf/2607.26922v1#page=7)*

검토를 계속 실행하되 재작성을 강제하지 않은 Variant A는 두 문제를 고쳤고 기존 정답을 깨뜨리지 않았다. 이 조건의 96.3%는 직접 호출과 같다. 호출 수는 두 번과 한 번으로 다르다. Variant C는 163개를 건너뛰었는데도 검토에 들어간 한 문제를 재작성하면서 통과율이 94.5%로 내려갔다.

<span id="54-task-type-determines-optimal-strategy"></span>수학에서는 두 번째 호출이 순수하게 네 문제를 더 맞혔다. 코드에서는 같은 종류의 재작성 지시가 통과율을 낮췄다. 저자들은 직접 호출의 성능에 따라 자기 수정을 적용할 기준을 제안한다. 85%나 90% 같은 경계값을 일반 기준으로 쓰려면 성능 수준이 다른 과제에서 추가 비교가 필요해 보인다.

## **6. Discussion**

<span id="61-why-pipelines-were-expected-to-help"></span><span id="62-the-plain-text-recovery"></span><span id="63-the-self-refine-tradeoff"></span><span id="64-limitations"></span>수학 문제에서 평문을 쓰자 중간 응답을 파싱하지 못하는 문제는 사라졌다. 대신 프로그램이 필수 필드를 확인할 수도 없게 됐다. JSON 조건의 표본이 더 작고 실패 시 처리 방식도 달라서, 45.0%와 82.0%의 차이를 형식 하나로 설명하기는 어렵다.

검토 단계에서도 두 선택을 구분할 필요가 있다. **검토를 호출할지**, 그리고 **기존 답을 반드시 덮어쓸지**다. HumanEval에서 검토를 매번 실행하면서 기존 답을 유지할 수 있게 한 조건은 정답을 하나도 잃지 않았다. 같은 모델이라도 두 번째 요청의 문구가 바뀌면 결과가 달라졌다.

양자화한 Qwen2.5-7B-Instruct 하나와 수학·코드 두 과제로 얻은 결과다. 특히 JSON 파이프라인의 문제당 평균 920초는 해당 장비에서 실행한 코드 문제 50개에 한정된다.

## **7. Conclusion**

평문 파이프라인은 JSON 비교군보다 높은 정답률을 보고했다. 수학에서는 두 번의 호출이 평문 파이프라인보다 적은 토큰으로 더 많이 맞혔다. 코드에서는 매번 답을 다시 쓰는 지시가 기존 정답을 깨뜨릴 수 있었다.

## **8. 지금 관점: 답을 다시 쓰게 할 때**

[Scaling Discovery Paper review](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)가 에이전트들이 중간 결과를 공유할 때의 성능과 비용을 다뤘다면, 이번 논문에서는 한 모델 안에서 넘기는 메시지의 형식과 검토 지시를 비교한다.

로컬 모델에 역할을 추가하는 실험이라면 같은 문제 묶음에서 정답률, 파싱 실패 건수, 토큰, 지연을 같이 보고 싶다. 그래야 메시지를 넘기는 구간에서 생긴 문제와 풀이 자체의 오류를 구분할 수 있다. JSON이 필요한 인터페이스라면 출력 제약이나 유효성 검사 뒤 제한된 재시도를 넣은 조건도 비교해 볼 만하다.

코드 검토를 붙일 때는 초안과 수정안을 둘 다 보존하면 두 번째 호출이 고친 건수와 깨뜨린 건수를 셀 수 있다. 실행 가능한 검사가 있다면 코드 블록이 닫혔는지보다 그 검사 결과로 교체를 결정하는 편이 궁금하다.
