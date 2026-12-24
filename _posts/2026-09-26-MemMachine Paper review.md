---
date: 2026-09-26 15:00:00 +0900
title: "[paper review] MemMachine: A Ground-Truth-Preserving Memory System for Personalized AI Agents"
excerpt: "원문을 그대로 보관하고 LLM 추출을 최소화한다. 저장 구조보다 검색 쪽을 손보는 게 효과가 크다는 걸 6차원 ablation으로 보인 논문."
categories:
  - Paper review
tags:
  - Large Language Model
  - NLP
  - Agent
  - Memory
  - Paper review
toc: true
toc_sticky: true
field: agent-memory
header:
  image: /assets/images/memmachine/fig1-architecture.png
  teaser: /assets/images/memmachine/fig1-architecture.png
  image_description: "Figure 1 · MemMachine 시스템 구조"
  caption: "[원문 Figure 1 · PDF 5쪽](https://arxiv.org/pdf/2604.04853v1#page=5)"
---

[MemMachine: A Ground-Truth-Preserving Memory System for Personalized AI Agents](https://arxiv.org/pdf/2604.04853v1) · 2604.04853v1

대화 원문을 그대로 보관해도 검색 방법을 바꾸면 답변이 얼마나 달라질까? MemMachine의 여러 실험 중 저장 형식이 같을 때의 차이를 중심으로 읽었다.

MemMachine은 MemVerge, Inc.에서 만든 오픈소스 메모리 시스템이다. 2026년 4월 arXiv에 올라온 논문이다. 제목의 ground-truth-preserving은 대화 원문을 그대로 보관한다는 뜻이다. LLM으로 뭔가 뽑아내는 건 최소한으로 하고, 대신 검색 쪽을 손보는 게 더 효과가 크다고 한다.

앞에서 본 [Mem0](https://momozzing.github.io/paper%20review/Mem0-Paper-review/)는 대화에서 사실만 뽑아 남겼는데, 이 논문은 원문을 남기고 꺼내는 방법을 다듬는다. 원문을 남기는 쪽이 왜 좋은지는 뒤에서 볼 [Rate-Distortion](https://momozzing.github.io/paper%20review/Rate-Distortion-Memory-Compaction-Paper-review/)에서 다시 나온다.

## **1. Introduction**

<span id="1-원문을-보관한-채-검색을-바꿔-본다면"></span>설계 입장부터 보자.

단기 메모리, 장기 일화 메모리, 프로필 메모리 세 개를 원문 보존 구조로 묶는다. 원시 대화 에피소드를 그대로 저장하고, LLM으로 추출하는 건 최소화한다. 아예 안 쓰는 건 아니고, 프로필 메모리는 여전히 LLM으로 추출한다.

## **2. Related Work**

<span id="2-이전-메모리-시스템의-선택"></span>MemGPT, Generative Agents 같은 에이전트 메모리 연구와 Mem0, Zep, Memobase, LangMem, Mastra, MemOS 같은 기존 메모리 시스템, LoCoMo·LongMemEval·EpBench 벤치마크를 정리한다. Mem0처럼 메시지마다 LLM으로 사실을 뽑으면 비용이 들고 추출 오류가 쌓인다는 게 이 논문의 문제의식이다.

## **3. Memory Types for AI Agents**

<span id="3-사용하는-기억의-종류"></span>인지과학의 구분을 빌려 일화 메모리(무엇이 언제 있었나), 의미 메모리(사용자 선호 같은 일반화된 지식), 절차 메모리(어떻게 하나)를 나눈다. MemMachine은 일화 메모리와 의미 메모리(프로필 메모리)만 구현하고 절차 메모리는 아직 없다. 시간 정보는 따로 모듈을 두지 않고 모든 에피소드에 타임스탬프를 붙여 검색 때 거른다.

## **4. MemMachine Architecture**

<span id="4-memmachine의-저장-구조"></span><span id="41-system-overview"></span>전체 구조는 이렇다.

![Figure 1 · MemMachine 시스템 구조](https://momozzing.github.io/assets/images/memmachine/fig1-architecture.png)

*[원문 Figure 1 · PDF 5쪽](https://arxiv.org/pdf/2604.04853v1#page=5) — MemMachine 시스템 구조.*

에이전트, Python SDK, MCP 서버가 REST API·SDK로 붙는다. 일화 메모리는 working memory(단기)와 persistent memory(장기)로 나뉘고, 프로필 메모리는 semantic memory 쪽에 있다. 저장소는 PostgreSQL(pgvector), SQLite, Neo4j를 쓴다.

### 들어온 메시지를 단기와 장기 기억에 반영하기

<span id="42-data-ingestion"></span>메시지 하나(대화 턴 하나)를 Episode라는 단위로 저장한다. 보낸 쪽, 타임스탬프, 세션 ID, 사용자 정의 메타데이터가 붙는다. 원본 저장소에 넣으면서 동시에 일화 메모리와 프로필 메모리로 보내 색인한다.

<span id="43-short-term-memory"></span>논문은 단기 쪽을 STM(Short-Term Memory)이라고 부른다. STM은 최근 에피소드를 정해진 개수만큼 들고 있으면서 LLM으로 세션 요약을 만든다. 검색 없이 바로 최근 문맥을 쓸 수 있다.

<span id="44-long-term-memory"></span>장기 쪽은 LTM(Long-Term Memory)이다. STM 창을 벗어난 에피소드는 LTM으로 넘어가 문장 단위로 쪼개고, 원래 에피소드의 메타데이터와 연결해 문장마다 임베딩해서 저장한다.

<span id="45-memory-search-and-recall"></span>검색은 STM을 먼저 보고, LTM에서 문장 임베딩으로 찾은 뒤 원래 에피소드로 거슬러 올라가는 순서다. STM과 겹치는 에피소드는 빼고 시간순으로 정렬해서 돌려준다.

### 검색한 발화에 앞뒤 대화를 붙이는 이유

<span id="46-contextualization"></span>대화 메모리 검색이 어려운 이유를 이렇게 설명한다. 맥락상 중요한 에피소드가 질의와 임베딩이 꽤 다를 수 있다. 일반 RAG 문서는 청크 하나하나가 어느 정도 혼자 말이 되는데, 대화 턴은 서로 강하게 의존한다. 예를 들어 "그 식당 추천" 관련 질문에 답하려면, 추천이 들어 있는 턴 말고도 무엇을 왜 물었고 어떤 제약이 있었는지 나온 주변 턴이 필요하다.

그래서 네 단계로 검색한다.

1. 임베딩 검색으로 핵(nucleus) 에피소드를 찾는다
2. 바로 옆 에피소드를 앞 1개, 뒤 2개 가져와서 클러스터를 만든다
3. 클러스터를 cross-encoder 등으로 재랭킹한다
4. 상위 k개 클러스터를 LLM에 준다

![Figure 2 · 메모리 recall 흐름](https://momozzing.github.io/assets/images/memmachine/fig2-recall-workflow.png)

*[원문 Figure 2 · PDF 5쪽](https://arxiv.org/pdf/2604.04853v1#page=5) — 메모리 recall 흐름.*

전체 recall 흐름으로 보면 STM 검색, LTM 벡터 검색 다음에 contextualization이 들어가고, 중복 제거, 재랭킹, 시간순 정렬을 거쳐 결과를 돌려준다.

앞 1개, 뒤 2개로 비대칭인 건 대화에서 답이 질문 뒤에 오니까 뒤쪽을 더 보는 것 같다. 이웃 턴을 같이 꺼내는 장치는 뒤에서 볼 [ReFind](https://momozzing.github.io/paper%20review/ReFind-Paper-review/)에서도 다시 나온다.

### 대화에서 사용자 프로필을 따로 만드는 법

<span id="47-profile-memory-semantic-memory"></span>일화 메모리가 원시 상호작용을 그대로 두는 거라면, 프로필 메모리는 사용자 속성을 요약해서 모아둔다.

- 사용자가 스스로 밝힌 인구통계 정보
- 말한 선호와 관심사
- 행동 패턴

LLM 추출은 여기서만 쓴다. 원문은 일화 메모리에 남아 있으니까 프로필 추출이 틀려도 다시 복구할 수 있다. 앞에서 본 Mem0에서는 사실만 남기고 원문을 버렸는데, 여기서는 원문을 남긴다.

<span id="48-multi-tenancy-and-isolation"></span>프로젝트 단위(org_id/project_id)로 메모리를 나누고, 그 안에서 user_id, agent_id, session_id로 다시 격리한다.

## **5. Retrieval Agent**

<span id="5-검색-전략을-정하는-에이전트"></span>다중홉 질의를 위해서 에이전트를 따로 둔다.

### 첫 검색만으로 다음 검색어를 알 수 없는 이유

<span id="51-the-late-binding-problem"></span>논문 예시는 이렇다. Acme의 CEO(Person X)를 찾고, 그 배우자 Person Y를 찾고, Person Y의 고용주 Company Z를 찾아야 한다. 질의 시점에는 원래 질의 문자열밖에 없다. 그 임베딩은 "Acme", "CEO", "company" 같은 표면 단어 근처에 모여 있어서, 중간 엔티티를 모르면 Company Z까지 갈 방법이 없다.

논문은 이게 임베딩 모델 탓이 아니고 다중홉 사슬 자체의 구조 문제라서, 한 번의 벡터 검색으로는 풀 수 없다고 한다.

기존 방법들도 한계가 있다.

- 질의 확장(HyDE), BM25 하이브리드, 청크 재랭킹 : 단일홉 재현율은 올라가지만 질의 하나로 검색하니까 의존 사슬은 못 품
- 지식그래프 순회 : 정확히 풀긴 하는데 그래프를 미리 만드는 게 비싸고 정보 손실이 있음

반복 검색으로 이 문제를 푸는 방식은 뒤에서 볼 ReFind에서도 나온다.

### 도구와 검색 전략을 고르는 과정

<span id="52-architecture"></span>해법은 도구 트리다. `ToolSelectAgent`가 질의를 보고 셋 중 하나로 보낸다.

1. MemMachine Agent : 직접 검색
2. SplitQuery Agent : 질의를 병렬로 쪼갬(fan-out)
3. ChainOfQuery Agent : 증거를 반복해서 모음(다중홉)

![Figure 3 · Retrieval Agent 도구 트리](https://momozzing.github.io/assets/images/memmachine/fig3-retrieval-agent-tree.png)

*[원문 Figure 3 · PDF 7쪽](https://arxiv.org/pdf/2604.04853v1#page=7) — Retrieval Agent 도구 트리.*

세 전략 모두 같은 DeclarativeMemory 검색(벡터 검색 + 재랭커)을 부른다. 그래서 인덱스나 재랭커를 개선하면 세 경로에 다 반영된다고 한다.

<div class="paper-anchor"><span id="53-query-routing"></span></div>

`ToolSelectAgent`가 LLM 한 번 호출로 질의를 다중홉 의존 사슬, 여러 엔티티 단일홉, 단순 단일홉 셋 중 하나로 분류한다. 의존 사슬이 하나라도 보이면 다중홉으로 보낸다.

<span id="54-strategy-details"></span>ChainOfQuery는 검색, 충분한지 판단하고 질의 다시 쓰기, 증거 쌓기를 최대 3번 반복한다. SplitQuery는 질의를 독립된 하위 질의 2~6개로 쪼개서 동시에 검색한다.

<span id="55-multi-query-reranking"></span>마지막 재랭킹에 원래 질의만 쓰지 않고, 중간에 다시 쓴 질의와 하위 질의까지 이어 붙여서 넣는다. 중간 단계에서만 필요한 사실도 순위에서 밀리지 않게 하려는 장치다.

### 여러 단서를 잇는 질문에서 얻은 성능

<span id="56-benchmark-results"></span>다중홉 에이전트 결과다. 정확도는 LLM 판정 점수이고, 세 가지 방식을 비교한다. 메모리 없이 전체 텍스트를 LLM에 넣는 베이스라인, 기본 MemMachine 검색, Retrieval Agent다. 논문 Table 3이다. 벤치마크별로 Acc.가 정확도, Recall이 정답 근거 재현율이고, 맨 오른쪽 Baseline 열이 전체 텍스트 베이스라인이다.

![Table 3 · 벤치마크별 Retrieval Agent 결과](https://momozzing.github.io/assets/images/memmachine/table3-retrieval-agent-results.png)

*[원문 Table 3 · PDF 8쪽](https://arxiv.org/pdf/2604.04853v1#page=8) — 벤치마크별 Retrieval Agent 결과.*

HotpotQA hard 500문항(답변 모델 gpt-5-mini)에서 Retrieval Agent는 93.2%다. 기본 MemMachine 검색은 91.2%, 전체 텍스트 베이스라인은 93.0%였다.

WikiMultiHop에서 질문들의 문맥을 한 저장소에 무작위로 섞어 넣은 조건에서는 Retrieval Agent가 92.6%, 기본 MemMachine이 87.4%다. 전체 텍스트 베이스라인은 96.7%로 더 높다. Table 3에서 전체 이력이 유리한 조건도 있지만 MRCR은 전체 입력 32.3%에 메모리 사용 79.6%와 81.4%, EpBench의 GPT-4o-mini는 50.1%에 71.4%와 73.3%다. 문맥이 들어간다는 사실만으로 어느 쪽이 이길지 알기 어렵다.

### 추가 토큰을 들여 에이전트를 쓸 만한 경우

<span id="57-token-cost-analysis"></span>라우팅과 전략 실행에 LLM 호출이 더 들어간다. 바로 기본 검색으로 가는 질의는 라우팅 호출 비용만 들고, ChainOfQuery는 반복 3번 제한이 있어서 비용에 상한이 있다고 한다.

<span id="58-when-to-use-agent-mode"></span>다중홉이나 여러 엔티티를 묻는 질의, 지연보다 정확도가 중요한 경우에 쓰라고 한다. 단일홉 조회 위주이거나 지연·토큰 예산이 빡빡하면 필요 없다.

<span id="59-openclaw-integration"></span>Retrieval Agent를 오픈소스 에이전트 프레임워크 OpenClaw의 플러그인으로도 제공한다.

## **6. LLM Integration and Model Impact**

<span id="6-모델에-문맥을-전달하는-방식"></span>LLM은 STM 요약, 프로필 추출, agent 모드 추론 세 군데에만 쓰고, 메시지마다 사실을 뽑거나 중복을 정리하는 데는 안 쓴다고 한다. 답변 모델에 따른 점수 차이, 토큰 비용, 대화가 컨텍스트 창에 다 들어가는 경우에도 메모리가 필요한지를 같이 다룬다.

## **7. Experimental Setup**

<span id="7-평가-데이터와-비교-조건"></span>벤치마크(LoCoMo, LongMemEval_S. HotpotQA·WikiMultiHop·EpBench는 5.6의 Retrieval Agent 실험에서 따로 쓴다), 평가 지표, 실험 환경, 비교 시스템을 정리한다. 비교 시스템 중 Mem0는 직접 다시 돌렸고, Zep, Memobase 등은 발표된 수치를 가져왔다.

## **8. Results and Analysis**

### LoCoMo에서 기존 시스템과 비교한 성적

<span id="8-검색-설정과-답변-품질"></span><span id="81-locomo-benchmark-results"></span>LoCoMo 점수는 judge LLM(gpt-4o-mini)이 답을 정답과 비교해 0/1로 매긴 점수의 평균이다. 논문 Table 10이다. 왼쪽 두 열이 답변 모델(Eval-LLM)과 모드이고, Overall 열이 전체 점수다.

![Table 10 · 답변 모델·모드별 LoCoMo 점수](https://momozzing.github.io/assets/images/memmachine/table10-locomo-by-mode.png)

*[원문 Table 10 · PDF 12쪽](https://arxiv.org/pdf/2604.04853v1#page=12) — 답변 모델·모드별 LoCoMo 점수.*

abstract에 나온 0.9169는 제일 좋은 조합(gpt-4.1-mini, agent 모드) 점수다.

<span id="82-comparative-analysis"></span>다른 시스템과는 gpt-4o-mini, memory 모드로 비교한다. 발표된 베이스라인들이 gpt-4o-mini 기준이라서다. 논문 Table 11이다. 맨 위 MemMachine 행과 바로 아래 차순위 Memobase 행을 보면 된다.

![Table 11 · LoCoMo 시스템 비교](https://momozzing.github.io/assets/images/memmachine/table11-locomo-comparison.png)

*[원문 Table 11 · PDF 12쪽](https://arxiv.org/pdf/2604.04853v1#page=12) — LoCoMo 시스템 비교.*

논문은 차순위 시스템(Memobase)보다 전체 점수가 +9.7점(0~1 점수를 100점으로 환산) 높다고 쓴다. 표의 두 값으로 계산하면 0.8747 − 0.7578은 0.1169로 약 11.7점이다. 본문의 9.7점과 달라 여기서는 표의 원점수를 기준으로 읽는다.

Temporal과 Open-domain에서 진다. Temporal은 Memobase가 0.8505, Open-domain은 Memobase가 0.7717로 더 높다(MemMachine 0.7083). 논문은 타임스탬프를 고려한 검색으로 개선할 수 있다고 본다. 그리고 gpt-4.1-mini agent 모드에서는 Temporal이 0.9159까지 올라가서, 시간 추론은 답변 모델 능력에 많이 좌우된다고 한다.

### 입력 토큰과 응답 시간은 얼마나 줄었을까

<span id="83-efficiency-analysis"></span>효율도 같이 보고한다.

- 입력 토큰 : Mem0 대비 약 80% 절감 (LoCoMo, memory 모드, 4.20M vs 19.21M)
- 메모리 추가 속도 : MemMachine 이전 버전 대비 약 75% 빨라짐
- 검색 속도 : 최대 75% 빨라짐 (비교 기준은 안 적혀 있음)

추가 속도는 다른 시스템이 아니라 자기 이전 버전과 비교한 수치다. 검색 속도는 무엇과 비교했는지 논문에 안 나온다.

입력 토큰 수치는 논문 Table 8이다. 답변 모델은 gpt-4.1-mini이고, 맨 위 MemMachine memory 행과 맨 아래 Mem0 행의 Input Tokens 열을 보면 된다.

![Table 8 · LoCoMo 토큰 사용량 비교](https://momozzing.github.io/assets/images/memmachine/table8-token-usage.png)

*[원문 Table 8 · PDF 10쪽](https://arxiv.org/pdf/2604.04853v1#page=10) — LoCoMo 토큰 사용량 비교.*

표대로 계산하면 4.20M / 19.21M로 약 78% 절감이다.

### LongMemEval에서 검색 설정을 하나씩 바꾼 결과

<span id="84-longmemevals-ablation-study"></span>LongMemEval_S는 앞에서 본 [LongMemEval](https://momozzing.github.io/paper%20review/LongMemEval-Paper-review/)에서 질문마다 약 115k 토큰짜리 대화 이력을 붙인 버전이다. 500문항 전체에서 설정을 하나씩 바꿔가며 쟀고, 최고 점수는 93.0%다.

설정 조합별 점수는 논문 Table 12다. C5~C17이 설정 ID이고, 맨 오른쪽 LLM Score 열이 500문항 점수다.

![Table 12 · LongMemEval_S 설정별 점수](https://momozzing.github.io/assets/images/memmachine/table12-longmemeval-configs.png)

*[원문 Table 12 · PDF 13쪽](https://arxiv.org/pdf/2604.04853v1#page=13) — LongMemEval&#95;S 설정별 점수.*

아래는 논문 Table 13이다. 한 가지만 다른 설정 두 개(Comparison 열의 설정 ID)를 비교한 점수 차이(%p)이고, 단계 구분(Retrieval-stage, Ingestion-stage, Model selection)은 논문 분류를 따랐다.

![Table 13 · LongMemEval_S 최적화별 기여](https://momozzing.github.io/assets/images/memmachine/table13-longmemeval-ablation.png)

*[원문 Table 13 · PDF 13쪽](https://arxiv.org/pdf/2604.04853v1#page=13) — LongMemEval&#95;S 최적화별 기여.*

### 모델과 프롬프트를 함께 비교해야 하는 이유

검색 쪽 항목 하나하나가 저장 쪽(문장 청킹 +0.8%p)보다 크다.

다만 CoT 제거는 답변 LLM에 주는 프롬프트를 바꾼 거라 검색보다는 답변 생성 단계에 가까워 보인다. 검색 프롬프트(논문이 차례로 다듬은 세 버전)도 논문 설명을 보면 CoT 없이 간결하게 지시하는 프롬프트라서 답변 쪽과 섞여 있는 것 같다. 이 둘을 빼도 검색 깊이와 포맷팅이 청킹보다 크긴 하다.

그래서 논문은 메모리 시스템에서는 어떻게 저장하느냐보다 어떻게 꺼내느냐가 더 중요하다고 한다. 단, 저장할 때 원문을 보존한다는 전제에서다. 그리고 사실 추출이나 지식그래프 구축처럼 저장 단계에 LLM을 많이 쓰는 시스템은 엉뚱한 단계를 최적화하고 있을 수도 있다고 한다. 앞에서 본 Mem0(사실 추출), Zep(그래프), A-MEM(링크와 메모 진화)이 다 저장 단계에 LLM을 많이 쓴다.

작은 모델이 이긴다는 결과도 있다. 답변 LLM으로 GPT-5-mini가 GPT-5보다 +2.6%p 높았다(0.896 → 0.922). 최적화된 프롬프트와 같이 썼을 때 그렇고, 토큰 비용도 더 싸다.

이유는 모델과 프롬프트를 같이 맞춰야 해서라고 본다. 최종 프롬프트는 chain-of-thought 없이 간결하게 지시하는 형태라 GPT-5-mini와 잘 맞았다고 한다. 반대로 GPT-5는 자체 추론이 있어서, 명시적인 추론 지시를 주면 서로 부딪힐 수 있다고 한다.

## **9. Discussion**

<div class="paper-anchor"><span id="9-결과가-달라지는-조건"></span><span id="91-retrieval-stage-dominates-accuracy"></span></div>

8.4의 ablation을 다시 정리한다. 검색 쪽 개선을 다 합한 효과가 저장 쪽(문장 청킹)보다 훨씬 크다고 한다.

### 모델과 사용자에 맞춰 조정할 부분

<span id="92-modelprompt-co-optimization"></span>모델을 바꿀 때 프롬프트를 그대로 가져다 쓰지 말고, 답변 모델이 바뀌면 프롬프트를 다시 평가해야 한다고 한다.

<span id="93-the-role-of-personalization"></span>일화 메모리는 무슨 일이 있었는지, 프로필 메모리는 사용자가 어떤 사람인지를 맡아서 세션이 바뀌어도 개인화를 이어간다고 한다.

<span id="94-summary-vs-full-context-vs-compressed-observations"></span>전체 문맥을 넣으면 길어질수록 모델이 놓치고, 요약만 쓰면 세부 사실과 시점이 빠진다. Mastra의 압축 관찰 로그는 그 중간이라고 본다.

<span id="95-single-agent-vs-multi-agent-memory"></span>여러 에이전트가 메모리를 공유하면 같은 정보를 다시 모으지 않아도 되고, 에이전트 사이에 넘길 때 문맥을 잃지 않는다고 한다.

<span id="96-privacy-and-data-sovereignty"></span>임베딩 모델과 LLM을 로컬에서 돌리면 데이터가 밖으로 나가지 않는다. 자체 호스팅이라 로컬 모델과 외부 API를 코드 수정 없이 바꿔 쓸 수 있다고 한다.

### 비교 실험에서 확인하기 어려운 부분

<span id="97-limitations-and-threats-to-validity"></span>논문이 밝힌 한계다. 점수는 답변 모델, 프롬프트 템플릿, 제공자 쪽 모델 업데이트에 따라 달라진다. 시스템 간 비교는 직접 다시 돌린 결과와 발표된 수치를 섞은 거다. ablation은 차원을 하나씩 따로 바꾼 거라 차원끼리 상호작용은 안 봤고, 일부 설정은 일부 문항으로 먼저 돌린 다음 500문항으로 늘렸다. 그래서 일반적인 성능 보장보다는 평가한 설정 안에서의 근거로 봐달라고 한다.

<span id="98-architectural-design-tensions"></span>논문 Table 16은 여러 메모리 시스템을 설계 속성별로 비교한다. Ground truth preserved 행과 LLM calls per message 행을 보면 된다.

![Table 16 · 메모리 시스템 설계 속성 비교](https://momozzing.github.io/assets/images/memmachine/table16-design-space.png)

*[원문 Table 16 · PDF 16쪽](https://arxiv.org/pdf/2604.04853v1#page=16) — 메모리 시스템 설계 속성 비교.*

Ground truth preserved 행에서 Mem0이 Partial인 건 논문 Table 16의 평가다. 위에서 Mem0이 원문을 버린다고 한 것과는 기준이 다르다. 메시지당 LLM 호출이 Low라는 게 다른 검색형 시스템과 다른 점이다.

앞에서 본 [Anatomy 리뷰](https://momozzing.github.io/paper%20review/Anatomy-of-Agentic-Memory-Paper-review/)에서는 A-Mem 구축에 15시간, Nemori 형식 오류 30%가 나왔는데, 둘 다 쓰기 단계 LLM 호출에서 생긴 문제였다. 호출이 적으면 이런 위험도 줄어든다.

### 기억을 붙여도 이득이 적은 과제

<span id="99-when-memory-helps-and-when-it-doesnt"></span>논문이 이걸 절을 따로 두고 적었다.

도움이 되는 경우

- 다중 세션 상호작용 (고객 지원, 의료, 교육)
- 개인화가 중요한 애플리케이션 (콘텐츠 추천, 개인 비서)
- 상태를 계속 들고 가야 하는 워크플로 (프로젝트 관리, CRM)
- 상호작용 이력이 필요한 컴플라이언스·감사

필요 없거나 오히려 손해인 경우

- 단일 턴, 무상태 질의 (검색, 번역, 단순 QA)
- 양은 많고 개인화는 적은 작업 (배치 처리, 데이터 추출)
- 개인정보 제약 때문에 상호작용 이력을 저장하면 안 되는 경우

## **10. Future Work**

<span id="10-추가로-시험할-항목"></span>절차 메모리, 시간 추론 강화, LongMemEval_M(질문당 약 1.5M 토큰) 평가, 질의에 따라 `k`를 정하는 방법, 오래된 메모리 정리, 멀티모달 메모리를 앞으로 할 일로 든다.

## **11. Conclusion**

<span id="11-저장과-검색의-역할"></span>원문 보존, 비용 효율, 개인화를 우선으로 둔 오픈소스 메모리 시스템이다. 단기·장기 일화 메모리 2계층에 프로필 메모리를 더해서, LLM 추출 방식에서 생기는 비용과 오류 누적 없이 과거 경험을 저장하고 꺼내 쓰게 했다고 한다.

LongMemEval_S ablation에서는 검색 단계 최적화가 저장 단계 변경보다 효과가 컸고, 프롬프트를 맞춘 작은 모델(GPT-5-mini)이 큰 모델(GPT-5)보다 나았다. 저장 구조는 단순하게 두고 검색 깊이, 포맷, 프롬프트를 조정하는 것만으로 점수를 많이 올린 논문이다.

## **12. 지금 관점: 저장 구조를 그대로 두고 해볼 만한 것**

<span id="12-저장-구조를-그대로-둔-채-바꿔-볼-것"></span>저장 구조를 바꾸기 전에 검색 개수를 실험해 볼 만하다. k를 20에서 30으로 올렸을 때의 +4.2%p와 GPT-5에서 50개로 늘렸을 때의 0.890은 초기 설정 C6~C8의 결과다. 최종 설정에서는 GPT-5도 k가 50일 때 0.914로 오른다. 검색 개수와 나머지 설정을 함께 기록해야 차이를 재현할 수 있다.

이웃 턴을 같이 꺼내는 것도 대화 데이터에서는 해볼 만하다. 대화는 턴 하나만으로는 말이 안 되는 경우가 많다. 모델을 바꿀 때 프롬프트도 다시 봐야 한다. CoT 제거 +1.6%p, GPT-5-mini가 GPT-5보다 +2.6%p였다.

추출·그래프를 쓰는 무거운 메모리 시스템을 들이기 전에 이런 것부터 해보는 게 순서일 것 같다.

그런데 5.6절에서 본 Retrieval Agent 실험(논문 Table 3)을 보면 LoCoMo에서도 gpt-5-mini 기준으로 전체 텍스트 91.7%, MemMachine 90.5%다. abstract의 0.9169(gpt-4.1-mini, agent 모드)와는 답변 모델과 설정이 다른 실험이다. 메모리를 쓰는 이유가 정확도보다는 토큰과 지연 쪽일 수 있다.

다음은 [LongMemEval-V2](https://momozzing.github.io/paper%20review/LongMemEval-V2-Paper-review/)다. V1이 사용자 이력을 물었다면 V2는 웹 에이전트가 환경에서 쌓은 경험을 묻는다.
