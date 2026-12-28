---
date: 2026-12-28 10:00:00 +0900
title: "LangChain 1.0.0부터 1.7.1까지, 예약 챗봇의 응답은 언제 가려질까?"
excerpt: "최종 답변에서는 가려진 이메일이 채팅창에 보이는 이유를 재현하고, 도구 선택과 미들웨어의 변화를 따라간다."
categories: [Tech Briefing]
tags: [LangChain, LangGraph, Python]
toc: false
---

예약 챗봇에 “예약 확인”이라고 입력했다. 대화 기록에는 `[REDACTED_EMAIL]`이 남았는데 사용자는 이미 이메일 주소를 봤다. 같은 응답을 어디서 읽었기에 결과가 갈렸을까?

2026년 12월 28일 한국 시간 기준으로 [PyPI](https://pypi.org/project/langchain/#history)와 [GitHub 릴리스](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.1)를 대조했다. 이하 날짜는 시험판과 철회된 파일을 제외한 Python 패키지의 **UTC 업로드일**이다.

## 0.3에서 쓰던 코드는 어디로 옮길까?

두 프로젝트의 [1.0 발표](https://blog.langchain.com/langchain-langgraph-1dot0/)는 2025년 10월 22일이었다. [1.0.0 파일](https://pypi.org/project/langchain/1.0.0/#files)은 10월 17일 먼저 올라왔다. 0.3 시절 LangGraph의 사전 구성 에이전트를 썼다면 같은 모델과 예약 조회 함수를 두고 이렇게 바꾼다.

```python
# 이전
from langgraph.prebuilt import create_react_agent
bot = create_react_agent(model, tools=[lookup], prompt="예약을 확인해 줘")
```

```python
# 1.x
from langchain.agents import create_agent
bot = create_agent(model, tools=[lookup], system_prompt="예약을 확인해 줘")
```

위 코드는 교체할 부분만 보여 준다. [마이그레이션 가이드](https://docs.langchain.com/oss/python/migrate/langchain-v1)에 따르면 모델 호출 전후의 처리는 `before_model`과 `after_model`로 옮긴다. 사용자별 안내문은 `dynamic_prompt`로 만들고, 추가 상태는 `TypedDict` 기반 `AgentState`로 정의한다. 스트림에서 노드 이름으로 필터링했다면 `agent`를 `model`로 바꾼다. 이전 필터를 두면 모델이 답해도 화면은 조용할 수 있다.

[1.0의 표준 콘텐츠 블록](https://docs.langchain.com/oss/python/releases/langchain-v1)은 공급사별 응답을 `message.content_blocks`로 읽게 해 준다. 예약 조회를 요청한 도구 호출과 사용자에게 보여 줄 텍스트를 구별하는 데 유용하다.

## 같은 답변을 두 경로로 읽으면 어떻게 될까?

Python 3.13.14의 빈 가상환경 두 개에 아래 조합을 각각 설치했다. 모델은 한 글자씩 답하는 테스트 객체다. 실제 예약 조회나 외부 요청은 없다.

```bash
# 첫 환경
pip install langchain==1.0.0 langgraph==1.0.0 langchain-core==1.9.7
# 두 번째 환경
pip install langchain==1.7.1 langgraph==1.3.6 langchain-core==1.9.7
```

```python
from langchain.agents import create_agent
from langchain.agents.middleware import PIIMiddleware
from langchain_core.language_models.fake_chat_models import FakeListChatModel

model = FakeListChatModel(responses=["예약 a@example.org"])
agent = create_agent(model, middleware=[
    PIIMiddleware("email", strategy="redact", apply_to_output=True)
])
q = {"messages": [{"role": "user", "content": "예약 확인"}]}
parts = [m.content for m, meta in agent.stream(q, stream_mode="messages")]
print(len(parts), "".join(parts))
print(agent.invoke(q)["messages"][-1].content)
```

각 환경에서 첫 줄은 스트림 조각 수와 이어 붙인 문자열, 둘째 줄은 별도 호출의 최종 메시지다.

```text
1.0.0
16 예약 a@example.org
예약 [REDACTED_EMAIL]

1.7.1
1 예약 [REDACTED_EMAIL]
예약 [REDACTED_EMAIL]
```

1.0.0에도 `apply_to_output`이 있었다. [1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)부터 이 옵션을 켜면 모델 답변을 모아 가린 뒤 상태에 쓰고 스트림에도 한 번에 보낸다. 따라서 첫 글자를 기다리는 시간도 따로 재야 한다. 조각 수 16은 이 모의 모델에서 나온 값이다. [공식 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)은 추적 기록과 `astream_events` v1·v2에는 여전히 원문이 보인다고 명시한다. 로그 접근 권한과 수집 기준도 별도로 점검하자.

[1.7.1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.1)(12월 21일)은 새로 들어오거나 편집된 사용자 메시지 검사와 IPv6 탐지를 고쳤다. `model` 노드에 기본 추적 정책을 적용하고 Python 3.15 지원도 추가했다. 위 실험은 출력 경로를 비교한 것으로 IPv6 검사를 시험하지는 않았다.

## 버전마다 어떤 결정을 다시 해야 할까?

[전체 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)과 각 태그에서 예약 챗봇에 영향을 줄 변경을 추렸다. 1.1과 1.2는 2025년, 이후는 2026년이다.

| 버전·월일 | 추가와 동작 변화 |
|---|---|
| [1.1.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0) 11/24 | 모델 프로필을 보고 네이티브 구조화 출력 지원 여부를 판단한다. 시스템 지시에 `SystemMessage`도 받는다. |
| [1.2.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.2.0) 12/15 | `ProviderStrategy(strict=True)`로 지원 모델에 예약 결과 스키마 준수를 요청한다. 도구의 공급사별 옵션은 코어의 `BaseTool.extras`에 담는다. |
| [1.3.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.0) 05/12 | 에이전트에 `stream_events` v3 도입. 1.7에서 폐기 예정으로 바뀐다. |
| [1.4.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.0) 09/03 | FastMCP 기반 `langchain.mcp`와 `MCPAdapter` 도입. 기존 `langchain-mcp-adapters`에서 옮길 때 인증과 추가 입력 요청을 다시 시험한다. |
| [1.5.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.0) 11/11 | Python 3.10 지원 종료. 3.11 이상에서 실행한다. 요약 전용 모델이나 함수를 `summarizer`로 지정할 수 있다. |
| [1.6.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0) 12/10 | 도구를 필요할 때 검색한다. `fallback_on` 조건과 맞지 않는 예외는 대체 모델을 호출하지 않고 전파한다. |
| [1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0) 12/15 | 출력 가림 순서 변경. v3 전용 훅의 이전 계획을 세운다. |

[이벤트 이전 안내](https://docs.langchain.com/oss/python/migrate/event-streaming)에 따라 진행률은 `get_stream_writer()`로 쓰고 `stream_mode="custom"`으로 읽을 수 있다. `internal_call_metadata()`와 `InternalCallTransformer`는 1.8.0, `create_agent(transformers=...)`와 `AgentMiddleware.transformers`는 2.0.0에 제거될 예정이다. 1.7.1에서 이미 사라진 API로 취급하면 안 된다.

## 재시도와 거부 처리는 어디서 갈릴까?

[내장 미들웨어](https://docs.langchain.com/oss/python/langchain/middleware/built-in)의 이름에서 공통 접미사 `Middleware`를 생략했다. 아래는 패키지가 공개한 시점이다. 실제 적용하려면 에이전트에 등록해야 한다.

| 최초 공개 또는 변경 | 예약 흐름에서의 역할 |
|---|---|
| [1.0.0](https://pypi.org/project/langchain/1.0.0/) | HumanInTheLoop는 승인, PII는 민감정보, Summarization과 ContextEditing은 대화 길이를 관리한다. ModelCallLimit·ToolCallLimit, ModelFallback·ToolRetry, TodoList·LLMToolSelector·ShellTool도 있었다. |
| [1.0.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.0.6) | FilesystemFileSearch로 파일을 찾는다. |
| [1.1.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.1.0) | ModelRetry로 모델 호출 자체를 재시도한다. |
| [1.3.7](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.7) | ProviderToolSearch로 공급사의 도구 검색을 쓴다. |
| [1.3.14](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.3.14) [07/16](https://pypi.org/project/langchain/1.3.14/#files) | ToolError로 오류를 모델에 전달한다. ToolRetry는 재시도 대상 예외만 다시 시도한다. |
| [1.4.6](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.6) | HumanInTheLoop에 `interrupt_mode="per_call"` 추가. 기본은 묶음 승인이다. |
| [1.4.9](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.9) [11/04](https://pypi.org/pypi/langchain/1.4.9/json) | ModelRefusal로 모델의 응답 거부를 처리한다. 한국에서는 11월 5일에 올라왔다. |
| [1.5.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.0) | ModelRouter와 AutoMode는 각각 모델 선택과 위험한 도구 호출 차단을 맡는다. 둘 다 베타이며 판단용 `classifier`를 지정한다. |
| [1.6.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0) | ToolSearch 베타는 클라이언트 키워드·임베딩 검색과 공급사 검색을 지원한다. |

빈 좌석이 없다는 조회 결과는 정상 응답이다. 네트워크가 끊긴 경우와 모델이 답변을 거부한 경우까지 한꺼번에 재시도하면 예약 요청을 중복 전송할 수 있다. 특히 쓰기 도구에는 요청별 중복 방지가 필요하다.

## 어떤 패키지를 함께 올릴까?

- [1.0.0 메타데이터](https://pypi.org/pypi/langchain/1.0.0/json)는 LangGraph 1.0 계열을 요구한다. [1.7.1](https://pypi.org/pypi/langchain/1.7.1/json)은 `langchain-core>=1.9.4,<2`와 `langgraph>=1.3.2,<1.4`를 요구한다. 메시지와 도구의 기반인 코어도 잠금 파일에서 확인한다.
- [이전 가이드](https://docs.langchain.com/oss/python/migrate/langchain-v1)에 따라 기존 체인·검색기·인덱스는 `langchain-classic`으로 옮긴다. 이 안내만으로 classic 전체의 경고나 삭제 일정을 단정할 수 없다. [커뮤니티 통합](https://pypi.org/project/langchain-community/)과 [Google 모델](https://pypi.org/project/langchain-google-genai/)은 별도 배포된다. [Anthropic 프롬프트 캐싱](https://docs.langchain.com/oss/python/integrations/middleware/anthropic)은 `langchain_anthropic.middleware` 소속이다.
- [Deep Agents](https://docs.langchain.com/oss/python/releases/changelog)는 이 계층 위에 도구와 실행 정책을 묶는다. 0.7에서 할 일 목록은 선택 사항으로 바뀌었다. 직접 만든 에이전트와 기본 도구 목록을 따로 비교하자.

배포 전에는 정상 조회, 도구 실패, 모델 거부를 각각 재현하고 스트림과 최종 상태 양쪽을 확인한다. 사용자가 예약을 승인할 때까지 기다리는 과정은 [LangGraph 1.0.0부터 1.3.6까지](/tech%20briefing/langgraph-v1/)에서 이어진다.
