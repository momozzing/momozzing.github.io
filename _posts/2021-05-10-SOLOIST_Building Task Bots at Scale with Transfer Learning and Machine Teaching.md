---
title:  "[paper review] SOLOIST: Building Task Bots at Scale with Transfer Learning and Machine Teaching"
excerpt: "예약 챗봇이 ‘가격이 싼 곳’을 물었는데 비싼 식당을 내놓았다면 어느 정보를 수정해야 할까? SOLOIST는 대화 상태와 응답을 함께 학습하고, 사람이 실패한 대화를 고쳐서 다시 학습 사례로 넣는 과정까지 제안한다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - soloist
  - TOD
  - Dialog system
last_modified_at: 2021-05-10T08:06:00-05:00
mathjax: true
field: dialog
header:
  image: /assets/images/paper-2021-05-10/f2-p5.png
  teaser: /assets/images/paper-2021-05-10/f2-p5.png
  image_description: "Figure 2 · 대화 로그를 고쳐 학습 예시로 만드는 머신 티칭 절차"
  caption: "[원문 Figure 2 · PDF 5쪽](https://arxiv.org/pdf/2005.05298v4#page=5)"
---

[원문 PDF · 2005.05298v4](https://arxiv.org/pdf/2005.05298v4)

## **1. Introduction**

예약 챗봇이 ‘가격이 싼 곳’을 물었는데 비싼 식당을 내놓았다면 어느 정보를 수정해야 할까? SOLOIST는 대화 상태와 응답을 함께 학습하고, 사람이 실패한 대화를 고쳐서 다시 학습 사례로 넣는 과정까지 제안한다.

## **2. SOLOIST**

### 한 턴의 상태와 응답을 함께 학습하기

<span id="한-턴에-남는-기록"></span><span id="introduction"></span><span id="architecture"></span>사용자가 말한 내용에서 조건을 추출하고, 데이터베이스를 조회한 다음, 결과를 바탕으로 답을 만든다. 이때 대화 이력과 상태, 조회 결과, 응답을 같은 형식으로 연결하면 한 모델로 여러 도메인의 예시를 읽을 수 있다.

![Figure 1 · 모듈별로 나뉜 대화 처리 과정과 SOLOIST의 학습 단위](https://momozzing.github.io/assets/images/paper-2021-05-10/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2005.05298v4#page=2) — 모듈별로 나뉜 대화 처리 과정과 SOLOIST의 학습 단위.*

모델은 다음 토큰을 예측하면서 대화 상태도 생성한다. 여기에 서로 맞지 않는 상태나 답변을 섞은 예시를 구별하는 대조 학습을 더한다. 문장이 자연스러워도 사용자가 지정한 가격대와 다르면 낮은 점수를 받아야 한다.

### 실패한 대화에서 운영자가 고치는 부분

<span id="사람이-개입할-지점"></span><span id="data"></span>운영자는 실패한 대화에서 잘못 추출한 조건과 수정할 응답을 찾는다. 가격대를 잘못 읽었으면 상태를, 검색 결과가 맞는데 엉뚱한 곳을 소개했다면 응답을 바꾼다. 이렇게 바꾼 대화를 학습에 되돌려 보낸다.

![Figure 2 · 대화 로그를 고쳐 학습 예시로 만드는 머신 티칭 절차](https://momozzing.github.io/assets/images/paper-2021-05-10/f2-p5.png)

*[원문 Figure 2 · PDF 5쪽](https://arxiv.org/pdf/2005.05298v4#page=5) — 대화 로그를 고쳐 학습 예시로 만드는 머신 티칭 절차.*

## **3. Experiments**

### 대화에서 사용자의 요청을 끝까지 처리했을까

<span id="과제에-따라-달라진-효과"></span><span id="experiments"></span><span id="conclusion"></span>MultiWOZ에서 Inform은 85.5, Success는 72.9, BLEU는 16.54다. 앞 두 값의 평균에 BLEU를 더한 종합 점수는 95.74다. 예약에 필요한 정보를 빠뜨린 이유는 종합 점수만으로 알기 어려워 Success를 함께 본다.

![Table 3 · 대화의 성과와 생성한 문장의 유사도를 나누어 본 실험](https://momozzing.github.io/assets/images/paper-2021-05-10/t3-p7.png)

*[원문 Table 3 · PDF 7쪽](https://arxiv.org/pdf/2005.05298v4#page=7) — 대화의 성과와 생성한 문장의 유사도를 나누어 본 실험.*

### 예시가 적은 은행 문의 분류에도 통할까

다른 과제로 옮기면 순서가 바뀐다. Banking77에서 의도별 예시 10개를 사용한 실험의 SOLOIST 점수는 78.73으로 비교 모델의 85.19보다 낮았다. 업무에 맞게 도입하려면 여러 턴에 걸친 조건 유지와 짧은 문의의 의도 분류를 따로 시험하는 편이 좋겠다.

## **4. Related Work**

목적 지향 대화 연구에서는 사용자의 조건을 기록하는 방법과 답변을 만드는 방법을 따로 발전시켜 왔다. SOLOIST는 여러 업무의 대화에서 공통으로 나타나는 상태와 응답의 관계를 먼저 익히고, 새 업무에 맞춰 예시를 보태는 전이 학습을 택했다.

## **5. Conclusion**

새 업무에서 필요한 예시를 찾을 때는 모델이 실패한 대화 한 턴을 다시 읽어 볼 수 있다. 잘못 기록한 조건을 고친 경우와 답변만 고친 경우를 구분하면, 사람이 가르친 내용이 어디에 반영됐는지 다음 대화에서 확인하기 쉽다.
