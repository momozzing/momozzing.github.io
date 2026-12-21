---
date: 2026-12-17 06:00:00 +0900
title: "Parishad Paper review"
excerpt: "로컬 7B 모델에서 다섯 역할이 평문을 주고받으면 수학 정답률이 회복됐다. 같은 문제를 두 번 호출했을 때는 토큰을 더 적게 쓰고도 더 많이 맞혔다."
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
  caption: "[원문 Figure 1](https://arxiv.org/abs/2607.26922)"
---

Two Calls Beat Five Agents: Evaluating Multi-Agent Pipelines Against Self-Refinement for Local Language Models

[https://arxiv.org/abs/2607.26922](https://arxiv.org/abs/2607.26922)

Parishad는 독립 연구자 Ashish Prajapati와 Om Mohite가 실험에 사용한 다섯 역할의 에이전트 파이프라인이다.
같은 로컬 모델을 한 번 부를 때, 초안을 두 번째 호출에서 검토할 때, 다섯 역할이 순서대로 메시지를 넘길 때를 비교했다.
arXiv에 올라온 논문이다.

![한 번 답하기, 다섯 역할에 넘기기, 초안을 다시 검토하기를 비교한 흐름 (논문 Section 3 기반)](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/review-execution-paths.png)

## **1. Introduction**

역할을 나누면 풀이 계획, 실행, 검토를 각각 다른 프롬프트로 맡길 수 있다.
이 설계가 작동하려면 각 역할이 지시를 따르고, 다음 역할에 필요한 정보를 전달해야 한다.
저자들은 역할을 모두 동일한 로컬 7B 모델에 맡겼을 때 이 가정이 성립하는지 물었다.

과제는 GSM8K(초등 수준의 산술 문장제)와 HumanEval(함수 명세에 맞춰 Python 코드를 작성하는 벤치마크)이다.
수학에서는 정답 수치를 뽑아 채점한다.
코드에서는 처음 생성한 후보 하나가 제공된 테스트를 통과했는지로 pass@1을 잰다.

## **2. Related Work**

### **2.1 Multi-Agent LLM Systems**

관련 연구로는 소프트웨어 개발 역할을 나누는 ChatDev\*와 MetaGPT\*, 에이전트 간 대화를 구성하는 AutoGen\*, 코드 생성과 테스트를 반복하는 AgentCoder\*가 나온다.
저자들은 이러한 선행 실험이 대체로 GPT-3.5 또는 GPT-4급 모델을 썼다는 점에서 출발한다.

ChatDev — 개발 작업을 역할 간 대화로 진행하는 멀티 에이전트 시스템.

MetaGPT — 소프트웨어 개발 절차를 역할과 산출물로 나누어 전달하는 프레임워크.

AutoGen — 여러 에이전트가 메시지를 주고받으며 작업하는 흐름을 구성하는 프레임워크.

AgentCoder — 코드 생성과 테스트 작성·실행을 여러 역할로 나누고 결과를 다시 코드 생성에 반영하는 시스템.

### **2.2 Self-Refinement**

Self-Refine\*는 모델이 자기 답변에 피드백을 만들고 이를 바탕으로 답을 고친다.
Reflexion\*도 말로 된 피드백을 쓴다. 반성 내용을 다음 시도에 참고할 수 있게 남긴다.

Self-Refine — 초기 답변에 대한 모델의 피드백을 같은 답변의 수정에 사용하는 반복 기법.

Reflexion — 시도에서 얻은 피드백을 자연어로 정리해 후속 시도에 반영하는 기법.

### **2.3 Small Model Reasoning**

작은 모델에 풀이 단계를 적으라고 하는 Chain-of-Thought\* 연구가 있다.
이 논문의 비교 단위는 프롬프트 하나 안에서의 풀이 단계보다 호출 간 역할과 인계 방식이다.

Chain-of-Thought — 최종 답을 내기 전에 중간 풀이 단계를 자연어로 생성하게 하는 프롬프팅 기법.

### **2.4 Gap Addressed**

같은 모델, 실행 환경, 벤치마크를 두고 단일 호출, 두 번의 호출, 다섯 역할을 비교한다.

## **3. System and Methods**

### **3.1 The Parishad Pipeline**

Darbari는 질문을 읽고 과제 유형, 제약, 난이도, 원하는 출력 형식을 정리한다.
Majumdar는 그 명세를 단계별 계획으로 바꾼다.
Sainik은 질문과 명세, 계획을 받아 초안을 작성한다.
Prerak은 초안과 앞선 출력을 보면서 정확성, 완결성, 일관성을 확인한다.
Raja는 전체 출력을 보고 풀이와 검토 의견이 어긋나는 부분을 조정해 최종 답을 낸다.

### **3.2 Communication Variants**

Pipeline V1에서는 역할마다 정해진 필드를 가진 JSON 객체를 생성하도록 요구한다.
파싱에 성공하면 구조화된 객체를 전달하고, 실패하면 원문 텍스트를 그대로 넘긴다.
Pipeline V2는 같은 역할 순서를 사용한다.
대신 프롬프트에 번호 목록이나 제목 같은 표기만 지정하고 출력 문자열을 파싱 없이 넘긴다.
이 비교에는 메시지 직렬화 형식, 역할 프롬프트, 파싱과 실패 처리의 차이가 함께 들어 있다.

### **3.3 Self-Refinement**

두 버전의 첫 번째 호출은 같은 프롬프트로 초안을 쓴다.
V1은 모든 문제에서 두 번째 호출을 실행한다. 검토한 뒤 지정된 형식으로 최종 답을 다시 내도록 요구한다.
V2는 코드 블록이 닫혀 있으면 검토 호출을 건너뛴다.
검토가 실행되면 구체적인 버그가 있을 때만 코드를 고친다. 수정 사항이 없으면 첫 응답을 유지한다.
V2의 실험 결과는 HumanEval에만 있다.

### **3.4 Direct Baseline**

수학 문제는 단계별로 풀고 마지막에 답을 적도록 한 번 요청한다.
코드 문제는 완성된 Python 함수를 코드 블록에 넣도록 한 번 요청한다.

### **3.5 Experimental Setup**

llama.cpp에서 Qwen2.5-7B-Instruct의 GGUF Q4_K_M(4비트 양자화 형식) 모델을 구동했다.
컨텍스트는 4,096토큰이고, 모델의 모든 층을 GPU에 올렸다.
논문에 적힌 실행 환경은 Windows, 12세대 Intel Core i7, RAM 31GB이며 난수 시드는 42다.

GSM8K는 Direct, 평문 파이프라인, Self-Refine V1에서 500문제를 썼다. JSON 파이프라인은 200문제를 썼다.
HumanEval은 164문제 평가를 기본으로 하지만, 본문 4.4절과 결과 표를 보면 JSON 파이프라인은 50문제에서 종료했다.

## **4. Results**

### **4.1 Main Results**

아래 표는 두 과제의 정답률, 문제당 평균 생성 토큰, 평균 실행 시간을 비교한다.
원 논문의 공개 라이선스는 arXiv 배포를 허용하는 형태다. 이 글의 도표는 방법과 보고 수치를 바탕으로 새로 그렸다.

![두 벤치마크에서 직접 호출과 파이프라인, 자기 수정의 정확도·평균 토큰·실행 시간 비교 (논문 Table 1 수치 재구성)](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/review-benchmark-results.png)

GSM8K에서 평문으로 넘긴 다섯 역할은 82.0%를 기록했다. 직접 답한 경우는 75.0%였다.
JSON 파이프라인은 200문제에서 45.0%였다. 평문 조건과는 표본 크기가 다르다.
Self-Refine V1은 86.2%로 평문 파이프라인보다 4.2%p 높았다.

HumanEval에서는 직접 답한 경우 96.3%, 평문 파이프라인 81.7%, Self-Refine V1 66.5%였다.
V2에서 코드 블록이 닫혔는지 보고 검토를 생략하자 95.1%를 기록했다.

### **4.2 Token Efficiency**

수학에서 Self-Refine V1은 문제당 평균 416토큰을 생성했다. 평문 파이프라인은 3,098토큰을 생성했다.
평문 파이프라인이 약 7.4배 많은 토큰을 썼다. 평균 실행 시간은 각각 6.5초와 30.4초였다.
HumanEval에서는 Self-Refine V1이 1,260토큰을 쓰고 직접 호출은 466토큰을 썼다. 토큰을 더 쓴 V1의 통과율이 더 낮았다.

### **4.3 Self-Refine Detailed Analysis**

GSM8K에서 Self-Refine V1의 첫 호출만 채점하면 85.4%였다.
두 번째 호출이 오답 5개를 고치고 정답 1개를 틀리게 바꿔 최종 86.2%가 됐다.
HumanEval의 첫 호출은 95.1%였다. V1의 두 번째 호출은 오답 4개를 고치고 정답 51개를 깨뜨렸다.
V2는 164문제 중 163개에서 검토를 건너뛰고, 남은 하나에서도 원래 답을 유지했다.

### **4.4 Pipeline V1 Runtime**

HumanEval의 JSON 파이프라인은 처음 50문제에서 문제당 평균 920초가 걸렸다.
164문제에 약 42시간이 걸린다는 값은 그 평균으로 계산한 추정치다.

## **5. Analysis**

### **5.1 Why JSON Communication Fails**

저자들은 닫는 괄호 누락, 이스케이프 오류, 잘린 응답, JSON 밖 설명을 실패 형태로 든다.
이 경우 다음 역할은 구조화된 필드 대신 깨진 JSON 조각과 설명이 섞인 원문을 받는다.
역할을 여러 번 거치며 앞선 문제의 맥락이나 제약을 놓칠 수 있다는 것이 논문의 설명이다.

### **5.2 Why Self-Refine V1 Fails on Code (And How V2 Fixes It)**

매번 함수를 다시 출력하게 하면 이미 테스트를 통과한 코드도 수정 대상이 된다.
공유된 첫 답변은 164문제 중 156문제에서 이미 맞았다.
V2는 코드 블록의 끝을 검사하고 검토 프롬프트에서 수정하지 않을 선택지를 준다.
원문 3.3절은 V1을 무조건 호출로 설명하고 5.2절은 불확실성 표현을 찾는 게이트가 전부 통과시켰다고 설명한다. 결과에서 V1의 검토 생략 건수는 0이다.

### **5.3 Ablation: What Actually Matters in Self-Refine**

아래 표는 HumanEval에서 검토의 실행 여부와 재작성 지시를 바꿨을 때 첫 답변보다 얼마나 고쳤고 얼마나 틀렸는지 보여준다.

![HumanEval에서 검토 프롬프트와 게이트에 따른 수정, 회귀, 생략 건수 (논문 Table 3 수치 재구성)](https://momozzing.github.io/assets/images/two-calls-beat-five-agents/review-code-ablation.png)

검토를 계속 실행하되 재작성을 강제하지 않은 Variant A는 두 문제를 고쳤고 기존 정답을 깨뜨리지 않았다.
이 조건의 96.3%는 직접 호출과 같다. 호출 수는 두 번과 한 번으로 다르다.
Variant C는 163개를 건너뛰었는데도 검토에 들어간 한 문제를 재작성하면서 통과율이 94.5%로 내려갔다.

### **5.4 Task Type Determines Optimal Strategy**

수학에서는 두 번째 호출이 순수하게 네 문제를 더 맞혔다. 코드에서는 같은 종류의 재작성 지시가 통과율을 낮췄다.
저자들은 직접 호출의 성능에 따라 자기 수정을 적용할 기준을 제안한다.
-> 85%나 90% 같은 경계값을 일반 기준으로 쓰려면 성능 수준이 다른 과제에서 추가 비교가 필요해 보인다.

## **6. Discussion**

### **6.1 Why Pipelines Were Expected to Help**

계획과 검토를 나누면 각 역할에 좁은 작업을 맡길 수 있다.
그 이득은 앞 역할이 필요한 정보를 만들고 뒤 역할이 이를 읽을 수 있을 때 생긴다.

### **6.2 The Plain Text Recovery**

평문 전달은 이 구현에서 파싱 실패를 피했다.
대신 다음 단계가 필수 필드를 프로그램으로 확인할 수 있는 구조도 빠졌다.
논문의 집계로는 같은 표본과 같은 프롬프트에서 JSON 제약과 실패 처리를 각각 바꿨을 때의 효과를 확인할 수 없다.

### **6.3 The Self-Refine Tradeoff**

수학에서 Self-Refine V1은 정확도와 생성량을 함께 보면 평문 파이프라인보다 앞섰다.
코드 비교에서는 두 번째 호출 자체와 답안을 덮어쓰도록 지시하는 선택을 구분해야 한다.

### **6.4 Limitations**

양자화한 Qwen2.5-7B-Instruct 한 모델과 수학·코드 벤치마크 두 개의 결과다.
다른 모델 크기, 다단계 질의응답, 장문 생성에 같은 결과가 나올지는 확인하지 않았다.
JSON 조건에 사용한 문제 수가 더 적어서 정답률 차이에는 메시지 형식과 표본 차이가 함께 들어갈 수 있다.
920초라는 평균도 해당 실행 환경과 50개 코드 문제에 한정된다.

## **7. Conclusion**

평문 파이프라인은 JSON 비교군보다 높은 정답률을 보고했다.
수학에서는 두 번의 호출이 평문 파이프라인보다 적은 토큰으로 더 많이 맞혔다.
코드에서는 매번 답을 다시 쓰는 지시가 기존 정답을 깨뜨릴 수 있었다.

## **8. 지금 관점: 답을 다시 쓰게 할 때**

[Scaling Discovery Paper review](https://momozzing.github.io/paper%20review/Scaling-Discovery-Paper-review/)가 에이전트들이 중간 결과를 공유할 때의 성능과 비용을 다뤘다면, 이번 논문에서는 한 모델 안에서 넘기는 메시지의 형식과 검토 지시를 비교한다.

-> 로컬 모델에 역할을 추가하는 실험이라면 같은 문제 묶음에서 정답률, 파싱 실패 건수, 토큰, 지연을 같이 보고 싶다. 그래야 메시지를 넘기는 구간에서 생긴 문제와 풀이 자체의 오류를 구분할 수 있다. JSON이 필요한 인터페이스라면 출력 제약이나 유효성 검사 뒤 제한된 재시도를 넣은 조건도 비교해 볼 만하다.

-> 코드 검토를 붙일 때는 초안과 수정안을 둘 다 보존하면 두 번째 호출이 고친 건수와 깨뜨린 건수를 셀 수 있다. 실행 가능한 검사가 있다면 코드 블록이 닫혔는지보다 그 검사 결과로 교체를 결정하는 편이 궁금하다.
