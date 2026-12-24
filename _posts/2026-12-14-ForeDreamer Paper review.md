---
date: 2026-12-14 06:00:00 +0900
title: "[paper review] ForeDreamer: A Self-Evolving Dual-Agent Memory Architecture for Future Event Prediction"
excerpt: "웹 검색 결과를 메모리 서브에이전트가 정리한 뒤 예측 에이전트에 건넨다. Qwen3.5-Flash를 쓴 ForeDreamer는 FutureX에서 정답률 41.08%를 기록했고, 검색 원문을 그대로 읽은 대조군은 32.98%였다."
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Memory
  - Multi-Agent
  - Paper review
toc: true
toc_sticky: true
field: agent-memory
header:
  image: /assets/images/foredreamer/fig1-task-mismatch-existing.png
  teaser: /assets/images/foredreamer/fig1-task-mismatch-existing.png
  image_description: "Figure 1. 기존 메모리 방식과 미래 사건 예측에 필요한 근거의 차이"
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2608.20920v2#page=2)"
---

ForeDreamer: A Self-Evolving Dual-Agent Memory Architecture for Future Event Prediction

[https://arxiv.org/abs/2608.20920](https://arxiv.org/abs/2608.20920)

미래 사건을 예측할 때 같은 통계를 인용한 기사 세 건을 근거 세 개로 세도 될까? ForeDreamer는 검색 결과를 정리하는 역할과 예측을 내리는 역할을 나눴다. Qwen3.5-Flash의 FutureX 정답률은 검색 원문을 읽을 때 **32.98%**, 두 종류의 경험을 함께 갱신한 전체 구성에서 **41.08%**였다.

ForeDreamer는 저장대, 앤트그룹, 싱가포르국립대, 저장공업대 연구자들이 만든 웹 기반 사건 예측 에이전트다.

## **1. Introduction**

예전에 어디로 여행을 예약했는지 물으면 대화 기록에서 해당 사실을 찾으면 된다. 미래의 전기차 시장 점유율을 물으면 기사마다 집계 대상과 기준 시점이 다르고, 비슷한 보도가 여러 번 검색될 수 있다. 검색 결과가 길어져도 예측에 쓸 만한 근거는 몇 줄일 수 있다.

![Figure 1. 대화 이력을 떠올리는 과제와 웹 근거로 미래를 예측하는 과제의 차이](https://momozzing.github.io/assets/images/foredreamer/fig1-task-mismatch-existing.png)

*Figure 1 · 대화 이력을 떠올리는 과제와 웹 근거로 미래를 예측하는 과제의 차이. [원문 PDF 2쪽](https://arxiv.org/pdf/2608.20920v2#page=2)*

그림과 표는 Zhong 외의 [ForeDreamer 원문 v2](https://arxiv.org/abs/2608.20920v2)와 대조했다. [ACL Anthology 출판본](https://aclanthology.org/2026.findings-emnlp.147/)에서도 논문을 읽을 수 있다.

논문은 factual memory(이번 질문의 근거)와 experiential memory(다음 질문에도 쓸 경험)를 구분한다. 앞의 메모리는 검색할 때마다 만들어지고 해당 질문에서만 쓰인다. 뒤의 메모리에는 검색어를 짜는 요령, 근거를 합쳐 판단하는 요령, 검색 문서를 정리하는 절차가 쌓인다. 저자들은 웹에서 가져온 근거를 어떻게 정리할지와, 예측 결과를 보고 그 정리 방법과 판단을 어떻게 개선할지 묻는다.

## **2. ForeDreamer Framework**

Figure 2 위쪽은 질문 하나를 처리하는 흐름이고, 아래쪽은 결과를 채점한 뒤 두 종류의 경험을 갱신하는 흐름이다.

![Figure 2. 검색 근거를 가공해 넘기는 두 에이전트와 예측 경험·증거 처리 절차의 갱신 흐름](https://momozzing.github.io/assets/images/foredreamer/fig2-overview-foredreamer-during.png)

*Figure 2 · 검색 근거를 가공해 넘기는 두 에이전트와 예측 경험·증거 처리 절차의 갱신 흐름. [원문 PDF 3쪽](https://arxiv.org/pdf/2608.20920v2#page=3)*

<span id="21-task-formulation"></span>입력에는 질문과 근거를 사용할 수 있는 시점의 상한이 함께 들어간다. 예를 들어 2025년 금값을 묻는 질문에 2025년 1월 1일 이전이라는 기준이 붙으면, 검색도 그 기준에 맞춰야 한다. 과제에 따라 선택지별 확률이나 개별 답을 출력한다.

### 웹 문서를 읽고 근거를 넘기는 과정

<span id="22-architecture-overview"></span>메인 에이전트는 Experience Bank(반복해서 쓸 수 있는 예측 지침 모음)를 읽고, 무엇을 검색할지와 어떤 답을 낼지 정한다. 서브에이전트는 MemGuide를 따라 문서를 가공한다. MemGuide에는 처리 순서와 사용할 수 있는 도구가 들어 있다. MemTools는 원문 읽기, 필요한 내용 추출, 중간 파일 쓰기처럼 그 순서에 포함되는 실행 연산이다. 메인 에이전트는 검색과 가공을 한 도구 호출로 요청하고, 결과로 돌아온 문서별 근거를 받는다.

<span id="23-forecasting-workflow"></span>메인 에이전트는 검색 가능한 턴마다 검색어를 한 개 보낼 수 있다. 검색 시스템은 기준 시점에 맞춰 근거를 가져오고, 검색 결과를 문서 단위로 정규화해 작업 공간에 쓴다. 서브에이전트는 문서와 질문을 함께 받아 가이드에 있는 도구로 중간 결과를 읽거나 쓰면서 질문에 필요한 근거를 정리한다. 다음 턴의 메인 에이전트는 이미 받은 근거를 보고 검색을 추가할지 결정할 수 있다. 마지막 턴에는 새 검색 없이 모아둔 근거와 Experience Bank로 예측과 이유를 낸다. 실행 중 주고받은 내용, 산출물, 정답과 점수는 이후 갱신에 쓸 기록으로 남긴다.

<span id="24-dual-track-self-evolution-interfaces"></span>텍스트 경로에서는 Experience Bank의 지침을 추가하거나 수정하거나 삭제한다. 절차 경로에서는 검색 결과를 처리한 기록을 검토해 새 MemGuide와 MemTools를 만든다. 같은 오답이 나왔어도, 중요한 정보가 전달되지 않은 경우와 전달된 정보를 잘못 해석한 경우에는 수정할 자리가 다르다.

## **3. Dual-Track Experience Evolution**

두 경로는 이미 정답이 확정된 소규모 질문 묶음을 사용한다. 이 묶음에서 실행 기록을 만들고 갱신 후보도 검증한다.

### 예측에서 얻은 교훈을 문장으로 남기기

<span id="31-textual-forecasting-experience-evolution"></span>검증 점수가 가장 좋은 MemGuide를 고르고, 갱신용 묶음에서 질문 하나를 뽑아 현재 Experience Bank로 실행한다. 편집 역할의 모델은 기록을 본 뒤 지침을 추가·수정·삭제할 후보를 낸다. 같은 가이드로 검증용 질문들을 풀어 기존 지침보다 점수가 좋아지면 그 버전을 채택한다. 예측에 참고할 문구가 바뀌어도, 이 비교에서는 근거 처리 가이드를 고정한다.

### 근거를 처리하는 절차를 갱신하기

<span id="32-procedural-evidence-processing-evolution"></span>절차를 바꾸려면 새 가이드에 적힌 순서와 실제로 호출할 도구가 서로 맞아야 한다. 인터페이스 검사와 검증 실행을 통과한 가이드·도구 조합을 절차 메모리에 넣는다. 가이드는 트리에 저장해 어느 가이드나 처리 방식에서 출발했는지 추적할 수 있게 한다.

<span id="321-vanilla-rollout-based-expansion"></span>부모 가이드를 골라 질문 하나를 실행하고, 검토 역할의 모델이 근거 처리에서 개선할 부분을 찾는다. 검증 순위가 높은 가이드를 더 자주 고르되, 낮은 순위 가이드도 시도할 확률을 남긴다. 개선 요구를 토대로 가이드와 도구를 만들고, 검증용 질문 전부에서 실행을 완료해야 자식 가이드로 등록할 수 있다.

<span id="322-compositional-tool-reuse"></span>FutureX에서 기본 방식으로 만든 도구는 201개였다. 코드 토큰 집합의 겹침 정도를 기준으로 유사도 임계값 0.5에서 묶으니 98개 군집으로 줄었다. 가이드가 달라져도 비슷한 읽기나 쓰기 연산을 여러 번 만들고 있었다. 도구 재사용을 켜면 이미 검증된 도구 중 개선 요구에 맞는 것을 고른 뒤, 빠진 연산만 새로 만든다. 같은 유사도 기준으로 군집 수를 도구 수로 나눈 비율은 48.76%에서 59.09%로 올랐다. 코드가 덜 겹친다는 관찰이다.

<span id="323-diversity-guided-exploration"></span>기본 확장으로 얻은 FutureX 가이드 10개는 모두 도구 중심으로 읽고 가공한 다음 쓰는 구조였다. 탐색을 켜면 실행 기록에서 문제를 찾는 경로 사이에, 기존 처리 방식의 대표 가이드를 보고 다른 순서를 제안하는 경로를 돌린다. 새 실행 기록 없이도 후보를 제안할 수 있고, 제안 뒤에는 같은 검증을 거친다. 이 조건에서 가이드 10개는 처리 구조 네 종류에 걸쳐 나왔다.

![Figure 3. 새 도구 생성, 기존 도구 조합, 다양한 증거 처리 절차 탐색의 차이](https://momozzing.github.io/assets/images/foredreamer/fig3-evolution-procedural-evidence-processing.png)

*Figure 3 · 새 도구 생성, 기존 도구 조합, 다양한 증거 처리 절차 탐색의 차이. [원문 PDF 5쪽](https://arxiv.org/pdf/2608.20920v2#page=5)*

## **4. Experiments**

### 예측 시점과 채점 방식

<span id="41-experimental-setup"></span>Qwen3.5-Flash와 GPT-5.4-Nano를 바꿔가며 실험했다. Prophet Arena는 실제 사건의 결과에 확률을 매기는 벤치마크다. 여기서는 Brier score(예측 확률과 실제 결과의 제곱 오차에 기반한 점수)를 쓰고, 낮을수록 좋다. FutureX는 웹에 올라온 미래 사건 질문에 답하는 벤치마크로, 이 논문에서는 공개 정답과 맞는 비율을 잰다. 실험의 검색은 질문별 기준 시점 이전 자료로 제한했다. 기본 설정에서는 상호작용을 최대 두 턴으로 제한하고 Tavily로 쿼리당 최대 네 건을 검색했다. 검색 문맥은 턴당 최대 3만 자다. Prophet Arena에서는 범주마다 다섯 문항을, FutureX에서는 208문항 중 20문항을 갱신과 검증에 함께 사용했다. FutureX의 나머지 188문항이 테스트 대상이다. 갱신 실행마다 텍스트와 절차를 번갈아 바꾸는 데 총 60회가 배정됐다.

Full Text는 검색 원문을 문맥에 넣는 조건이다. 다른 비교군은 RAG\*와 메모리 시스템 HippoRAG 2\*, Mem0\*, MemoryOS\*, A-MEM\*, LightMem\*, LangMem\*이다. 논문은 이 시스템들을 최종 예측 전에 검색 근거를 처리하는 데 사용했다.

RAG — 검색한 외부 문서를 모델의 입력에 넣어 답을 생성하는 방식.

HippoRAG 2 — 문서에서 뽑은 관계와 구절을 그래프로 연결해 연관된 근거를 찾는 검색 방식.

Mem0 — 대화에서 중요한 정보를 뽑아 장기 저장소에 추가하거나 기존 항목을 갱신하는 시스템.

MemoryOS — 단기·중기·장기 저장소를 두고 기억의 저장, 갱신, 검색을 나눠 처리하는 시스템.

A-MEM — 기억을 연결된 노트로 만들고 새 노트가 들어올 때 관련 노트의 연결과 내용을 갱신하는 시스템.

LightMem — 감각·단기·장기 단계로 기억을 나눠 보존할 내용을 압축하고 통합하는 방식.

LangMem — 에이전트의 장기 기억을 추출·저장·검색·갱신하는 기능을 제공하는 도구 모음.

### 어떤 경험을 갱신했을 때 점수가 달라졌나

<span id="42-evaluation-results"></span>Prophet Arena에서 사건 범주별 Brier score와 평균을 비교했다.

![Table 1. 두 모델의 Prophet Arena 범주별 Brier score](https://momozzing.github.io/assets/images/foredreamer/table1-main-comparison-prophet.png)

*Table 1 · 두 모델의 Prophet Arena 범주별 Brier score. [원문 PDF 6쪽](https://arxiv.org/pdf/2608.20920v2#page=6)*

Qwen3.5-Flash에서 Full Text는 0.2059, 기존 비교군 중 가장 낮은 LightMem은 0.1761, ForeDreamer는 0.1471이었다. GPT-5.4-Nano에서는 Full Text가 0.2084, RAG가 0.1997, ForeDreamer가 0.1839였다. 두 모델 모두 ForeDreamer의 평균이 가장 낮았다. GPT-5.4-Nano의 스포츠 범주에서는 Mem0가 0.1782, ForeDreamer가 0.1919였다.

FutureX에서는 최종 답이 공개 정답과 일치하는 비율을 비교했다.

![Table 2. 두 모델의 FutureX 정답률](https://momozzing.github.io/assets/images/foredreamer/table2-main-comparison-futurex.png)

*Table 2 · 두 모델의 FutureX 정답률. [원문 PDF 6쪽](https://arxiv.org/pdf/2608.20920v2#page=6)*

Qwen3.5-Flash에서 Full Text는 32.98%, A-MEM은 34.95%, ForeDreamer는 41.08%였다. GPT-5.4-Nano에서 Full Text는 27.66%, Mem0는 35.67%, ForeDreamer는 38.83%였다. 기존 비교군 중 가장 높은 값과의 차이는 각각 6.13%p, 3.16%p였다. 부록 C.3에 따르면 ForeDreamer는 검증 상위 다섯 설정으로 테스트를 수행하고 그중 가장 높은 값을 보고했다. 이 격차에 테스트 결과로 설정을 고른 이점이 섞일 수 있다.

Qwen3.5-Flash에서는 텍스트 지침 갱신과 절차 갱신을 하나씩 끄고 두 벤치마크를 다시 평가했다.

![Table 3. 예측 지침과 근거 처리 절차 중 한쪽 갱신을 끈 결과](https://momozzing.github.io/assets/images/foredreamer/table3-dual-track-experience-ablation.png)

*Table 3 · 예측 지침과 근거 처리 절차 중 한쪽 갱신을 끈 결과. [원문 PDF 6쪽](https://arxiv.org/pdf/2608.20920v2#page=6)*

절차 갱신을 끄면 Prophet Arena Brier score는 0.1471에서 0.1663으로, 텍스트 지침 갱신을 끄면 0.1769로 올랐다. FutureX 정답률은 같은 순서로 41.08%에서 38.92%, 33.51%로 내려갔다. 이 비교에서 끈 것은 각 메모리의 갱신이다.

같은 모델에서 도구 재사용과 다양한 처리 절차 탐색의 기여도 따로 비교했다.

![Table 4. 절차 갱신에서 도구 재사용과 탐색을 하나씩 또는 둘 다 끈 결과](https://momozzing.github.io/assets/images/foredreamer/table4-procedural-evolution-optimization-ablation.png)

*Table 4 · 절차 갱신에서 도구 재사용과 탐색을 하나씩 또는 둘 다 끈 결과. [원문 PDF 7쪽](https://arxiv.org/pdf/2608.20920v2#page=7)*

FutureX에서 도구 재사용을 빼면 40.32%, 다양한 절차의 탐색을 빼면 35.64%, 둘 다 빼면 38.50%였다. 이 표에서는 탐색만 뺀 값이 둘 다 뺀 값보다 낮다. 두 기능의 기여를 각각 구해 더하면 전체 개선치를 설명할 수 있을까? 이 비교만으로는 어렵다.

Qwen3.5-Flash에서 검색 조건을 하나씩 바꾼 Table 5를 보면 FutureX의 격차는 검색 결과를 두 개만 가져올 때 0.62%p, 여덟 개를 가져올 때 1.68%p였다. 기본 설정의 8.10%p 차이가 모든 검색 환경에서 유지되지는 않았다. FutureX에서 검색 제공자를 Firecrawl로 바꾸자 Full Text가 43.94%, ForeDreamer가 45.96%였고, 기본 설정의 차이 8.10%p는 2.02%p로 줄었다.

![Table 5. 검색 조건을 하나씩 바꾼 실험에서 전체 문서 입력과 ForeDreamer의 점수](https://momozzing.github.io/assets/images/foredreamer/table5-search-settings.png)

*Table 5 · 검색 조건을 하나씩 바꾼 실험에서 전체 문서 입력과 ForeDreamer의 점수. [원문 PDF 8쪽](https://arxiv.org/pdf/2608.20920v2#page=8)*

웹 검색 없이 질문만 주면 Qwen3.5-Flash의 FutureX 정답률은 30.77%, Prophet Arena Brier score는 0.2545였다. 검색을 켰을 때보다 두 지표가 모두 나빴다. 웹에서 가져온 근거가 도움이 됐다는 결과다. 모델이 사건 일부를 이미 알고 있었을 가능성까지 배제할 수는 없다.

![Table 6. 웹 검색을 끈 조건과 두 가지 검색 조건의 모델별 결과](https://momozzing.github.io/assets/images/foredreamer/table6-no-information.png)

*Table 6 · 웹 검색을 끈 조건과 두 가지 검색 조건의 모델별 결과. [원문 PDF 8쪽](https://arxiv.org/pdf/2608.20920v2#page=8)*

## **5. Related Work**

<span id="51-agent-memory"></span>기존 에이전트 메모리는 대화 세션을 넘어 선호, 사실, 재사용할 경험을 보관한다. ForeDreamer는 검색 후 질문별 근거를 만드는 절차도 갱신 대상으로 삼는다.

<span id="52-agent-self-evolving"></span>이전 연구에서는 실패 기록을 돌아보거나 다음 과제에 재사용할 도구와 기술을 쌓았다. 이 논문에서는 예측에 쓰는 텍스트 지침과 근거를 만드는 실행 절차가 따로 바뀐다.

<span id="53-future-prediction"></span>실시간 예측 벤치마크는 아직 결론이 나지 않은 사건을 출제하고, 사건이 해결되면 제출한 답을 채점한다. 이 논문은 두 벤치마크에서 결과가 확정된 문항을 골라 당시 검색 기준 시점을 재현했다.

## **6. Conclusion**

ForeDreamer는 문서별 근거 가공을 예측과 분리하고, 확정된 결과로 두 단계의 경험을 갱신했다. 두 웹 예측 벤치마크에서 비교군보다 좋은 평균 점수를 얻었다.

<span id="limitations"></span>평가는 공개 웹에서 사건을 예측하는 두 벤치마크에 한정된다. 대화 기록을 떠올리거나 사용자 선호를 유지하는 메모리 과제의 성능은 논문에 따로 보고되지 않았다. 갱신과 검증에 작은 질문 묶음을 같이 써서 그 묶음에 맞춰질 수 있다. 갱신에 쓰지 않은 문항으로 평가했지만, 검증 상위 다섯 설정을 테스트 세트에 적용한 후 그중 가장 높은 성능을 보고했다. 표의 점수는 검증만으로 고정한 구성 하나의 독립 테스트 결과보다 낙관적일 수 있다.

## **7. 지금 관점: 검색 근거를 어디까지 넘길까**

[ReFind 리뷰](https://momozzing.github.io/paper%20review/ReFind-Paper-review/)에서는 원본 대화를 보관하고 검색을 잘하는 것만으로도 구조화 메모리보다 점수가 높았다. ForeDreamer가 다룬 웹 검색은 자료끼리 시점과 내용이 엇갈린다. 같은 메모리 설계라도 먼저 입력이 얼마나 정돈돼 있는지 봐야 한다.

메인 에이전트가 보는 건 서브에이전트가 가공한 결과다. 서로 다른 발표 날짜나 출처의 단서가 하나의 요약으로 섞이면 답을 바꿀 증거가 사라진 이유를 찾기 어렵다. 문서별 원문과 가공 결과를 함께 남겨두면 검색에서 빠진 근거인지, 가공하다 빠진 근거인지, 예측기가 받고도 놓친 근거인지 각각 확인할 수 있다.

검색량을 고정한 채 같은 모델의 단일 호출로 근거를 정리하는 조건과 비교해보고 싶다. Full Text, RAG, 검색 없는 조건은 있지만 같은 토큰·지연 예산에서 서브에이전트의 기여만 비교한 수치는 논문에 따로 보고되지 않았다. 예측 품질과 함께 요청당 호출 수, 토큰, 응답 지연을 재면 근거를 따로 가공할 만한 요청을 고르는 데 도움이 된다.
