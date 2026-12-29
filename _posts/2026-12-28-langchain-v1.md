---
date: 2026-12-28 10:00:00 +0900
title: "LangChain 0.0.1에서 1.7.1까지 — 체인과 미들웨어의 변화를 실습으로 읽기"
excerpt: "LLMChain과 LCEL의 반환값을 비교하고, 도구 한 번에 모델 훅이 두 번 실행되는 이유와 재시도·요약·승인 정책의 차이를 로그로 확인한다."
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
.page__content pre { max-width:100%; white-space:pre-wrap; overflow-wrap:anywhere; word-break:normal; line-height:1.55; }
.page__content pre code { white-space:inherit; overflow-wrap:inherit; }
.page__content div.highlighter-rouge { max-width:100%; }
.page__content h3 { scroll-margin-top:5rem; }
</style>

도구를 한 번 썼다면 모델도 한 번만 호출됐을까? 첫 응답으로 도구를 고르고 두 번째 응답으로 결과를 설명하는 에이전트라면 모델은 두 번 일한다. 여기에 재시도까지 끼면 모델을 부른 횟수와 로그에 찍힌 횟수가 달라질 수 있다. 이 글에서는 초기 체인부터 그 차이를 관찰할 수 있는 미들웨어까지 직접 실행해 본다.

**읽는 순서**　[실행 환경](#setup) · [체인과 LCEL](#compose) · [모델 입력과 상태](#input) · [여섯 훅](#hooks) · [요약과 재시도](#retry) · [승인과 모델 선택](#policy) · [스트리밍](#events)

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

[PyPI 배포 이력](https://pypi.org/project/langchain/#history)의 파일 업로드 날짜는 UTC 기준이다. 2026년 12월 29일 한국 시간에 확인한 최신 정식판은 [1.7.1](https://pypi.org/project/langchain/1.7.1/)이다. 초기 기능은 배포본에서 존재를 확인한 시점으로 표시했다. 사용 중단 예고(deprecated)가 붙은 뒤에도 다음 배포판에 구현이 남아 있는 경우가 있다.

## 실습 환경
{: #setup}

Python 3.13.14와 Bash에서 확인했다. 빈 폴더에서 아래 명령을 한 번 실행한다. 설치할 때만 인터넷이 필요하다. 각 코드 블록을 표시한 파일명으로 같은 폴더에 저장한다. 파일 위에 표시한 환경의 파이썬으로 실행한다. 예를 들어 `prior/bin/python compose.py`, `new/bin/python loop.py`다. 실습은 로컬 대역을 쓰므로 API 키와 모델 이용료가 필요 없다.

```bash
python3.13 -m venv prior
prior/bin/python -m pip install langchain==0.3.27 langchain-core==0.3.86 langgraph==0.6.11 langgraph-prebuilt==0.6.5 langgraph-checkpoint==3.0.1 langgraph-sdk==0.2.15
python3.13 -m venv old
old/bin/python -m pip install langchain==1.0.0 langchain-core==1.9.7 langgraph==1.0.0 langgraph-prebuilt==1.0.13 langgraph-checkpoint==2.1.2 langgraph-sdk==0.2.15
python3.13 -m venv new
new/bin/python -m pip install langchain==1.7.1 langchain-core==1.9.7 langgraph==1.3.6 langgraph-prebuilt==1.2.0 langgraph-checkpoint==4.4.2 langgraph-sdk==0.4.17
```

`prior`는 1.0 직전 세대, `old`와 `new`는 두 본체의 1.0.0과 최신판이다. 뒤의 두 환경은 코어 버전을 맞췄다. 당시의 전체 의존성을 복원한 실험은 아니다. **파일명이 있는 Python 블록은 실행한 코드**이고, 역사 설명 속 짧은 호출 표기는 API 모양만 보여 준다. 실행은 모두 동기 호출로 한정했다. 출력에서는 설치 경고와 사용 중단 경고를 생략했다.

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

### 같은 답인데 왜 한쪽은 딕셔너리일까?
{: #compose}

기존 코드에서 `result["text"]`를 읽고 있다면 체인만 바꿔도 다음 단계가 깨진다. 두 방식이 공존하는 0.3.27에서 입력과 대역의 답을 고정해 보자.

**compose.py** · prior

```python
from langchain.chains import LLMChain
from langchain_core.prompts import PromptTemplate
from langchain_core.language_models.fake import FakeListLLM
from langchain_core.output_parsers import StrOutputParser

p = PromptTemplate.from_template("{city}의 날씨")
m = FakeListLLM(responses=["맑음"])
q = {"city": "서울"}
print(LLMChain(prompt=p, llm=m).invoke(q))
print((p | m | StrOutputParser()).invoke(q))
```

```text
{'city': '서울', 'text': '맑음'}
맑음
```

`LLMChain.invoke`는 기본적으로 입력 필드와 생성 결과를 합친다. 아래 조합은 마지막 파서가 문자열을 반환한다. LCEL에서 출력 모양은 마지막 단계가 정한다. 대역은 도시와 무관하게 같은 답을 내므로 여기서 비교하는 것은 반환 형식뿐이다.

**바꿔 보기**　첫 호출만 `.invoke(q, return_only_outputs=True)`로 바꾸면 문자열이 될까? 입력 키만 빠져 `{'text': '맑음'}`이 된다. 기존 소비자가 딕셔너리를 기대한다면 이 차이를 먼저 처리한다.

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

### 입력을 줄이면 기록도 사라질까?
{: #input}

긴 대화에서 마지막 질문만 모델로 보내고 대화 기록은 보존하려 한다. [LangGraph의 예전 진입점](https://pypi.org/project/langgraph-prebuilt/0.6.5/)은 모델 직전의 훅이 별도 입력을 반환했다. [LangChain의 새 진입점](https://docs.langchain.com/oss/python/migrate/langchain-v1)에서는 모델 호출을 감싼 뒤 요청 사본을 바꿀 수 있다.

**double.py** · prior와 old, new에서 함께 불러오는 대역

```python
from langchain_core.language_models.fake_chat_models import FakeListChatModel

class Echo(FakeListChatModel):
    def _call(self, messages, **kwargs):
        print("입력", [m.content for m in messages])
        return "완료"

q = {"messages": [("human", "앞"), ("ai", "네"), ("human", "끝")]}
```

**pre.py** · prior · LangGraph의 pre_model_hook

```python
from double import Echo, q
from langgraph.prebuilt import create_react_agent

def last(state):
    return {"llm_input_messages": state["messages"][-1:]}

app = create_react_agent(Echo(responses=[""]), tools=[],
                         pre_model_hook=last)
print([m.content for m in app.invoke(q)["messages"]])
```

**post.py** · old와 new · LangChain의 wrap_model_call

```python
from double import Echo, q
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_model_call

@wrap_model_call
def last(request, handler):
    return handler(request.override(messages=request.messages[-1:]))

app = create_agent(Echo(responses=[""]), middleware=[last])
print([m.content for m in app.invoke(q)["messages"]])
```

세 실행에서 같은 두 줄이 나온다.

```text
입력 ['끝']
['앞', '네', '끝', '완료']
```

첫 줄은 모델이 실제 받은 내용이고 둘째 줄은 실행 후 반환된 상태다. `request.override`는 그 호출에 쓰는 입력만 바꿨다. 상태 자체를 갱신하려면 `before_model`에서 상태 변경분을 반환해야 한다. 메시지 필드에는 병합 규칙이 있어 짧은 목록을 반환해도 기존 메시지가 자동으로 지워지지 않는다.

두 코드에서 `[-1:]`를 `[-2:]`로 바꿔 보자. 모델은 ‘네’와 ‘끝’을 보지만 반환 상태는 여전히 네 항목이다. 실제 도구 대화에서 이렇게 자르면 도구 호출과 결과의 짝이 끊길 수 있다.

### 도구를 한 번 호출할 때 여섯 훅은 몇 번 실행될까?
{: #hooks}

[1.0.0의 공개 모듈](https://pypi.org/project/langchain/1.0.0/#files)에는 이미 다음 훅이 모두 있었다. [사용자 정의 미들웨어](https://docs.langchain.com/oss/python/langchain/middleware/custom) 하나로 실행 전체, 개별 모델 호출, 도구 실행의 경계를 표시해 보자. 대역의 첫 응답에는 도구 이름과 호출 ID만 있고 두 번째 응답에는 미리 정한 답이 있다. 아래 파일은 이후 실습에서도 불러온다.

**loop.py** · old와 new

```python
from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware
from langchain_core.language_models.fake_chat_models import FakeMessagesListChatModel
from langchain_core.messages import AIMessage

class Stub(FakeMessagesListChatModel):
    def bind_tools(self, tools, **kwargs):
        return self

def count() -> int:
    """남은 문서 수를 센다."""
    print("도구 실행")
    return 3

def model():
    call = {"name": "count", "args": {}, "id": "c1"}
    return Stub(responses=[
        AIMessage(content="", tool_calls=[call]),
        AIMessage(content="3건")
    ])

class Trace(AgentMiddleware):
    def before_agent(self, state, runtime):
        print("before_agent")

    def before_model(self, state, runtime):
        print("before_model")

    def wrap_model_call(self, request, handler):
        print("모델 진입", [m.type for m in request.messages])
        result = handler(request)
        print("모델 복귀")
        return result

    def after_model(self, state, runtime):
        print("after_model")

    def wrap_tool_call(self, request, handler):
        print("도구 진입")
        result = handler(request)
        print("도구 복귀")
        return result

    def after_agent(self, state, runtime):
        print("after_agent")

ask = {"messages": [("human", "몇 건?")]}
if __name__ == "__main__":
    bot = create_agent(model(), tools=[count], middleware=[Trace()])
    print([m.content for m in bot.invoke(ask)["messages"]])
```

```text
before_agent
before_model
모델 진입 ['human']
모델 복귀
after_model
도구 진입
도구 실행
도구 복귀
before_model
모델 진입 ['human', 'ai', 'tool']
모델 복귀
after_model
after_agent
['몇 건?', '', '3', '3건']
```

실행 전체의 시작과 끝은 각 한 번이다. 모델 앞뒤 훅과 모델 래퍼는 각 두 번, 도구 래퍼는 한 번이다. 두 번째 모델 입력에는 사용자의 질문, 모델의 도구 요청, 도구의 응답이 있다. 마지막 줄의 빈 문자열은 도구 요청 메시지의 본문이다. 실제 호출 정보는 `tool_calls`에 있다.

- 요청 전체의 소요 시간을 잴 때는 `before_agent`와 `after_agent`를 짝지어 쓴다.
- 모델에 넘길 상태를 준비하거나 응답을 검사할 때는 `before_model`과 `after_model`을 쓴다.
- 실패를 잡거나 실제 호출을 건너뛰려면 `handler` 실행 여부를 결정할 수 있는 `wrap_model_call` 또는 `wrap_tool_call`을 쓴다.

**예측해 보기**　`model()`의 첫 번째 응답을 지우고 최종 응답 하나만 남기면 어떻게 될까? 모델은 한 번만 호출되고 도구 관련 세 줄이 모두 사라진다. 도구가 등록된 것만으로 도구가 실행되지는 않는다. 다음 실습을 위해 파일을 원래대로 돌려놓는다.

### 처음부터 제공한 것과 나중에 추가된 것

1.0.0에서 바로 가져올 수 있었던 내장 미들웨어는 다음과 같다. 이름에서 공통 접미사 `Middleware`를 생략했다. **기본 제공은 자동 실행을 뜻하지 않는다.** 위 예제처럼 `middleware`에 등록한 정책이 실행된다.

| 역할 | 1.0.0에 있던 이름 |
|---|---|
| 내용과 문맥 | PII, Summarization, ContextEditing |
| 실행량과 실패 | ModelCallLimit, ToolCallLimit, ModelFallback, ToolRetry |
| 사람의 승인과 도구 | HumanInTheLoop, LLMToolSelector, TodoList, ShellTool |

도구를 흉내 내는 `LLMToolEmulator`도 공개됐다. [1.0.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.6)에서 파일 검색용 `FilesystemFileSearchMiddleware`와 셸 도구 이름을 바꾸는 `tool_name`이 추가됐다. [Anthropic 프롬프트 캐싱](https://docs.langchain.com/oss/python/integrations/middleware/anthropic)은 공급사 패키지의 기능이다. [Deep Agents](https://docs.langchain.com/oss/python/releases/changelog)의 할 일 목록 기본값 변경도 LangChain 본체에서 해당 클래스가 삭제됐다는 뜻은 아니다.

## 2025년 말~2026년 · 1.1에서 1.7.1까지

[공식 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)을 보면 초반에는 모델이 무엇을 지원하는지 식별하는 기능이 늘었다. 이후에는 도구 수와 실행 경로가 늘면서 어떤 도구를 보여 줄지, 실패한 호출을 다시 시도할지 정하는 기능이 추가됐다.

| 배포판 | 모델과 도구를 연결하는 방식 |
|---|---|
| [1.1.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0) · 2025-11 | 모델 프로필을 참조해 네이티브 구조화 출력 지원 여부를 판단한다. `SystemMessage`를 시스템 지시로 받을 수 있고 `ModelRetryMiddleware`가 추가됐다. |
| [1.2.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.0) · 12월 | `ProviderStrategy(strict=True)`로 지원 모델에 엄격한 스키마 준수를 요청한다. 코어의 `BaseTool.extras`로 공급사별 옵션을 전달한다. |
| [1.3.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.0) · 2026-05 | 에이전트에 `stream_events` v3가 추가됐다. [1.3.7](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.7)은 공급사 도구 검색을, [1.3.14](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.14)는 `ToolErrorMiddleware`를 추가하고 재시도 대상 예외를 좁혔다. |
| [1.4.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.0) · 9월 | 별도 어댑터로 연결하던 MCP를 `langchain.mcp`에서도 지원했다. [1.4.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.6)은 호출별 승인을 선택할 수 있게 했다. 기본은 묶음 승인이다. [1.4.9](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.9)는 모델의 응답 거부를 처리하는 미들웨어를 추가했다. |

[1.3.14](https://pypi.org/project/langchain/1.3.14/)는 7월 16일, [1.4.9](https://pypi.org/pypi/langchain/1.4.9/json)는 11월 4일에 올라왔다. 후자는 한국 시간으로 11월 5일이다.

### 1.1 · 다섯 번째 메시지에서 무엇을 남길까?
{: #retry}

[1.0.0](https://pypi.org/project/langchain/1.0.0/#files)은 토큰 임계값과 남길 메시지 수를 따로 받았다. [1.1.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0)은 요약을 시작할 조건을 `trigger`, 남길 범위를 `keep`으로 분리해 메시지 수, 토큰 수, 모델 문맥의 비율을 표현할 수 있게 했다. 구버전에서도 같은 시점에 작동하도록 이 실험에서만 `token_counter=len`으로 메시지 하나를 한 단위로 센다.

**summary.py** · old와 new

```python
from importlib.metadata import version
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware
from langchain_core.language_models.fake_chat_models import FakeListChatModel

def fake(text):
    return FakeListChatModel(responses=[text])

if version("langchain") == "1.0.0":
    mw = SummarizationMiddleware(fake("요약"), token_counter=len,
        max_tokens_before_summary=5, messages_to_keep=2)
else:
    mw = SummarizationMiddleware(fake("요약"),
        trigger=("messages", 5), keep=("messages", 2))

app = create_agent(fake("답"), middleware=[mw])
history = [("human", "Q1"), ("ai", "A1"), ("human", "Q2"),
           ("ai", "A2"), ("human", "Q3")]
for n in (3, 5):
    out = app.invoke({"messages": history[:n]})
    print(n, [m.content for m in out["messages"]])
```

```text
3 ['Q1', 'A1', 'Q2', '답']
5 ['Here is a summary of the conversation to date:\n\n요약', 'A2', 'Q3', '답']
```

각 실행은 새 이력에서 시작한다. 두 번째 질문 직전까지 받은 세 메시지는 그대로 남는다. 세 번째 질문이 들어오면 다섯 메시지 중 앞의 세 개가 요약 하나로 합쳐진다. `keep`의 2는 **두 턴이 아니라 두 메시지**다. 최신판에서 2를 3으로 바꾸면 요약 뒤에 Q2, A2, Q3와 새 답이 남는다. 요약 문장 자체는 대역이 반환한 고정값이다.

[1.1.0 배포본](https://pypi.org/project/langchain/1.1.0/#files)부터 생성자의 명시적 인자에서 `max_tokens_before_summary`, `messages_to_keep`, `summary_prefix`가 빠졌다. [1.7.1 소스](https://github.com/langchain-ai/langchain/blob/langchain%3D%3D1.7.1/libs/langchain_v1/langchain/agents/middleware/summarization.py)도 앞의 두 키는 경고와 함께 변환한다. `summary_prefix`에는 같은 변환이 없다. 시그니처에서 사라진 것과 호출 자체가 실패하는 것을 구별해야 한다.

### 재시도 안쪽에 로그를 두면 왜 숫자가 달라질까?

1.0의 `ToolRetryMiddleware`는 도구 호출을 감싼다. 첫 모델 호출이 실패하면 도구에 도달하지 못하므로 [1.1의 ModelRetryMiddleware](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0)가 필요하다. 첫 시도만 시간 초과를 내고 그다음에는 성공하는 모델로 래퍼의 순서만 바꿔 본다.

**retry.py** · new

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ModelRetryMiddleware, wrap_model_call
from langchain_core.language_models.fake_chat_models import FakeListChatModel

class Flaky(FakeListChatModel):
    tries: int = 0

    def _call(self, messages, **kwargs):
        self.tries += 1
        if self.tries == 1:
            raise TimeoutError()
        return "성공"

@wrap_model_call
def record(request, handler):
    log.append("진입")
    return handler(request)

retry = ModelRetryMiddleware(max_retries=1, retry_on=(TimeoutError,),
                             initial_delay=0, on_failure="error")
for order in ([record, retry], [retry, record]):
    log = []
    m = Flaky(responses=[""])
    app = create_agent(m, middleware=order)
    result = app.invoke({"messages": [("human", "확인")]})
    print(m.tries, len(log), result["messages"][-1].content)
```

```text
2 1 성공
2 2 성공
```

왼쪽부터 실제 호출 수, 기록 래퍼 진입 수, 최종 답이다. 목록 첫 항목이 바깥쪽이다. `[record, retry]`에서는 기록 한 번 안에서 두 번 시도한다. `[retry, record]`에서는 재시도할 때 기록 래퍼도 다시 통과한다. 두 경우 모두 실패 한 번, 성공 한 번이다. 사용자가 요청한 논리적 호출 수와 모델 서버로 보낸 요청 수를 따로 집계하는 이유다.

`max_retries=2`로 올려도 이 대역의 출력은 같다. 재시도는 상한이고 두 번째 시도에서 이미 성공한다. 반대로 `retry_on=(ValueError,)`라면 첫 시간 초과가 그대로 전파된다.

### 1.2~1.4 · 직접 작성한 훅의 타입과 실행 정책이 바뀐 시점

아래는 [PyPI 정식 배포 파일](https://pypi.org/project/langchain/#history)의 `langchain.agents.middleware.__all__`, 공개 클래스의 생성자와 훅을 대조한 결과다. 다른 모듈에 이미 있던 이름이 공개 목록으로 들어오는 경우도 있어 타입의 공개와 새 실행 동작을 나눴다.

| 확인한 버전 | 달라진 부분 |
|---|---|
| [1.2.8](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.8) · [1.2.9](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.9) | 도구 래퍼의 `ToolCallRequest`, 모델 응답의 `ExtendedModelResponse`와 `ModelCallResult`를 미들웨어 모듈에서 가져올 수 있게 됐다. |
| [1.2.13](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.13) | 훅에 전달되던 `Runtime`을 같은 모듈에서 공개했다. |
| [1.3.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.6) · [1.3.8](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.8) | 요약 조건의 `TriggerClause`, 입출력 타입인 `InputAgentState`와 `OutputAgentState`가 공개됐다. |
| [1.3.15](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.15) | `trace_policy`로 추적 범위를 정하고, 도구 선택기에서 파싱 실패 처리와 재시도 수를 지정할 수 있게 됐다. |
| [1.3.16](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.16) · [1.4.2](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.2) | 문맥 편집기에 `token_counter`, 사람의 승인 미들웨어에 `edit_notice`가 추가됐다. |
| [1.4.5](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.5) | 요약용 `summarizer`를 별도로 지정할 수 있게 됐다. [1.5 안내](https://docs.langchain.com/oss/python/releases/changelog)에 묶여 소개되기 전에 설치할 수 있었다. |

요약 미들웨어를 직접 확장한 코드라면 [1.2.5](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.5)의 요약 호출 메타데이터 변경과 [1.2.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.6)의 훅 시그니처·설정 전달 수정을 함께 확인한다. [1.3.5](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.5)는 여러 조건을 동시에 만족해야 요약하는 방식을 추가했고 [1.3.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.6)은 기존 조건과의 호환성을 보완했다. 예를 들어 메시지가 충분히 많아도 전체가 짧으면 요약을 미루는 정책을 표현할 수 있다.

위 요약 실습에서 최신판의 `SummarizationMiddleware`에 `summarizer=lambda messages: "세 줄 요약"`을 추가하면 요약 생성만 함수가 맡는다. 대화 응답은 여전히 ‘답’이다. 모델 전체를 교체할 필요가 없다.

### 1.4.6 · 도구 호출 두 개를 따로 승인하려면?
{: #policy}

한 응답 안에서 도구를 두 번 요청하면 한꺼번에 검토할지, 도구마다 다른 사람에게 물을지 결정해야 한다. [1.4.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.6)은 기본 묶음 방식을 유지하면서 호출별 중단을 추가했다. 앞의 `loop.py`를 같은 폴더에 둔다.

**approval.py** · new

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain_core.messages import AIMessage
from langgraph.checkpoint.memory import InMemorySaver
from loop import Stub, count, ask

calls = [{"name": "count", "args": {}, "id": k} for k in ("a", "b")]
for options in ({}, {"interrupt_mode": "per_call"}):
    guard = HumanInTheLoopMiddleware(interrupt_on={"count": True}, **options)
    m = Stub(responses=[AIMessage(content="", tool_calls=calls)])
    bot = create_agent(m, tools=[count], middleware=[guard],
                       checkpointer=InMemorySaver())
    cfg = {"configurable": {"thread_id": "test"}}
    stops = bot.invoke(ask, cfg)["__interrupt__"]
    print(len(stops), sorted(stops[0].value))
```

```text
1 ['action_requests', 'review_configs']
2 ['args', 'description', 'name', 'tool_call_id', 'type']
```

첫 숫자는 중단 개수이고 목록은 첫 중단의 데이터 키다. 기본 방식은 두 요청을 한 묶음으로 돌려준다. `per_call`은 두 개로 나누고 각 요청에 도구 호출 ID를 넣는다. 두 번째 형식에서도 `action_requests` 키를 읽으면 오류가 난다. 둘 다 아직 사람이 답하지 않아 ‘도구 실행’은 찍히지 않는다. 재개 방식은 [LangGraph 실습](/tech%20briefing/langgraph-v1/#pause)에서 확인한다.

[1.4.10](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.10)은 미들웨어 내부 모델 호출을 `messages` 스트림에서 제외했다. 요약용 모델이 만든 중간 결과와 사용자에게 보여 줄 응답을 분리하는 변화다.

### 1.5~1.7 · 결정 모델과 스트리밍 정책

| 배포판 | 실행 정책과 호환성 |
|---|---|
| [1.5.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.0) · 11월 | Python 3.10 지원 종료. 베타 `ModelRouterMiddleware`와 `AutoModeMiddleware`가 모델 선택과 위험한 도구 호출 차단을 맡았다. |
| [1.6.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0) · 12월 | `ToolSearchMiddleware` 베타로 필요한 도구를 검색해 전달한다. `fallback_on`과 맞지 않는 예외는 대체 모델을 거치지 않고 전파한다. |
| [1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0) · 12월 15일 | 기존 `PIIMiddleware`에서 출력 검사를 켜면 답변을 가린 뒤 상태와 스트림에 한 메시지로 전달한다. 에이전트 v3 이벤트 훅은 사용 중단 예고 대상이 됐다. |
| [1.7.1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.1) · 12월 21일 | 새로 추가하거나 수정한 사용자 메시지 검사, IPv6 탐지와 모델 노드 추적 정책을 고쳤다. Python 3.15 지원도 추가했다. |

[1.7.1의 의존성](https://pypi.org/pypi/langchain/1.7.1/json)은 `langchain-core` 1.9.4 이상 2 미만, `langgraph` 1.3.2 이상 1.4 미만이다. 세 패키지가 같은 번호로 움직이지 않으므로 각각의 설치 범위를 확인해야 한다.

### 모델을 골랐다고 도구까지 승인한 것은 아니다

[1.5.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.0)의 베타 두 종류는 서로 다른 시점에 판단한다. `ModelRouterMiddleware`는 실행 시작 때 모델을 고른다. `AutoModeMiddleware`는 지정한 도구의 실행 직전에 위험도를 묻는다. 둘 다 `classifier`가 필요하다. 아래에서는 실제 분류기 대신 필요한 응답 필드만 갖춘 동기 대역을 사용한다.

**policy.py** · new · loop.py 필요

```python
from types import SimpleNamespace as Box
from langchain.agents import create_agent
from langchain.agents.middleware import (
    AutoModeMiddleware, ModelRouterMiddleware, ModelChoice
)
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from loop import model, count, ask

class Judge:
    def invoke(self, data):
        key = next(iter(data["questions"]))
        return Box(choices={key: Box(choice="lookup")},
                   nouls={key: Box(noul=risk)})

base = FakeListChatModel(responses=["기본"])
for risk in (0.49, 0.50):
    router = ModelRouterMiddleware(
        choices={"basic": ModelChoice(model=base, criteria="일반"),
                 "lookup": ModelChoice(model=model(), criteria="조회")},
        instructions="경로 선택", classifier=Judge())
    gate = AutoModeMiddleware(tools=["count"], classifier=Judge())
    bot = create_agent(base, tools=[count], middleware=[router, gate])
    out = bot.invoke(ask)["messages"]
    print(risk, out[-2].status, out[-1].content)
```

```text
도구 실행
0.49 success 3건
0.5 error 3건
```

두 경우 모두 기본 모델 대신 조회 경로가 선택됐다. [1.7.1 구현](https://github.com/langchain-ai/langchain/blob/langchain%3D%3D1.7.1/libs/langchain_v1/langchain/agents/middleware/auto_mode.py)에서 위험도가 0.5 이상이면 도구를 실행하지 않고 오류 메시지를 돌려준다. 그런데 두 번째 최종 답도 ‘3건’이다. 대역의 두 번째 응답을 고정했기 때문이다. **최종 문장이 같아도 도구 성공 여부는 다르다.** 그래서 테스트에서 도구 메시지와 실제 실행 로그를 함께 확인한다. 이 수치는 정책 경계를 보여 주며 분류기의 정확도나 권한 검사를 보장하지 않는다.

### 1.6 · 다른 모델로 넘기지 않을 오류를 고르기

1.0부터 있던 대체 모델 기능에 [1.6.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0)이 `fallback_on`을 추가했다. 같은 모델에 다시 요청하는 재시도와 달리 여기서는 다른 모델로 요청을 넘긴다.

**fallback.py** · new

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ModelFallbackMiddleware
from langchain_core.language_models.fake_chat_models import FakeListChatModel

class Broken(FakeListChatModel):
    def _call(self, messages, **kwargs):
        raise TimeoutError()

for errors in ((TimeoutError,), (ValueError,)):
    spare = FakeListChatModel(responses=["예비 모델"])
    mw = ModelFallbackMiddleware(spare, fallback_on=errors)
    bot = create_agent(Broken(responses=[""]), middleware=[mw])
    try:
        out = bot.invoke({"messages": [("human", "질문")]})
        print(out["messages"][-1].content)
    except TimeoutError:
        print("TimeoutError")
```

```text
예비 모델
TimeoutError
```

첫 설정만 시간 초과를 대체 조건으로 인정한다. 한편 도구 수가 많을 때 쓰는 `ToolSearchMiddleware`는 모델을 바꾸지 않고 모델에 보여 줄 도구를 고른다. 1.3.7의 공급사 검색과 달리 1.6에서는 클라이언트의 키워드·임베딩 검색도 선택할 수 있다.

### 1.7 · 최종 상태와 스트림은 언제 같아졌을까?
{: #events}

출력 검사 옵션은 1.0에도 있었다. [1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)은 검사한 답이 스트림에 나가는 순서를 바꿨다. 아래 대역은 한 글자씩 보낸다.

**redact.py** · old와 new

```python
from langchain.agents import create_agent
from langchain.agents.middleware import PIIMiddleware
from langchain_core.language_models.fake_chat_models import FakeListChatModel

model = FakeListChatModel(responses=["연락 a@example.org"])
agent = create_agent(model, middleware=[
    PIIMiddleware("email", strategy="redact", apply_to_output=True)
])
q = {"messages": [{"role": "user", "content": "주소"}]}
parts = [m.content for m, meta in agent.stream(q, stream_mode="messages")]
print(len(parts), "".join(parts))
print(agent.invoke(q)["messages"][-1].content)
```

```text
16 연락 a@example.org
연락 [REDACTED_EMAIL]
```

위는 1.0.0, 아래는 1.7.1이다. 첫 줄은 조각 수와 이어 붙인 내용, 둘째 줄은 별도 호출의 최종 상태다.

```text
1 연락 [REDACTED_EMAIL]
연락 [REDACTED_EMAIL]
```

새 버전은 검사할 답을 모았다가 한 번에 보낸다. 글자 단위 표시가 사라지는 비용이 있다. [공식 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)에 따르면 추적 기록과 `astream_events` v1·v2에는 원문이 남을 수 있다.

진행률을 따로 보내던 코드도 점검할 시기다. [1.3.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.0)의 `create_agent(transformers=...)`와 [1.3.2](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.2)의 `AgentMiddleware.transformers`는 v3 이벤트 전용이다. 두 API는 1.7에서 사용 중단을 예고했고 2.0에 제거할 예정이다. [이전 가이드](https://docs.langchain.com/oss/python/migrate/event-streaming)는 사용자 정의 이벤트에 다음 방식을 권한다.

**events.py** · new · loop.py 필요

```python
from langchain.agents import create_agent
from langchain.agents.middleware import before_model
from langgraph.config import get_stream_writer
from loop import model, count, ask

@before_model
def notify(state, runtime):
    get_stream_writer()({"size": len(state["messages"])})

app = create_agent(model(), tools=[count], middleware=[notify])
print(list(app.stream(ask, stream_mode="custom")))
```

```text
도구 실행
[{'size': 1}, {'size': 3}]
```

첫 모델 입력이 한 항목, 두 번째가 세 항목이라는 앞의 관찰을 응답 본문 없이 전달했다. `list`가 모두 수집한 뒤 출력하므로 도구 로그가 먼저 보인다. 실시간으로 보려면 반복문에서 조각마다 출력해 보자.

**어디까지 사라졌나?** 1.0.0에서 1.7.1까지 철회되지 않은 정식판 67개의 공개 목록을 직전 버전과 비교했을 때 `langchain.agents.middleware`의 `__all__`에서 빠진 이름은 없었다. 이는 내부 구현이나 다른 패키지의 API까지 그대로라는 의미는 아니다. 요약 생성자의 인자 변경과 v3 훅의 사용 중단 예고는 서로 다른 변화다.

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
