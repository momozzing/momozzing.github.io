---
date: 2026-12-28 10:01:00 +0900
title: "LangGraph의 역사 — Python 0.0.8에서 1.3.6까지"
excerpt: "초기 순환 그래프에서 상태 저장, 중단과 재개, 하위 그래프와 실행 제어까지 LangGraph가 확장된 과정을 살펴본다."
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

LangGraph의 첫 Python 배포 기록은 2024년 1월 8일의 [0.0.8](https://pypi.org/project/langgraph/0.0.8/)이다. 이 버전은 철회됐고 같은 날 [0.0.9](https://pypi.org/project/langgraph/0.0.9/)가 올라왔다. [공식 소개 글](https://blog.langchain.com/langgraph/)은 1월 17일에 나왔다. 처음부터 그래프를 만드는 코드와 실행 상태를 저장하는 코드가 함께 있었다.

[LangChain의 LCEL](/tech%20briefing/langchain-v1/)로는 검색 결과를 모델에 보내고 응답을 파싱하는 순서를 간결하게 표현할 수 있었다. 하지만 결과가 부족하면 검색으로 돌아가고, 도중에 사람의 판단이 필요하면 기다려야 하는 흐름도 있다. LangGraph의 역사는 **다음에 실행할 단계와 그때 필요한 상태를 어떻게 표현할 것인가**라는 질문에서 시작한다.

## 전체 연표

| Python 버전 | 실행을 제어하는 단위 |
|---|---|
| [0.0.x](https://pypi.org/project/langgraph/0.0.8/) · 2024년 1월 | 조건에 따라 이전 노드로 돌아가는 그래프와 공유 상태가 등장했다. |
| [0.1](https://pypi.org/project/langgraph/0.1.1/) → [0.2](https://github.com/langchain-ai/langgraph/releases/tag/0.2.0) · 2024년 | 병렬 작업과 상태 병합, 저장소 분리, 하위 그래프 관찰과 동적 중단이 자리 잡았다. |
| [0.3](https://github.com/langchain-ai/langgraph/releases/tag/0.3.1) → [0.6](https://github.com/langchain-ai/langgraph/releases/tag/0.6.0) · 2025년 | 사전 구성 에이전트를 분리하고 재개 대상, 상태 스키마, 저장 시점을 더 명시적으로 정했다. |
| [1.0](https://pypi.org/project/langgraph/1.0.0/) → [1.3.6](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) | 안정판 전환 후 출력 형식과 실패 복구, 장기 대화 저장 방식이 바뀌었다. |

날짜는 [PyPI 배포 이력](https://pypi.org/project/langgraph/#history)의 UTC 업로드일이다. 2026년 12월 28일 한국 시간에 확인한 최신 정식판은 [1.3.6](https://pypi.org/project/langgraph/1.3.6/)이다. 아래 초기 버전의 숫자는 실제 배포 파일에서 기능을 확인할 수 있는 지점이다.

## 2024년 1월 · 0.0.x에서 Graph와 StateGraph가 맡은 일

[0.0.8 배포 파일](https://pypi.org/project/langgraph/0.0.8/#files)의 `Graph`는 `add_node`로 작업을 등록하고 `add_edge`로 순서를 정했다. `add_conditional_edges`에 분기 함수를 주면 결과를 보고 종료하거나 앞 단계로 돌아갈 수 있었다. `compile()`은 이 구조를 실행하는 `Pregel` 객체를 만들었다.

같은 배포판의 `MemorySaver`는 `thread_id`별로 체크포인트를 보관했다. 당시 `Graph.compile()`은 인자를 받지 않았다. 저장 클래스가 이미 존재했다는 사실과 지금처럼 그래프를 컴파일할 때 저장소를 꽂을 수 있었다는 말은 구분해야 한다.

1월 27일 [0.0.20](https://pypi.org/project/langgraph/0.0.20/#files)에는 `StateGraph(schema)`와 `compile(checkpointer=…)`가 있다. 노드마다 필요한 값을 다음 노드에 모두 넘기는 대신 공통 상태에서 읽고 변경할 필드만 돌려줄 수 있었다. `MessageGraph`는 이 구조를 메시지 목록에 특화했다. 모델이 내놓은 도구 호출과 도구의 결과를 같은 목록에 쌓는 흐름에 잘 맞았다.

## 2024년 6월 · 0.0 후반과 0.1의 병렬 실행

문서 다섯 건을 요약하고 하나로 합친다고 하자. 대상 문서 수가 매번 달라지면 정적 간선만으로는 작업 수를 미리 정하기 어렵다. [0.0.69](https://pypi.org/project/langgraph/0.0.69/#files)(6월 14일)에 이미 있던 `Send`는 조건 분기에서 문서별 입력을 만들어 같은 노드에 여러 작업을 보낼 수 있게 했다. 결과를 모을 필드에는 두 값을 어떻게 합칠지 정하는 리듀서를 지정한다.

[0.1.1](https://pypi.org/project/langgraph/0.1.1/#files)(6월 22일)의 `StateGraph`는 채널을 상태 필드에 직접 지정할 수 있었고, 실행 중에만 쓰는 `Context`와 관리 대상 값은 출력 채널에서 제외했다. 병렬 작업에 필요한 자원과 최종 응답으로 내보낼 데이터를 구분할 수 있게 된 것이다.

이 시기에 `langgraph.prebuilt.create_react_agent`와 `ToolNode`도 이미 제공됐다. 전자는 모델과 도구를 번갈아 실행하는 그래프를 조립했고 후자는 도구 호출을 실행했다. 직접 그래프를 만드는 경우에도 `interrupt_before`와 `interrupt_after`로 특정 노드 전후에 멈출 수 있었다. 중단 지점은 그래프를 구성할 때 정했다.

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
