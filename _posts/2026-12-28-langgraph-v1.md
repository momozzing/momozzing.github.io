---
date: 2026-12-28 10:01:00 +0900
title: "LangGraph 1.0.0부터 1.3.6까지, 예약 승인을 받으면 어디서 다시 시작할까?"
excerpt: "승인 한 번에 확인 노드가 두 번 실행되는 이유를 살펴보고 체크포인트와 메시지 보존을 시험하는 방법을 정리한다."
categories: [Tech Briefing]
tags: [LangChain, LangGraph, Python]
toc: false
---

오후 2시 예약을 요청했다. 챗봇이 “예약할까요?”라고 물었고 사용자는 한 번만 승인했다. 그런데 확인 노드의 로그는 두 줄이다. 첫 줄을 찍는 자리에 결제 요청이 있었다면 어떻게 됐을까?

[LangChain 편](/tech%20briefing/langchain-v1/)에서는 모델과 도구 사이에서 무엇을 가릴지 결정했다. 여기서는 LangGraph로 승인 전후의 상태를 직접 다룬다. 2026년 12월 28일 한국 시간 기준 [PyPI](https://pypi.org/project/langgraph/#history)와 [GitHub](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6)에서 시험판과 철회 버전을 제외한 Python 최신판은 1.3.6이다. 배포일은 UTC로 적었다.

## 1.0에서 이미 가능했던 일은 무엇일까?

[1.0.0 파일](https://pypi.org/project/langgraph/1.0.0/#files)은 2025년 10월 17일 올라왔고 [공동 발표](https://blog.langchain.com/langchain-langgraph-1dot0/)는 22일이었다. [1.0 안내](https://docs.langchain.com/oss/python/releases/langgraph-v1)는 기존 그래프 실행과 상태 저장을 안정화한 릴리스로 설명한다. [이전 가이드](https://docs.langchain.com/oss/python/migrate/langgraph-v1)에서 사용 중단을 예고한 `create_react_agent`의 대안은 LangChain의 `create_agent`다. 승인 절차를 직접 조립할 때는 계속 `StateGraph`를 쓴다.

[체크포인트](https://docs.langchain.com/oss/python/langgraph/persistence)는 실행 단계별 상태를 보관한다. `thread_id`로 예약 대화를 구별하고 같은 ID로 재개한다. [interrupt](https://docs.langchain.com/oss/python/langgraph/interrupts)는 질문을 호출자에게 돌려주고, 재개할 때는 노드 첫 줄부터 실행해 해당 호출에 재개 값을 돌려준다.

## 승인 전후에 무엇이 두 번 실행될까?

Python 3.13.14의 별도 환경에서 아래 두 조합을 사용했다. 양쪽 모두 `langchain-core==1.9.7`이다. 예제는 모델 없이 실행된다.

| 환경 | LangGraph / LangChain | langgraph-checkpoint |
|---|---|---|
| 이전 | 1.0.0 / 1.0.0 | 2.1.2 |
| 현재 | 1.3.6 / 1.7.1 | 4.4.2 |

먼저 두 환경에 같은 그래프를 정의한다. `InMemorySaver`는 이 프로세스 안에서만 상태를 유지한다.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command, interrupt
from langgraph.checkpoint.memory import InMemorySaver

class Booking(TypedDict):
    slot: str
    approved: bool

def confirm(state):
    print("확인", state["slot"])
    return {"approved": interrupt("예약할까요?")}

g = StateGraph(Booking)
g.add_node("confirm", confirm)
g.add_edge(START, "confirm")
g.add_edge("confirm", END)
app = g.compile(checkpointer=InMemorySaver())
cfg = {"configurable": {"thread_id": "demo"}}
q = {"slot": "14시", "approved": False}
yes = Command(resume=True)
```

1.0.0에서는 반환 딕셔너리에서 중단 정보와 상태를 꺼냈다.

```python
print(app.invoke(q, cfg)["__interrupt__"][0].value)
print(app.invoke(yes, cfg)["approved"])
```

1.3.6에서는 [1.1.0](https://github.com/langchain-ai/langgraph/releases/tag/1.1.0)부터 선택할 수 있는 v2를 명시했다. `GraphOutput`에서 중단 목록과 상태 값의 자리가 분리된다.

```python
print(app.invoke(q, cfg, version="v2").interrupts[0].value)
print(app.invoke(yes, cfg, version="v2").value["approved"])
```

두 환경의 표준 출력은 같았다.

```text
확인 14시
예약할까요?
확인 14시
True
```

첫 번째 확인은 질문을 만들 때, 두 번째 확인은 `Command(resume=True)`가 들어왔을 때 찍혔다. 두 번째 실행에서 `interrupt`가 True를 반환해 `approved`가 바뀌었다. 거절도 정상적인 재개다. False를 받으면 예약을 생성하지 않는 경로로 보내야 한다.

실제 예약 요청은 승인된 경우에만 다음 노드가 수행하게 분리한다. 그 노드도 외부 요청 성공 직후 저장에 실패하면 다시 실행될 수 있다. 예약 의도마다 고정한 요청 키를 보내고 중복 호출 시 기존 결과가 돌아오는지 시험한다.

## 1.1에서 1.3까지 어떤 코드가 달라질까?

[공식 변경 기록](https://docs.langchain.com/oss/python/releases/changelog)을 실행 순서에 맞춰 읽어 보자. 아래 날짜는 모두 2026년이다.

| 버전·월일 | 챗봇이 확인할 동작 |
|---|---|
| [1.1.0](https://github.com/langchain-ai/langgraph/releases/tag/1.1.0) 03/10 | `stream(version="v2")`의 각 조각은 `type`, `ns`, `data`를 갖는다. 모드와 하위 그래프 위치를 먼저 보고 데이터를 해석한다. |
| [1.2.0](https://github.com/langchain-ai/langgraph/releases/tag/1.2.0) 05/12 | 노드별 시간 제한과 `error_handler`, 기본 정책 설정이 추가됐다. 장기 대화는 베타 `DeltaChannel`을 선택할 수 있다. |
| [1.2.20](https://github.com/langchain-ai/langgraph/releases/tag/1.2.20) | 한 작업 안의 여러 `interrupt` 호출이 각각 ID를 갖는다. 시간 변경과 취소를 따로 물었다면 응답도 ID별로 연결한다. |
| [1.3.0](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0) 12/08 | Python 3.10 지원 종료. 조건에 따라 입력 메시지 ID를 미리 계산할 수 있다. |
| [1.3.2](https://github.com/langchain-ai/langgraph/releases/tag/1.3.2) → [1.3.3](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3) | `TranscriptChannel`을 실행기에 연결하고 같은 스레드에서 두 실행이 모두 완료되도록 수정했다. |
| [1.3.6](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) 12/22 | `TranscriptChannel`로 바꾸거나 되돌릴 때 기존 메시지를 보존하도록 수정했다. 항목별 검색 텍스트도 지정할 수 있다. |

[스트리밍 안내](https://docs.langchain.com/oss/python/langgraph/streaming)에서 `updates`는 노드가 쓴 변경분이고 `values`는 그 단계의 전체 상태다. 예제에서 확인 노드가 쓴 값은 `approved` 하나다. 화면이 매번 변경분으로 상태 전체를 교체하면 14시라는 정보가 사라진다. v2는 전달 형식을 통일해도 두 모드의 의미까지 같게 만들지는 않는다. 1.2의 실험적 이벤트 스트림 v3와도 구분해야 한다.

## 조회가 느리거나 대화가 길어지면 무엇을 저장할까?

[1.2의 장애 처리](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)에서 노드 시간 제한은 비동기 노드에 적용한다. 좌석 조회에 재시도 정책을 붙였다면 시도가 소진된 뒤 오류 처리기로 넘어간다. 사용자의 승인 대기와 외부 조회 지연을 구분해야 상담 중인 예약을 실패로 표시하지 않는다.

[DeltaChannel](https://docs.langchain.com/oss/python/langgraph/pregel#deltachannel)은 매 단계 누적 대화 전체를 쓰는 비용을 줄이기 위해 변경분을 저장한다. 복원할 때 다시 합치므로 저장 크기와 재개 시간을 함께 비교한다. 합치는 함수 안에서 현재 시각이나 무작위 ID를 만들면 같은 변경분을 다시 읽어도 결과가 달라질 수 있다.

[1.3의 입력 ID 규칙](https://docs.langchain.com/oss/python/releases/changelog)은 루트 그래프 입력에 적용된다. `configurable["run_id"]`가 UUID일 때 ID가 없거나 빈 메시지에 실행 ID와 채널, 순번으로 계산한 UUID를 부여한다. 단, 계산한 ID가 이미 스레드에 있으면 무작위 ID를 쓴다. 추적용 최상위 `run_id`는 이 계산에 쓰이지 않는다. [add_messages](https://docs.langchain.com/oss/python/langgraph/graph-api#messagesstate)는 같은 ID의 메시지를 갱신하므로 재전송 시험에서 대화 길이와 본문을 모두 비교하자. 메시지 ID가 같아도 외부 예약 서비스의 중복 방지는 별도로 필요하다.

## 기존 예약을 남겨 둔 채 올려도 될까?

1. [이전 패키지](https://pypi.org/pypi/langgraph/1.0.0/json)는 체크포인트 패키지 2.1 이상 3 미만, [현재 패키지](https://pypi.org/pypi/langgraph/1.3.6/json)는 4.4.2 이상 5 미만을 요구한다. Python 3.11 이상에서 저장소 어댑터까지 함께 설치하고 `pip check`로 의존성을 검사한다.
2. 저장소 복제본에 승인 대기 중인 스레드를 남긴다. 새 프로세스에서 같은 스레드의 질문과 시간을 읽고 승인·거절을 각각 시험한다. 노드 이름을 바꿨다면 이전 실행이 이동할 목적지도 확인한다.
3. 채널을 바꾸기 전후에 메시지 수, 순서, ID와 본문을 대조한다. 되돌리는 경로까지 확인한 뒤 전환한다.

위 실험은 버전마다 새 메모리 저장소에서 중단과 재개를 확인했다. 영구 저장소의 버전 간 이전이나 프로세스 재시작은 별도 시험이 필요하다.
