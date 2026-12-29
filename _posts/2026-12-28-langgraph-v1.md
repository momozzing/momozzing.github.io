---
date: 2026-12-28 10:01:00 +0900
title: "LangGraph 0.0.8에서 1.3.6까지 — 반복·상태 병합·중단과 재개 실습"
excerpt: "같은 노드를 언제 다시 실행하는지, 병렬 쓰기가 왜 충돌하는지, 중단 뒤 어떤 코드가 반복되는지 네 가지 비교 실습으로 확인한다."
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

두 노드가 같은 필드에 결과를 쓰면 마지막 값이 남을까? 사용자 입력을 기다리던 노드는 멈춘 줄부터 이어질까? 두 질문 모두 실행 로그를 보면 답이 분명해진다. 초기 그래프에서 지금의 실행기까지, 어떤 코드를 프레임워크에 맡기게 됐는지 살펴본다.

**실습 순서**　[반복과 종료](#cycle) · [병렬 쓰기 충돌](#merge) · [정적·동적 중단](#pause) · [스트리밍 형식](#stream)

LangGraph의 첫 Python 배포 기록은 2024년 1월 8일의 [0.0.8](https://pypi.org/project/langgraph/0.0.8/)이다. 이 버전은 철회됐고 같은 날 [0.0.9](https://pypi.org/project/langgraph/0.0.9/)가 올라왔다. [공식 소개 글](https://blog.langchain.com/langgraph/)은 1월 17일에 나왔다. 처음부터 그래프를 만드는 코드와 실행 상태를 저장하는 코드가 함께 있었다.

[LangChain의 LCEL](/tech%20briefing/langchain-v1/)로는 검색 결과를 모델에 보내고 응답을 파싱하는 순서를 간결하게 표현할 수 있었다. 하지만 결과가 부족하면 검색으로 돌아가고, 도중에 사람의 판단이 필요하면 기다려야 하는 흐름도 있다. LangGraph의 역사는 **다음에 실행할 단계와 그때 필요한 상태를 어떻게 표현할 것인가**라는 질문에서 시작한다.

## 전체 연표

| Python 버전 | 실행을 제어하는 단위 |
|---|---|
| [0.0.x](https://pypi.org/project/langgraph/0.0.8/) · 2024년 1월 | 조건에 따라 이전 노드로 돌아가는 그래프와 공유 상태가 등장했다. |
| [0.1](https://pypi.org/project/langgraph/0.1.1/) → [0.2](https://github.com/langchain-ai/langgraph/releases/tag/0.2.0) · 2024년 | 병렬 작업과 상태 병합, 저장소 분리, 하위 그래프 관찰과 동적 중단이 자리 잡았다. |
| [0.3](https://github.com/langchain-ai/langgraph/releases/tag/0.3.1) → [0.6](https://github.com/langchain-ai/langgraph/releases/tag/0.6.0) · 2025년 | 사전 구성 에이전트를 분리하고 재개 대상, 상태 스키마, 저장 시점을 더 명시적으로 정했다. |
| [1.0](https://pypi.org/project/langgraph/1.0.0/) → [1.3.6](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) | 안정판 전환 후 출력 형식과 실패 복구, 장기 대화 저장 방식이 바뀌었다. |

날짜는 [PyPI 배포 이력](https://pypi.org/project/langgraph/#history)의 UTC 업로드일이다. 2026년 12월 29일 한국 시간에 확인한 최신 정식판은 [1.3.6](https://pypi.org/project/langgraph/1.3.6/)이다. 아래 초기 버전의 숫자는 실제 배포 파일에서 기능을 확인할 수 있는 지점이다.

## 실습 환경

네 실습은 Python 3.13.14와 LangGraph 1.3.6에서 실행했다. 앞선 시대의 설계 차이를 **현재 API로 재현**한다. 과거 배포본의 API 표기와 아래에서 직접 실행할 파일을 구분해 읽자. 모델, API 키, 외부 저장소는 필요 없다.

```bash
python3.13 -m venv new
new/bin/python -m pip install langgraph==1.3.6 langchain-core==1.9.7 langgraph-prebuilt==1.2.0 langgraph-checkpoint==4.4.2 langgraph-sdk==0.4.17
```

Bash에서 위 명령을 한 번 실행한다. 각 블록을 표시한 이름으로 저장하고 `new/bin/python cycle.py`처럼 실행한다. [LangChain 편](/tech%20briefing/langchain-v1/#setup)의 `new` 환경이 있으면 그대로 써도 된다.

## 2024년 1월 · 0.0.x에서 Graph와 StateGraph가 맡은 일

[0.0.8 배포 파일](https://pypi.org/project/langgraph/0.0.8/#files)의 `Graph`는 `add_node`로 작업을 등록하고 `add_edge`로 순서를 정했다. `add_conditional_edges`에 분기 함수를 주면 결과를 보고 종료하거나 앞 단계로 돌아갈 수 있었다. `compile()`은 이 구조를 실행하는 `Pregel` 객체를 만들었다.

같은 배포판의 `MemorySaver`는 `thread_id`별로 체크포인트를 보관했다. 당시 `Graph.compile()`은 인자를 받지 않았다. 저장 클래스가 이미 존재했다는 사실과 지금처럼 그래프를 컴파일할 때 저장소를 꽂을 수 있었다는 말은 구분해야 한다.

1월 27일 [0.0.20](https://pypi.org/project/langgraph/0.0.20/#files)에는 `StateGraph(schema)`와 `compile(checkpointer=…)`가 있다. 노드마다 필요한 값을 다음 노드에 모두 넘기는 대신 공통 상태에서 읽고 변경할 필드만 돌려줄 수 있었다. `MessageGraph`는 이 구조를 메시지 목록에 특화했다. 모델이 내놓은 도구 호출과 도구의 결과를 같은 목록에 쌓는 흐름에 잘 맞았다.

### 한 번만 실행하는 경로를 반복 경로로 바꾸기
{: #cycle}

한 번 검사할 때마다 점수가 1씩 오른다고 가정하자. 목표가 3점이라면 검사 노드를 세 번 복사할 수도 있다. 하지만 시작 점수가 2점일 때도 세 번 실행해야 할까? 같은 함수에 연결하는 간선만 바꿔 보자.

**cycle.py** · new

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    n: int

def step(s):
    return {"n": s["n"] + 1}

for repeat in (False, True):
    g = StateGraph(State)
    g.add_node("check", step)
    g.add_edge(START, "check")
    if repeat:
        g.add_conditional_edges("check",
            lambda s: "check" if s["n"] < 3 else END)
    else:
        g.add_edge("check", END)
    print(list(g.compile().stream({"n": 0}, stream_mode="updates")))
```

```text
[{'check': {'n': 1}}]
[{'check': {'n': 1}}, {'check': {'n': 2}}, {'check': {'n': 3}}]
```

첫 경로는 검사 뒤 바로 종료한다. 두 번째 경로는 검사가 반환한 **새 상태**를 보고 다음 노드를 고른다. 세 번째 검사 후 조건이 거짓이 되어 종료한다. `updates`는 작업마다 노드 이름과 변경분을 보여 준다.

**시작 점수를 2로 바꾸면?** 두 경로 모두 한 번만 실행해 3이 된다. 반대로 이미 3점인 상태로 시작해도 한 번 실행한다. 조건이 검사 뒤에 있기 때문이다. 처음부터 검사를 건너뛰려면 시작점에도 분기가 필요하다. 실제 검사가 점수를 높이지 못할 수 있다면 최대 시도 횟수도 상태에 둔다.

## 2024년 6월 · 0.0 후반과 0.1의 병렬 실행

문서 다섯 건을 요약하고 하나로 합친다고 하자. 대상 문서 수가 매번 달라지면 정적 간선만으로는 작업 수를 미리 정하기 어렵다. [0.0.69](https://pypi.org/project/langgraph/0.0.69/#files)(6월 14일)에 이미 있던 `Send`는 조건 분기에서 문서별 입력을 만들어 같은 노드에 여러 작업을 보낼 수 있게 했다. 결과를 모을 필드에는 두 값을 어떻게 합칠지 정하는 리듀서를 지정한다.

[0.1.1](https://pypi.org/project/langgraph/0.1.1/#files)(6월 22일)의 `StateGraph`는 채널을 상태 필드에 직접 지정할 수 있었고, 실행 중에만 쓰는 `Context`와 관리 대상 값은 출력 채널에서 제외했다. 병렬 작업에 필요한 자원과 최종 응답으로 내보낼 데이터를 구분할 수 있게 된 것이다.

이 시기에 `langgraph.prebuilt.create_react_agent`와 `ToolNode`도 이미 제공됐다. 전자는 모델과 도구를 번갈아 실행하는 그래프를 조립했고 후자는 도구 호출을 실행했다. 직접 그래프를 만드는 경우에도 `interrupt_before`와 `interrupt_after`로 특정 노드 전후에 멈출 수 있었다. 중단 지점은 그래프를 구성할 때 정했다.

### 병렬 작업의 마지막 값은 어느 쪽일까?
{: #merge}

두 검색기가 같은 단계에서 각각 한 건씩 찾았다. 검색 결과의 타입을 목록으로 지정하기만 하면 알아서 합쳐질까? 아래 두 그래프는 상태 선언 한 줄만 다르다.

**merge.py** · new

```python
from operator import add
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.errors import InvalidUpdateError

class Plain(TypedDict):
    hits: list[str]

class Merge(TypedDict):
    hits: Annotated[list[str], add]

for schema in (Plain, Merge):
    g = StateGraph(schema)
    g.add_node("left", lambda s: {"hits": ["A"]})
    g.add_node("right", lambda s: {"hits": ["B"]})
    for name in ("left", "right"):
        g.add_edge(START, name)
        g.add_edge(name, END)
    try:
        print(sorted(g.compile().invoke({"hits": []})["hits"]))
    except InvalidUpdateError:
        print("InvalidUpdateError")
```

```text
InvalidUpdateError
['A', 'B']
```

일반 필드는 한 단계에 값 하나를 받는다. 두 작업이 동시에 값을 보내면 [병렬 갱신 오류](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE)가 난다. `Annotated`에 붙인 `add`는 기존 목록과 새 목록을 더하는 리듀서다. 결과 출력은 비교를 위해 정렬했으므로 먼저 끝난 작업의 순서를 뜻하지 않는다.

**두 검색기가 모두 A를 찾았다면?** 오른쪽의 B를 A로 바꾸면 두 번째 줄은 `['A', 'A']`가 된다. 이어 붙이기에는 중복 제거 기능이 없다. 문서 ID 기준으로 한 번만 남겨야 한다면 그 규칙을 직접 정해야 한다. 메시지는 같은 ID의 수정을 반영하는 [add_messages](https://docs.langchain.com/oss/python/langgraph/graph-api#messagesstate)를 고려한다.

## 2024년 8월~2025년 2월 · 0.2에서 저장과 재개의 경계가 바뀌다

### 저장소를 별도로 배포하기 시작했다

[0.2.0](https://github.com/langchain-ai/langgraph/releases/tag/0.2.0)(8월 7일)은 체크포인트 구현을 독립 패키지로 분리했다. `langgraph-checkpoint`에는 기본 인터페이스와 메모리 구현을, SQLite와 PostgreSQL 구현은 각각 `langgraph-checkpoint-sqlite`와 `langgraph-checkpoint-postgres`에 뒀다. 개발자는 같은 그래프에 다른 저장소를 연결할 수 있고 저장소 구현도 별도로 업데이트할 수 있게 됐다.

[체크포인트](https://docs.langchain.com/oss/python/langgraph/persistence)는 한 스레드의 실행 단계별 상태를 보관한다. 대화에 나온 문장 외에도 다음에 실행할 노드와 대기 중인 작업을 복원하는 데 쓰인다. 여러 스레드에서 함께 조회하는 장기 정보는 별도의 Store가 맡는다.

### 하위 그래프의 진행 상황을 읽을 수 있게 됐다

[0.2.45](https://pypi.org/project/langgraph/0.2.45/#files)(11월 4일)의 실행기에는 `subgraphs=True` 옵션이 있다. 상위 그래프의 한 노드가 내부에서 검색과 평가를 여러 번 반복한다면 바깥쪽 완료 이벤트만으로는 어느 단계가 오래 걸렸는지 알기 어렵다. [하위 그래프](https://docs.langchain.com/oss/python/langgraph/use-subgraphs)의 출력을 함께 구독하면 어느 경로에서 나온 변경인지 구별할 수 있다.

같은 버전에는 `values`, `updates`, `messages`, `custom`, `debug` 모드도 있었다. `values`는 단계의 전체 상태를 보내고 `updates`는 노드가 쓴 변경분을 보낸다. 이후 등장한 v2 스트리밍은 이 모드들을 담는 형식을 통일했다.

### 노드 안에서 멈출 이유를 결정하게 됐다

[0.2.46](https://pypi.org/project/langgraph/0.2.46/#files)과 [0.2.47](https://pypi.org/project/langgraph/0.2.47/#files)(11월 13일)의 `langgraph/types.py`를 비교하면 앞 버전에 `Command`가 있고 뒤 버전에 `interrupt(value)` 함수가 나타난다. 노드가 입력을 검사한 뒤 확신이 낮을 때만 질문을 돌려줄 수 있게 됐다. 미리 정해 둔 중단점과 동적 중단은 지금도 용도가 다르다.

[현재의 재개 규칙](https://docs.langchain.com/oss/python/langgraph/interrupts)은 같은 스레드에 `Command(resume=…)`를 전달하는 것이다. 이때 실행기는 중단된 노드를 처음부터 다시 실행한다. 중단 전에 외부 시스템을 변경하면 같은 요청이 두 번 나갈 수 있다. 상태 복원과 외부 작업의 중복 방지를 따로 설계해야 하는 이유다.

[0.2.74](https://pypi.org/project/langgraph/0.2.74/#files)(2025년 2월 19일)에서는 `Command(update=…, goto=…)`로 상태 갱신과 다음 경로를 함께 표현할 수 있었다. 함수형 API인 `@entrypoint`와 `@task`도 확인된다. 기존 파이썬의 반복문과 조건문을 유지한 채 저장하고 재사용할 작업의 경계를 정하는 방식이다.

### 중단에서 돌아오면 어느 줄이 다시 실행될까?
{: #pause}

검토 점수가 80 미만일 때만 사람의 판단을 받고 싶다. 정적 중단점은 검사 노드에 진입하기 전에 멈추고 동적 중단은 점수를 읽은 뒤 멈춘다. 두 경로에 같은 70점을 넣어 보자. 각 경로는 별도 저장소를 쓰며 같은 경로의 두 호출은 동일한 `thread_id`를 사용한다.

**pause.py** · new

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command

class State(TypedDict):
    score: int
    ok: bool

def check(s):
    print("검토", s["score"])
    if dynamic and s["score"] < 80:
        return {"ok": interrupt("통과?")}
    return {"ok": True}

for dynamic in (False, True):
    g = StateGraph(State)
    g.add_node("check", check)
    g.add_edge(START, "check")
    g.add_edge("check", END)
    app = g.compile(checkpointer=InMemorySaver(),
                    interrupt_before=[] if dynamic else ["check"])
    cfg = {"configurable": {"thread_id": "review"}}
    first = app.invoke({"score": 70, "ok": False}, cfg)
    print("대기", app.get_state(cfg).next)
    answer = Command(resume=True) if dynamic else None
    print("결과", app.invoke(answer, cfg)["ok"])
```

```text
대기 ('check',)
검토 70
결과 True
검토 70
대기 ('check',)
검토 70
결과 True
```

처음 세 줄은 정적 중단이다. 노드 밖에서 기다리므로 `None`으로 다시 실행할 때 처음으로 ‘검토’가 찍힌다. 이 예제에서 정적 경로는 계속 진행하는 경우만 구현했다. 사람의 답을 데이터로 받지는 않는다.

뒤 네 줄은 동적 중단이다. 첫 호출이 `interrupt`에 도달하기 전에 이미 한 번 출력했다. 재개하면 함수 첫 줄부터 다시 실행한 뒤 `interrupt`가 전달받은 True를 반환한다. 따라서 검토 로그는 두 번이다. 다른 스레드 ID를 쓰면 이 대기 상태를 찾지 못한다.

**한 줄을 바꿔 보기**　`Command(resume=False)`로 바꾸면 정적 경로는 그대로이고 동적 경로만 마지막 줄이 `결과 False`가 된다. 거절도 정상적인 재개다. 점수를 90으로 바꾸는 실험에서는 `app.get_state(cfg).next`가 비어 있으면 두 번째 호출을 건너뛰자. 동적 경로는 이미 종료됐고 정적 경로만 기다린다.

외부 작업을 ‘검토’가 찍히는 자리에 놓으면 같은 요청이 두 번 나갈 수 있다. 승인 결과에 따라 다음 노드로 분기하고, 쓰기 작업에는 논리적 요청마다 정한 동일한 중복 방지 키를 전달한다. 별도 노드도 저장 직전 장애로 재시도될 수 있다. 여기서 쓴 메모리 저장소는 프로세스를 종료하면 사라지므로 영구 저장소의 복구 시험을 대신하지 않는다.

## 2025년 2~4월 · 0.3과 0.4에서 에이전트와 실행기가 분리되다

[0.3.0](https://pypi.org/project/langgraph/0.3.0/)(2월 26일)은 `langgraph-prebuilt` 의존성이 누락돼 철회됐다. 다음 날 나온 [0.3.1](https://github.com/langchain-ai/langgraph/releases/tag/0.3.1)에서는 사전 구성 에이전트가 별도 배포물로 이동하고 본체의 기본 의존성으로 포함됐다. 사용자는 여전히 `from langgraph.prebuilt import create_react_agent`로 가져올 수 있었다. **배포 패키지가 분리돼도 import 경로가 그대로인 사례**다.

[0.4.0](https://github.com/langchain-ai/langgraph/releases/tag/0.4.0)(4월 29일)은 전체 상태를 받는 `values` 스트림에도 중단 신호를 전달하도록 고쳤다. 여러 분기가 동시에 멈췄을 때 네임스페이스별로 재개 값을 지정하는 기능도 개선됐다. 이 당시의 네임스페이스 기반 응답과 이후 중단 ID를 쓰는 방식을 구별해야 한다.

## 2025년 6~7월 · 0.5와 0.6에서 상태와 실행 환경을 구분하다

[0.5.0](https://github.com/langchain-ai/langgraph/releases/tag/0.5.0)(6월 26일)은 `StateGraph`에 명시적인 `state_schema`를 요구했다. 입력과 출력 경계를 나타내던 `input`과 `output`에는 사용 중단 예고가 붙었고 이름은 `input_schema`와 `output_schema`로 바뀌었다. [0.4.0](https://pypi.org/project/langgraph/0.4.0/#files)에서 `langgraph.graph`가 공개하던 기본 `Graph`도 [0.5.0](https://pypi.org/project/langgraph/0.5.0/#files)의 공개 목록에서 빠졌다. `MessageGraph`는 이때 남아 있었다.

디버깅할 때는 작업의 시작과 종료를 보는 `tasks`와 저장 시점을 보는 `checkpoints`를 따로 고를 수 있게 됐다. 기존 `debug` 모드는 두 종류를 함께 받는 별칭이 됐다.

[0.6.0](https://github.com/langchain-ai/langgraph/releases/tag/0.6.0)(7월 28일)의 Context API는 호출마다 넘길 설정을 상태와 구분했다. 예전에는 `config["configurable"]` 아래에 여러 설정을 넣었다. 이제 `context_schema`로 실행 환경의 타입을 정하고 호출할 때 `context`로 넘기면 노드에서 `runtime.context`로 읽는다. 스레드를 식별하는 `thread_id`는 계속 `configurable`에 둔다.

저장 시점도 `durability`로 선택한다. 이 버전의 기본은 `async`였다.

| 모드 | 다음 단계와 저장의 순서 |
|---|---|
| sync | 체크포인트를 저장한 뒤 다음 단계를 시작한다. |
| async | 다음 단계와 저장을 겹쳐 실행한다. 갑작스러운 종료 시 마지막 기록이 남지 않을 수 있다. |
| exit | 실행이 끝날 때 저장해 중간 저장 비용을 줄인다. 실행 도중 복구할 수 있는 지점도 줄어든다. |

## 2025년 10월 · 1.0에서 안정화된 것과 옮겨 간 것

[1.0.0](https://pypi.org/project/langgraph/1.0.0/)은 10월 17일에 배포됐고 [두 프로젝트의 공동 발표](https://blog.langchain.com/langchain-langgraph-1dot0/)는 22일이었다. [LangGraph 1.0 안내](https://docs.langchain.com/oss/python/releases/langgraph-v1)는 장기 실행과 상태 복구를 담당하는 기존 기반을 안정화했다. 0.x에서 사용하던 `StateGraph`와 체크포인터 조합을 계속 쓸 수 있었다.

반면 [1.0 이전 가이드](https://docs.langchain.com/oss/python/migrate/langgraph-v1)는 `create_react_agent`와 `MessageGraph`에 사용 중단을 예고했다. 모델과 도구의 일반적인 반복 실행은 LangChain의 `create_agent`로 만들고, 실행 순서와 상태 병합을 직접 정해야 할 때는 LangGraph의 `StateGraph`를 쓰는 역할 분담이다. `create_agent` 내부에서도 LangGraph가 실행을 맡는다.

## 2026년 · 1.1에서 1.3.6까지 출력과 복구가 바뀌다

### 1.1 · 반환 형식을 선택할 수 있게 됐다

[1.1.0](https://github.com/langchain-ai/langgraph/releases/tag/1.1.0)(3월 10일)은 `version="v2"`를 선택할 수 있게 했다. 기존 `invoke` 결과에서 `__interrupt__` 키를 찾던 코드는 `GraphOutput.value`와 `GraphOutput.interrupts`를 따로 읽을 수 있다. `stream`의 각 조각에는 종류를 나타내는 `type`, 하위 그래프 경로인 `ns`, 실제 값인 `data`가 들어간다. [v2의 도입](https://docs.langchain.com/oss/python/langgraph/streaming)은 기존 호출의 반환 형식을 일괄 변경한 사건이 아니다.

### 같은 변경분을 두 형식으로 읽기
{: #stream}

문자열의 길이만 갱신하는 그래프로 기본 스트림과 v2를 비교한다. 이 실습에서는 반환 형식을 바꾸는 옵션과 전체 상태를 읽는 방법을 구분한다.

**stream.py** · new

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    text: str
    n: int

g = StateGraph(State)
g.add_node("size", lambda s: {"n": len(s["text"])})
g.add_edge(START, "size")
g.add_edge("size", END)
app = g.compile()
q = {"text": "강의", "n": 0}
print(list(app.stream(q, stream_mode="updates")))
print(list(app.stream(q, stream_mode="updates", version="v2")))
print(app.invoke(q, version="v2").value)
```

```text
[{'size': {'n': 2}}]
[{'type': 'updates', 'ns': (), 'data': {'size': {'n': 2}}}]
{'text': '강의', 'n': 2}
```

첫 줄의 값이 둘째 줄의 `data`에 그대로 들어갔다. `ns`가 빈 튜플인 것은 루트 그래프의 이벤트이기 때문이다. 변경분에는 원문이 없어도 마지막 줄의 전체 상태에는 남아 있다. 화면에서 변경분으로 전체 상태를 덮으면 원문을 잃는다.

**두 번째 호출의 모드를 `values`로 바꾸면?** 초기 상태와 검사 뒤 상태가 차례로 나온다. 각각의 `data`에는 원문과 길이가 있고, 길이는 0에서 2가 된다. v2는 이벤트의 포장 형식을, 모드는 그 안에 넣을 내용을 결정한다.

### 1.2 · 실패한 노드와 긴 대화를 다루다

[1.2.0](https://github.com/langchain-ai/langgraph/releases/tag/1.2.0)(5월 12일)은 비동기 노드별 시간 제한, 재시도가 끝난 뒤 호출할 `error_handler`와 노드 기본 정책을 제공했다. [실패 처리](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)를 각 노드에 붙이면 일시적인 조회 오류와 대기 시간이 끝난 작업을 서로 다른 경로로 보낼 수 있다.

이때 도입된 베타 [DeltaChannel](https://docs.langchain.com/oss/python/langgraph/pregel#deltachannel)은 긴 대화의 누적 상태 전체를 매번 저장하는 비용을 줄이기 위해 변경분을 기록한다. 복원 과정에서 변경분을 다시 합치므로 병합 함수가 동일한 입력에서 동일한 결과를 내야 한다. [1.2.20](https://github.com/langchain-ai/langgraph/releases/tag/1.2.20)은 한 작업 안의 여러 `interrupt` 호출에 각각 ID를 부여했다. 한 노드에서 질문을 두 번 하더라도 응답을 구분할 수 있게 됐다.

### 1.3 · 메시지 ID와 채널 전환을 다듬다

[1.3.0](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0)(12월 8일)은 Python 3.10 지원을 종료했다. [공식 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)에 따르면 루트 그래프의 입력 메시지에 ID가 없고 `configurable["run_id"]`가 UUID이면 실행 ID와 채널, 순번으로 메시지 ID를 계산한다. 추적용 최상위 `run_id`는 이 계산에 쓰이지 않는다. 계산한 ID가 이미 스레드에 있으면 무작위 ID를 사용한다.

| 패치 | 대화 기록에 생긴 변화 |
|---|---|
| [1.3.2](https://github.com/langchain-ai/langgraph/releases/tag/1.3.2) | `TranscriptChannel`을 추가하고 그래프 실행기에 연결했다. |
| [1.3.3](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3) | 해당 채널을 쓰는 한 스레드에서 두 실행이 모두 끝나도록 수정했다. |
| [1.3.6](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) · 12월 22일 | 이 채널로 바꾸거나 되돌릴 때 기존 메시지가 보존되도록 수정했다. 항목별 검색 텍스트도 지정할 수 있다. |

## 미들웨어로 충분할 때와 그래프를 바꿀 때

한 번의 모델 호출이 시간 초과로 실패했고 같은 입력으로 한 번 더 시도하고 싶다면 [LangChain의 재시도 미들웨어](/tech%20briefing/langchain-v1/#retry)가 적합하다. 반면 응답 자체는 정상이지만 검색 점수가 낮아 질문을 다시 쓰고 두 검색기의 결과를 합쳐야 한다면 다음 단계와 상태 병합 규칙을 직접 설계해야 한다. 이때는 첫 두 실습의 조건부 간선과 리듀서를 함께 쓴다.

## 예전 기능은 지금 무엇으로 바뀌었을까?

[0.5 릴리스](https://github.com/langchain-ai/langgraph/releases/tag/0.5.0), [0.6 릴리스](https://github.com/langchain-ai/langgraph/releases/tag/0.6.0), [1.x 이전 가이드](https://docs.langchain.com/oss/python/migrate/langgraph-v1)에 나온 변경을 구분하면 다음과 같다.

| 예전 기능 | 변경 시점과 상태 | 현재 대안 또는 소속 |
|---|---|---|
| MemorySaver | 0.2 배포 분리 | `langgraph-checkpoint`의 메모리 저장소 |
| prebuilt 모듈 | 0.3 별도 배포 | `langgraph-prebuilt`가 기본 설치됨 |
| Graph | 0.5 공개 경로에서 제거 | `StateGraph` |
| input / output | 0.5 사용 중단 예고 | `input_schema`와 `output_schema` |
| config_schema | 0.6 사용 중단 예고 | `context_schema` |
| Interrupt의 when·ns·resumable | 0.6 속성 제거 | 중단 식별은 `id`로 처리 |
| MessageGraph | 1.0 사용 중단 예고 | `messages` 필드를 둔 `StateGraph` |
| create_react_agent | 1.0 사용 중단 예고 | [LangChain의 create_agent](/tech%20briefing/langchain-v1/) |
| 노드 전후 중단점 | 계속 지원 | 정적 중단점과 동적 `interrupt`를 구분해 사용 |
