---
date: 2026-12-23 08:00:00 +0900
title: "챗봇이 답을 쓰는 도중에 슬라이더를 움직이면 어떻게 될까?"
excerpt: "두 도시의 날씨를 비교하는 화면부터 입력 상태를 지키는 런타임까지, OpenAI의 Intelligent UI를 살펴보고 회의실 예약에 적용할 실험을 제안한다."
categories: [Tech Briefing]
tags: [ChatGPT, UI, Streaming, MCP]
toc: false
header:
  image: /assets/images/briefings/render.png
  teaser: /assets/images/briefings/render.png
  image_description: "모델의 출력을 서버가 컴파일하고 클라이언트가 화면과 입력을 갱신하는 과정"
  caption: "모델의 출력을 서버가 컴파일하고 클라이언트가 화면과 입력을 갱신하는 과정 · [OpenAI, How ChatGPT renders an answer](https://openai.com/index/how-we-built-intelligent-ui/)"
---

<style>
.archive__item-teaser img[src*="/assets/images/briefings/"] {display: block; max-height: inherit; object-fit: contain;}
.page__hero {max-width: 960px; margin-inline: auto;}
.page__hero .page__hero-caption {position: static; display: block; opacity: 1; background: transparent; color: inherit; text-align: center;}
.page__hero .page__hero-caption a {color: inherit; text-decoration: underline;}
</style>

“일요일에 시애틀과 포틀랜드 중 어디서 아침 산책을 하는 게 좋을까?” 두 도시의 주간 예보를 한 장씩 받으면 각 카드에서 일요일을 찾고, 아침 안개가 언제 걷히는지도 따로 살펴야 한다.

[OpenAI가 2026년 12월 18일 공개한 How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui/)에는 두 도시의 일요일 날씨를 비교해 달라는 예시가 나온다. 기존 카드는 도시별로 일주일을 보여 준다. Intelligent UI는 두 도시의 기온과 강수 확률, 햇볕이 좋은 시간대를 나란히 놓는다. 예시에서 포틀랜드는 오전 9시부터, 시애틀은 오후 1시부터 해가 좋다. 아침 산책을 계획한다면 최고 기온이 3°F 차이 난다는 사실보다 이 시간 차이가 더 유용하다.

## 비교할 항목은 질문에 따라 달라진다

미리 만든 카드는 모델이 도시 이름 같은 인자만 채우면 돼서 빠르다. 다만 카드에 어떤 항목을 어떤 순서로 보여 줄지는 이미 정해져 있다. 모델이 HTML을 직접 쓰면 배치를 자유롭게 바꿀 수 있지만 스타일과 동작까지 매번 토큰으로 기술해야 한다. OpenAI는 모바일에서 여러 WebView를 열었을 때 앱이 종료되는 일도 있었다고 설명한다.

<figure>
  <a href="/assets/images/briefings/formats.png"><img src="/assets/images/briefings/formats.png" alt="표현력, 요청 범위, 응답 속도, 네이티브 렌더링, 스트리밍에 대한 네 가지 응답 형식의 정성 비교"></a>
  <figcaption>표현력, 요청 범위, 응답 속도, 네이티브 렌더링, 스트리밍에 대한 네 가지 응답 형식의 정성 비교 · <a href="https://openai.com/index/how-we-built-intelligent-ui/">OpenAI, Moving beyond Markdown</a></figcaption>
</figure>

OpenAI는 Markdown으로 설명을 쓰고 JSX로 기본 컴포넌트를 조합하며 JavaScript로 동작을 정의하는 형식을 만들었다. 예를 들어 두 도시를 나란히 배치하는 결정은 모델이 내리고, 글자와 간격 같은 기본 스타일은 컴포넌트가 제공한다.

## 답변이 이어져도 슬라이더가 돌아가지 않는 이유

서버 컴파일러는 토큰이 들어오는 동안 실행 가능한 부분부터 JavaScript 프로그램으로 변환한다. 클라이언트 런타임이 격리된 환경에서 이를 실행하고 플랫폼별 네이티브 렌더러가 화면에 표시한다. 이때 모델의 출력과 사용자의 입력은 동시에 도착할 수 있다.

가령 일몰 방향을 보여 주는 화면에서 사용자가 날짜 슬라이더를 6월에서 9월로 옮겼다고 하자. 뒤늦게 설명 문단이 도착할 때마다 화면을 처음부터 만들면 슬라이더가 6월로 돌아간다. 런타임은 새 프로그램에서도 **같은 컴포넌트를 식별하고 그 상태를 이어받는다.** 덕분에 설명이 추가돼도 사용자가 고른 9월이 유지된다.

## 서버 CPU 사용량은 어떤 조건에서 줄었을까?

OpenAI의 초기 부하 테스트에서는 새 응답 처리 기능을 켰을 때 시험한 모든 워크로드에서 서버 CPU 사용량이 기존의 두 배를 넘었다. 엔지니어들은 Codex로 여러 구간을 병렬 분석하고 수십 건을 최적화했다. 출시 시점에 한 자릿수 초반 퍼센트로 낮아진 값은 **기존 처리 방식 대비 추가 CPU 비용**이다.

원문에는 워크로드별 요청 수와 응답 지연 분포, 사용자의 과업 완료율이 없다. 이 결과만으로 다른 챗봇의 운영 비용이나 사용자가 체감할 속도를 예측하기는 어렵다. 실행 안전성도 따로 검증했다. OpenAI는 합성 데이터를 직접 관리하는 미끼 서버로 보내려는 자동화 레드팀 테스트를 반복하며 발견한 경로를 보완했다.

## 필자의 적용 제안 — 회의실을 고르는 일과 예약하는 일

다음은 챗봇에 적용해 볼 가상의 시나리오다.

> 내일 오후 2시부터 4시 사이에 한 시간 동안 여섯 명이 화상회의를 할 수 있는 방을 찾아줘. 가까운 곳이면 좋겠어.

1. 챗봇이 회의실 검색 MCP 도구로 빈 시간과 수용 인원, 화상 장비, 거리를 조회한다.
2. 모델은 미리 정의한 비교표와 시간 선택기를 JSON으로 조합한다. 사용자가 3시를 고르면 화면에서 해당 시간에 비는 방만 거리순으로 보여 준다.
3. 사용자가 방을 고르면 서버가 빈 시간과 예약 권한을 다시 확인한다. 그사이 방이 찼다면 선택한 시간을 유지한 채 다른 후보를 보여 준다.
4. 사용자가 방과 시간을 확인하고 예약을 누르면 서버가 인자를 검증한 뒤 예약 MCP 도구를 호출한다.

이 범위에서는 임의의 JavaScript를 실행할 필요가 없다. **시간을 바꾸면 후보 목록만 바뀌고, 예약은 사용자가 명시적으로 확정할 때만 실행된다.**

## 작은 실험 — 시간 변경 뒤에도 올바른 방을 고르는가

같은 회의실 데이터로 두 화면을 준비한다. A에서는 Markdown 표를 읽고 대화로 조건을 바꾼다. B에서는 JSON으로 구성한 비교표에서 시간과 필터를 직접 조작한다. 참가자마다 두 화면을 쓰는 순서를 바꿔 두 번째 시도에서 얻는 이점을 줄인다.

먼저 가까운 후보를 찾고, 시작 시간을 3시로 바꾸고, 화이트보드 조건을 추가한 뒤 최종 후보를 고르게 한다. 마지막 설명이 도착하기 전에 시간을 바꾸는 단계도 넣는다. 실제 예약은 실행하지 않는다.

정답은 모든 조건을 만족하는 가장 가까운 방으로 정한다. **올바른 선택률과 완료 시간**을 함께 보고, 추가 대화 횟수와 생성 토큰 수, 첫 화면 표시 시간, 선택이 초기화된 횟수도 기록한다. B에서는 전체 조작 중 모델을 다시 부르지 않고 처리한 비율을 따로 센다. 대화가 줄어도 첫 화면이 늦거나 선택을 반복해야 한다면 어느 단계에서 시간을 잃었는지 알 수 있다.
