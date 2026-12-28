---
date: 2026-12-28 10:00:00 +0900
title: "LangChain의 역사 — Python 0.0.1에서 1.7.1까지"
excerpt: "처음 공개된 다섯 체인에서 LCEL과 패키지 분리, 에이전트 중심의 1.x까지 주요 기능의 등장과 이동, 지원 중단을 따라간다."
categories: [Tech Briefing]
tags: [LangChain, LangGraph, Python]
toc: false
---

<style>
.page__content table { display: table; table-layout: fixed; width: 100%; font-size: .9em; }
.page__content :is(th,td) { vertical-align: top; padding: .55em; word-break: keep-all; overflow-wrap: anywhere; }
.page__content :is(td,th):first-child { width: 29%; }
.page__content :is(td,p,li) code { white-space: normal; overflow-wrap: anywhere; }
@media(max-width: 480px){.page__content :is(th,td){padding: .4em; font-size: 14px;}}
</style>

LangChain의 첫 Python 배포판은 2022년 10월 25일에 나온 [0.0.1](https://pypi.org/project/langchain/0.0.1/)이다. 이미 모델에게 후속 질문을 만들게 하고 검색 결과를 다시 읽히는 체인이 있었다. 2024년 1월에 0.1.0이 나왔을 때는 검색기와 대화 메모리, 도구를 고르는 에이전트에 이어 이들을 조합하는 공통 규약까지 갖춰져 있었다.

이 역사를 읽는 한 가지 방법은 **개발자가 직접 조립하는 단위**를 따라가는 것이다. 처음에는 용도에 맞는 체인을 골랐다. 이후에는 입력과 출력이 맞는 부품을 연결했고, 이제는 도구를 반복해서 쓰는 에이전트의 각 단계에 정책을 붙인다.

## 전체 연표

| Python 버전 | 달라진 개발 방식 |
|---|---|
| [0.0.1](https://pypi.org/project/langchain/0.0.1/) · 2022 | 프롬프트와 모델 호출을 체인으로 묶었다. |
| [0.0.50](https://pypi.org/project/langchain/0.0.50/) → [0.0.350](https://pypi.org/project/langchain/0.0.350/) | 검색·메모리·에이전트가 늘고 공통 실행 규약과 패키지 분리가 시작됐다. |
| [0.1](https://pypi.org/project/langchain/0.1.0/) → [0.3](https://pypi.org/project/langchain/0.3.0/) · 2024 | 호출 규약, 통합 패키지 설치 방식, 데이터 검증 기준이 차례로 바뀌었다. |
| [1.0](https://pypi.org/project/langchain/1.0.0/) · 2025 | 에이전트 중심으로 공개 API를 좁히고 기존 체인을 분리했다. |
| [1.1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0) → [1.7.1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.1) | 모델 선택, 도구 연결, 오류 처리와 스트리밍 정책이 세분화됐다. |

[PyPI 배포 이력](https://pypi.org/project/langchain/#history)의 파일 업로드 날짜는 UTC 기준이다. 2026년 12월 28일 한국 시간에 확인한 최신 정식판은 [1.7.1](https://pypi.org/project/langchain/1.7.1/)이다. 초기 기능은 배포본에서 존재를 확인한 시점으로 표시했다. 사용 중단 예고(deprecated)가 붙은 뒤에도 다음 배포판에 구현이 남아 있는 경우가 있다.

## 2022년 10월 · 0.0.1의 다섯 체인

[최초 배포본](https://pypi.org/project/langchain/0.0.1/#files)의 `langchain/__init__.py`에는 공개 이름이 여덟 개다. `Prompt`, 모델 연동 두 가지인 `OpenAI`와 `Cohere`, 그리고 다음 다섯 체인이다.

| 체인 | 묶어 둔 작업 |
|---|---|
| LLMChain | 입력 변수를 프롬프트에 채우고 모델을 호출한다. |
| LLMMathChain | 수학 문제를 모델이 작성한 계산 절차로 푼다. |
| PythonChain | 파이썬 코드를 실행한다. |
| SerpAPIChain | 검색 API를 호출한다. |
| SelfAskWithSearchChain | 후속 질문을 추출하고 검색 결과를 다시 모델에 제공한다. |

당시 `LLMChain(llm=…, prompt=…).predict(...)`는 템플릿의 변수 이름을 인자로 받았다. 검색을 반복해야 한다면 `SelfAskWithSearchChain`이 질문과 답변을 구분하고 다음 검색을 실행했다. 이때는 검색 순서와 결과를 읽는 규칙이 개별 체인 안에 있었다. 다른 도구를 같은 방식으로 쓰려면 도구를 고르는 로직을 따로 분리할 필요가 있었다.

## 2022년 말~2023년 상반기 · 0.0.x에서 검색과 행동이 분리되다

[0.0.50](https://pypi.org/project/langchain/0.0.50/#files)(2022년 12월 28일)에서는 한 번의 질의응답을 넘어서는 세 가지 사용법을 확인할 수 있다.

- **대화**에서 `ConversationChain`은 이전 대화를 다음 프롬프트에 포함했다. `ConversationBufferMemory`는 대화를 누적했고 `ConversationBufferWindowMemory`는 최근 일부만 남겼다. 개발자는 매 요청마다 대화 문자열을 다시 조립하는 대신 보관 방식을 골랐다.
- **문서 검색**에서 `VectorDBQA`는 질문과 가까운 문서를 벡터 저장소에서 찾아 답변 생성에 넘겼다. 이 배포본에는 `FAISS` 연동도 있었다.
- **도구 선택**에서 `ReActDocstoreAgent`는 다음 행동을 정하고 `AgentExecutor`는 도구를 실행해 관찰 결과를 돌려줬다. 실행기는 행동과 관찰을 반복하다가 에이전트가 답을 확정하면 멈췄다.

[0.0.200](https://pypi.org/project/langchain/0.0.200/#files)(2023년 6월 14일)의 `RetrievalQA`는 검색기인 `retriever`를 받았다. `VectorDBQA`가 벡터 저장소를 직접 다루던 자리에 ‘질문을 받아 문서를 돌려주는 객체’가 들어갔다. 저장소를 바꾸거나 여러 검색 결과를 합칠 때 답변 생성 부분을 유지할 수 있게 된 이유다. 이 버전에는 역할별 메시지를 받는 `ChatOpenAI`도 있었다.

## 2023년 하반기 · LCEL이 클래스마다 달랐던 호출 방식을 묶다

2023년 8월 1일 [LangChain Expression Language 발표](https://blog.langchain.com/langchain-expression-language/)는 체인을 조립하는 문법을 소개했다. 8월 2일 [0.0.250](https://pypi.org/project/langchain/0.0.250/#files)의 `langchain/schema/runnable.py`에는 이미 `Runnable`, `RunnableSequence`와 파이프 연산자가 있다.

기존에는 `LLMChain`의 생성자에 프롬프트와 모델을 넣었다. LCEL에서는 `prompt | model | parser`처럼 이전 단계의 출력을 다음 단계의 입력으로 연결한다. 이 조합도 하나의 Runnable이다. 단건은 `invoke`, 여러 입력은 `batch`, 점진적 출력은 `stream`이라는 공통 이름으로 호출한다. 중간 단계가 전체 결과를 기다린다면 그 지점에서는 스트리밍도 기다려야 한다.

공통 실행 규약이 생기면 모델 제공자도 같은 인터페이스를 구현해 독립적으로 배포할 수 있다. 다음 날짜를 보면 패키지 분리가 0.1 이전부터 진행됐음을 알 수 있다.

| 첫 배포 기록 | 분리된 책임 |
|---|---|
| [2023-11-20](https://pypi.org/project/langchain-core/0.0.1/) | `langchain-core`에 Runnable과 메시지 등 공통 인터페이스를 둔다. |
| [2023-12-11](https://pypi.org/project/langchain-community/0.0.1/) | `langchain-community`에서 여러 외부 시스템과의 통합을 배포한다. 시험판은 이보다 앞선다. |
| [2024-01-05](https://pypi.org/project/langchain-openai/0.0.1/) | 공급사 전용 `langchain-openai`의 0.0.1은 철회됐다. 다음 날 [0.0.2](https://pypi.org/project/langchain-openai/0.0.2/)가 올라왔다. |

[0.0.350의 설치 정보](https://pypi.org/pypi/langchain/0.0.350/json)에는 이미 core와 community가 필수 의존성으로 들어 있다. 패키지를 나눠 배포한 뒤에도 한동안은 본체를 설치하면 둘 다 따라왔다.

## 2024년 1~4월 · 0.1에서 표준이 된 Runnable

[0.1.0](https://pypi.org/project/langchain/0.1.0/)(1월 6일)은 기존 체인과 새 조합 방식을 함께 제공했다. 모델과 체인을 공통으로 호출할 때 `invoke`를 쓰고, 개별 기능의 생성자는 목적에 따라 고르는 방향이 뚜렷해졌다. 범용 초기화 함수 `initialize_agent`에는 0.1.0부터 사용 중단 예고가 붙었다. 이때도 도구 실행을 담당하는 `AgentExecutor`는 남았다.

[0.1.17](https://pypi.org/project/langchain/0.1.17/#files)(4월 30일)은 전환을 더 분명하게 보여 준다. `LLMChain`은 Runnable 조합으로, `RetrievalQA`는 `create_retrieval_chain`으로 이전하도록 표시됐다. 두 클래스의 당시 소스에는 0.3.0에 제거할 예정이라고 적혀 있었다. 그런데 [0.3.27 배포본](https://pypi.org/project/langchain/0.3.27/#files)에도 둘 다 있다. **제거 예정일과 실제 제공 여부는 따로 확인해야 한다.**

## 2024년 5~8월 · 0.2에서 설치와 대화 관리가 달라지다

[0.1.0](https://pypi.org/pypi/langchain/0.1.0/json)과 [0.2.0](https://pypi.org/pypi/langchain/0.2.0/json)(5월 17일)의 필수 의존성을 비교하면 `langchain-community`가 빠졌다. 이제 깨끗한 환경에서 본체만 설치한 뒤 예전 통합을 불러오면 모듈을 찾지 못할 수 있었다. 가령 OpenAI 모델은 전용 패키지를 설치하고 `from langchain_openai import ChatOpenAI`로 가져오는 방식이다.

[0.2.7](https://pypi.org/project/langchain/0.2.7/#files)에서는 `ConversationChain`에 사용 중단 예고가 붙었다. 대안인 `RunnableWithMessageHistory`는 기존 Runnable 바깥에서 세션에 맞는 메시지 기록을 가져온다. 같은 처리 흐름을 여러 대화에 재사용하면서도 대화별 기록을 분리할 수 있다.

## 2024년 9월 · 0.3의 Pydantic 전환과 메모리 개편

[0.3.0](https://pypi.org/pypi/langchain/0.3.0/json)(9월 13일)의 최소 Python은 3.9, Pydantic 요구 범위는 2.7.4 이상 3 미만이다. 0.2의 의존성 범위에 포함됐던 Pydantic 1.x가 빠졌다. 사용자 정의 도구의 입력 스키마와 검증기를 직접 작성하던 개발자는 모델과 도구가 같은 세대의 자료형을 쓰는지 확인해야 했다.

[0.3.1](https://pypi.org/project/langchain/0.3.1/#files)에서는 `ConversationBufferMemory` 등 기존 메모리 클래스에 사용 중단 예고가 붙었다. 대화 문자열만 보관하면 도구 호출과 그 결과의 연결, 실행 중단 위치까지 복구하기 어렵다. 지금은 단순한 대화 기록을 감싸는 방식과 [그래프 상태를 체크포인트로 저장하는 방식](https://docs.langchain.com/oss/python/langchain/short-term-memory)을 목적에 맞게 선택할 수 있다.

## 2025년 10월 · 1.0에서 에이전트가 본체의 중심이 되다

[1.0.0](https://pypi.org/project/langchain/1.0.0/)은 10월 17일 배포됐고 [공식 발표](https://blog.langchain.com/langchain-langgraph-1dot0/)는 22일이었다. [이전 가이드](https://docs.langchain.com/oss/python/migrate/langchain-v1)에 따르면 체인·검색기·인덱스 등은 `langchain-classic`으로 옮겨졌다. `langchain.chains` 경로는 본체에서 사라졌지만 [classic 배포본](https://pypi.org/project/langchain-classic/1.1.0/#files)에는 `LLMChain`과 `AgentExecutor`의 구현이 남아 있다.

새 표준 진입점은 `langchain.agents.create_agent`다. [LangGraph의 사전 구성 에이전트](/tech%20briefing/langgraph-v1/)를 쓰던 코드는 `prompt`를 `system_prompt`로 바꾸고 모델 전후 훅을 미들웨어로 옮긴다. `before_model`은 모델에 보낼 상태를 조정하고 `wrap_tool_call`은 도구 실행을 감싼다. 기존 도구 호출 루프를 직접 복제하지 않고도 특정 단계의 정책만 바꿀 수 있다.

[1.0의 콘텐츠 블록](https://docs.langchain.com/oss/python/releases/langchain-v1)은 공급사마다 다른 텍스트·추론·도구 호출을 `message.content_blocks`로 읽게 했다. 구조화 출력에서는 프롬프트만으로 형식을 유도하던 전략을 제거하고 공급사 기능인 `ProviderStrategy`와 도구 호출을 이용하는 `ToolStrategy`를 구분했다.

## 2025년 말~2026년 · 1.1에서 1.7.1까지

[공식 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)을 보면 초반에는 모델이 무엇을 지원하는지 식별하는 기능이 늘었다. 이후에는 도구 수와 실행 경로가 늘면서 어떤 도구를 보여 줄지, 실패한 호출을 다시 시도할지 정하는 기능이 추가됐다.

| 배포판 | 모델과 도구를 연결하는 방식 |
|---|---|
| [1.1.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0) · 2025-11 | 모델 프로필을 참조해 네이티브 구조화 출력 지원 여부를 판단한다. `SystemMessage`를 시스템 지시로 받을 수 있고 `ModelRetryMiddleware`가 추가됐다. |
| [1.2.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.0) · 12월 | `ProviderStrategy(strict=True)`로 지원 모델에 엄격한 스키마 준수를 요청한다. 코어의 `BaseTool.extras`로 공급사별 옵션을 전달한다. |
| [1.3.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.0) · 2026-05 | 에이전트에 `stream_events` v3가 추가됐다. [1.3.7](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.7)은 공급사 도구 검색을, [1.3.14](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.14)는 `ToolErrorMiddleware`를 추가하고 재시도 대상 예외를 좁혔다. |
| [1.4.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.0) · 9월 | 별도 어댑터로 연결하던 MCP를 `langchain.mcp`에서도 지원했다. [1.4.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.6)은 호출별 승인을 선택할 수 있게 했다. 기본은 묶음 승인이다. [1.4.9](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.9)는 모델의 응답 거부를 처리하는 미들웨어를 추가했다. |

[1.3.14](https://pypi.org/project/langchain/1.3.14/)는 7월 16일, [1.4.9](https://pypi.org/pypi/langchain/1.4.9/json)는 11월 4일에 올라왔다. 후자는 한국 시간으로 11월 5일이다.

| 배포판 | 실행 정책과 호환성 |
|---|---|
| [1.5.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.0) · 11월 | Python 3.10 지원 종료. 베타 `ModelRouterMiddleware`와 `AutoModeMiddleware`가 모델 선택과 위험한 도구 호출 차단을 맡았다. |
| [1.6.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0) · 12월 | `ToolSearchMiddleware` 베타로 필요한 도구를 검색해 전달한다. `fallback_on`과 맞지 않는 예외는 대체 모델을 거치지 않고 전파한다. |
| [1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0) · 12월 15일 | 기존 `PIIMiddleware`에서 출력 검사를 켜면 답변을 가린 뒤 상태와 스트림에 한 메시지로 전달한다. 에이전트 v3 이벤트 훅은 사용 중단 예고 대상이 됐다. |
| [1.7.1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.1) · 12월 21일 | 새로 추가하거나 수정한 사용자 메시지 검사, IPv6 탐지와 모델 노드 추적 정책을 고쳤다. Python 3.15 지원도 추가했다. |

[1.7.1의 의존성](https://pypi.org/pypi/langchain/1.7.1/json)은 `langchain-core` 1.9.4 이상 2 미만, `langgraph` 1.3.2 이상 1.4 미만이다. 세 패키지가 같은 번호로 움직이지 않으므로 각각의 설치 범위를 확인해야 한다.

## 예전 기능은 지금 어디에 있을까?

[0.3 계열 마지막 시기의 소스](https://pypi.org/project/langchain/0.3.27/#files), [1.x 이전 가이드](https://docs.langchain.com/oss/python/migrate/langchain-v1), [classic 패키지](https://pypi.org/project/langchain-classic/1.1.0/)를 함께 보면 다음과 같다.

| 예전 기능 | 변경 시점과 상태 | 현재 대안 또는 소속 |
|---|---|---|
| LLMChain | 0.1.17 사용 중단 예고 | Runnable 조합. 기존 구현은 classic |
| RetrievalQA | 0.1.17 사용 중단 예고 | classic의 `create_retrieval_chain` |
| ConversationChain | 0.2.7 사용 중단 예고 | `RunnableWithMessageHistory` |
| ConversationBufferMemory | 0.3.1 사용 중단 예고 | 에이전트 상태와 체크포인터. 기존 구현은 classic |
| AgentExecutor | 1.0 본체에서 분리 | `langchain_classic.agents`에 남음. 새 에이전트는 `create_agent` |
| Runnable | 0.0.x에 등장해 계속 지원 | `langchain_core.runnables` |
| 프롬프트 기반 구조화 출력 전략 | 1.0 에이전트에서 제거 | `ToolStrategy` 또는 `ProviderStrategy` |
| v3 이벤트 훅 | 1.7 사용 중단 예고 | [사용자 정의 스트림](https://docs.langchain.com/oss/python/migrate/event-streaming)으로 이전 |
