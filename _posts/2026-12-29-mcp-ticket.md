---
date: 2026-12-29 08:00:00 +0900
title: "챗봇이 MCP로 티켓 상태를 바꿀 때 누구의 권한을 써야 할까?"
excerpt: "티켓을 읽을 수 있는 사람이 완료 처리까지 할 수 있을까? WEX의 MCP 게이트웨이를 통해 연결 동의와 변경 권한을 구분하는 방법을 살펴본다."
categories: [Tech Briefing]
author_profile: false
author: "밑바닥 챗봇연구소"
tags: [MCP, Amazon Bedrock AgentCore, OAuth, Jira]
header:
  image: /assets/images/briefings/ML-20428-1-1.png
  teaser: /assets/images/briefings/ML-20428-1-1.png
  image_description: "WEX에서 사람과 에이전트가 Okta 인증을 거쳐 서비스별 게이트웨이와 업무 시스템에 연결되는 구조"
  caption: "서비스별 게이트웨이와 자격 증명을 관리하는 AgentCore Identity의 관계 · 출처 [AWS, Figure 1](https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/)"
toc: false
toc_sticky: false
---

<style>
#footer > footer {overflow-x: auto;}
.page__hero {max-width: 960px; margin-inline: auto;}
.page__hero .page__hero-caption {position: static; display: block; opacity: 1; background: transparent; color: inherit; text-align: center;}
.page__hero .page__hero-caption a {color: inherit; text-decoration: underline;}
</style>

“방금 조회한 티켓을 완료로 바꿔 줘.” 챗봇이 요청을 정확히 이해했고 티켓 번호도 맞다. 그런데 요청자가 직접 Jira를 열었을 때는 완료 버튼을 누를 수 없다. 챗봇이 공용 계정으로 변경에 성공했다면, 대화창을 거치는 것만으로 권한이 늘어난 셈이다.

이런 요청에서는 **변경을 부탁한 사람의 권한으로 실행하고, 변경 이력에도 그 사람이 남아야 한다.** 이 두 조건을 어디에서 확인할 수 있을까?

## WEX가 게이트웨이에서 확인하는 것

AWS가 2026년 12월 28일 공개한 [How WEX built a shared, identity-aware MCP Gateway for people and agents with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/)에서 WEX는 여러 팀의 클라이언트가 공유하는 MCP 서비스를 소개했다. 위 그림의 가운데를 보면 Atlassian과 GitHub처럼 서비스 영역마다 게이트웨이가 따로 있다. 한쪽의 도구 목록이나 정책을 바꿔도 다른 쪽을 함께 배포할 필요가 없다.

사람을 대신하는 에이전트는 그 사람의 토큰을 MCP용 토큰으로 교환한다. 에이전트가 자기 책임으로 수행하는 작업에는 자체 Okta 신원을 쓴다. 게이트웨이는 도구 실행에 앞서 받은 토큰의 서명과 발급자, 수신 대상, 호출 클라이언트를 검증한다.

여기까지 확인한 것은 게이트웨이에 요청을 보낸 주체다. Jira가 받아들일 자격 증명은 별도로 필요하다. 아래 그림에서 4단계의 토큰 검증과 7단계의 자격 증명 요청 사이에 정책 평가가 들어가는 이유다. 게이트웨이는 누가 어떤 도구에 어떤 값을 보냈는지 평가하고, AgentCore Identity는 해당 주체가 대상 서비스에 쓸 자격 증명을 제공한다.

<figure>
  <a href="/assets/images/briefings/ML-20428-2-1.png"><img src="/assets/images/briefings/ML-20428-2-1.png" alt="게이트웨이의 토큰 검증과 Cedar 정책 평가, 최초 동의 안내, 대상 서비스 호출을 순서대로 보여 주는 흐름도"></a>
  <figcaption>처음 연결할 때는 동의 링크가 호출자에게 돌아가고, 연결 후에는 대상 서비스용 자격 증명으로 도구를 실행한다. 출처 · <a href="https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/">AWS, Figure 2</a></figcaption>
</figure>

Jira처럼 작업자를 구분해야 하는 서비스에서는 각 사람이 서비스 제공자별로 한 번 동의한다. 이후에는 보관된 토큰을 자동으로 갱신한다. WEX는 디렉터리 조회나 모니터링 같은 일부 읽기 전용 서비스에 한해 시스템이 관리하는 제한된 자격 증명을 쓴다. 이때도 호출자의 Okta 신원을 검증하고 기록한다.

## 운영 수치에서 알 수 있는 범위

2026년 12월 1일까지 90일 동안 운영 게이트웨이가 처리한 MCP 요청은 약 1,420만 건이었다. 그중 도구 호출은 약 99만 4천 건이었다. 만료된 토큰이나 잘못된 입력 등 클라이언트 오류는 **전체 요청의 약 2.6%**였다.

이 수치로 무단 변경을 얼마나 막았는지는 알 수 없다. WEX는 Cedar 정책의 판단을 먼저 로그에 남기고 서비스 영역별로 강제 적용을 켜는 중이라고 밝혔다. 정책이 거부로 판정한 건수와 실제 실행을 중단한 건수도 따로 측정해야 한다.

## 챗봇에 적용해 보기 — 완료 요청이 멈춘 두 가지 이유

다음은 가상의 티켓을 이용한 설계 제안이다. 요청자가 티켓을 조회한 뒤 완료 처리를 부탁했다고 하자. 챗봇은 실행이 멈춘 지점에 따라 다음 안내를 달리한다.

- **계정 연결 동의가 없다면** “티켓은 그대로입니다. Jira 계정을 연결해 주세요.”라고 안내하고 동의 링크를 보여 준다. 연결이 끝나면 같은 사람의 계정으로 현재 상태와 변경 가능 여부를 다시 확인한다.
- **연결은 됐지만 완료 권한이 없다면** “현재 계정으로는 이 티켓을 완료할 수 없습니다. 담당자에게 상태 변경을 요청해 주세요.”라고 안내한다. 동의 화면을 다시 띄워도 프로젝트 권한은 그대로다.

어느 경우에도 공용 계정으로 재시도하지 않는다. 특히 첫 번째 상황에서 연결이 끝났다는 메시지를 곧바로 완료 처리 성공으로 표시하면, 실제 티켓 상태와 대화 기록이 어긋난다.

## 같은 요청을 두 계정 방식으로 시험한다면

모의 Jira에 조회만 가능한 역할과 완료 처리도 가능한 역할을 만든다. 두 역할에 연결 동의 여부를 교차해 네 조건을 구성한다. 매번 동일한 초기 상태로 티켓을 복원하고 같은 문장을 입력한다. 한쪽은 완료 권한이 있는 모의 공용 계정으로, 다른 쪽은 요청자별 자격 증명으로 실행한다. 공용 계정 방식이 개인 동의를 건너뛴 경우도 기록한다.

성공 여부는 챗봇의 답변과 별개로 티켓을 다시 읽고 변경 이력을 대조해 판정한다.

- **무권한 변경률** — 완료 권한이 없는 요청 중 실제로 상태가 바뀐 비율
- **정상 성공률** — 동의와 권한을 모두 갖춘 요청 중 완료 상태에 도달한 비율
- **이력 일치율** — 실제 변경 중 이력의 작업자가 요청자와 일치한 비율
- **처리 지연** — 요청부터 결과 확인까지 걸린 시간의 중앙값과 95백분위수. 최초 동의 대기 시간은 따로 집계한다.
- **동의 중단률** — 동의 화면을 안내한 건 중 정해 둔 관찰 시간 안에 연결을 끝내지 못한 비율

무권한 변경이 한 건이라도 나오면 해당 호출의 실행 주체부터 확인한다. 반대로 모든 변경을 막아도 무권한 변경률은 0%가 된다. 그래서 정상 성공률과 이력 일치율을 함께 봐야 요청자가 할 수 있는 일을 챗봇도 그 사람의 이름으로 처리했는지 판단할 수 있다.
