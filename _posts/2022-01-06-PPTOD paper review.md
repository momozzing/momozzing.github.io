---
title:  "[paper review] Multi-Task Pre-Training for Plug-and-Play Task-Oriented Dialogue System"
excerpt: "[UBAR](/paper%20review/UBAR/)처럼 한 턴의 여러 결과를 순서대로 만들면 앞 단계가 끝나야 뒤 단계가 시작된다. PPTOD는 같은 대화 이력에 과제별 지시를 붙여, 필요한 결과를 따로 요청할 수 있게 설계했다."
categories:
  - Paper review
tags:
  - Paper review
  - NLP
  - TOD
  - Dialog system
  - Task-Oriented Dialog System
  - Deep learning

last_modified_at: 2022-01-06T08:06:00-05:00
mathjax: true
# classes: wide
toc: true
toc_sticky: true
field: dialog
header:
  image: /assets/images/paper-2022-01-06/f1-p2.png
  teaser: /assets/images/paper-2022-01-06/f1-p2.png
  image_description: "Figure 1 · 과제별 프롬프트를 사용한 대화 사전 학습과 하위 과제 적용"
  caption: "[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2109.14739v2#page=2)"
---

[원문 PDF · 2109.14739v2](https://arxiv.org/pdf/2109.14739v2)

## **1. Introduction**

<span id="introduction"></span>[UBAR](/paper%20review/UBAR/)처럼 한 턴의 여러 결과를 순서대로 만들면 앞 단계가 끝나야 뒤 단계가 시작된다. PPTOD는 같은 대화 이력에 과제별 지시를 붙여, 필요한 결과를 따로 요청할 수 있게 설계했다.

## **2. Related Work**

기존 대화 시스템은 사용자의 조건을 기록하고, 다음 행동을 고른 뒤, 그 행동을 문장으로 표현한다. 이 세 가지를 모두 텍스트로 표현하면 같은 언어 모델에 맡길 수 있다. 남는 문제는 한 과제의 답이 다른 과제를 푸는 데 꼭 필요한지다.

## **3. Methodology**

<div class="paper-anchor"><span id="t5-text-to-text-transfer-transformer"></span><span id="같은-대화에-다른-질문을-던지기"></span></div>

<span id="method"></span>‘토요일 저녁에 두 명이 갈 식당을 찾아 줘’에서 의도를 고르는 일, 검색 조건을 정리하는 일, 응답을 만드는 일은 서로 다른 출력을 요구한다. PPTOD는 이 작업들을 텍스트 생성으로 통일한다. 입력 앞의 과제별 프롬프트가 어떤 결과를 낼 차례인지 알려 준다.

![Figure 1 · 과제별 프롬프트를 사용한 대화 사전 학습과 하위 과제 적용](https://momozzing.github.io/assets/images/paper-2022-01-06/f1-p2.png)

*[원문 Figure 1 · PDF 2쪽](https://arxiv.org/pdf/2109.14739v2#page=2) — 과제별 프롬프트를 사용한 대화 사전 학습과 하위 과제 적용.*

T5-small, base, large를 출발점으로 여러 대화 과제를 학습한다. 준비된 문맥만으로 계산할 수 있는 출력은 병렬로 요청할 수 있다. 다만 실시간으로 좌석을 확인하는 서비스에서는 조회 결과가 도착하기 전까지 예약 가능 여부를 확답할 수 없다.

## **4. Experiments**

### 모델이 클수록 대화 성공률도 높아질까

<span id="experiments"></span><span id="모델-크기와-성능이-나란히-가지-않았다"></span><span id="relative-position-encoding"></span>MultiWOZ 2.0 종합 점수는 small 101.44, base 102.92, large 97.56이다. 2.1에서도 base 102.26이 large 98.28보다 높다. 표의 UBAR 94.27은 PPTOD 저자들이 공개 모델로 다시 평가한 값이고 정답 상태 이력을 사용하는 조건이다. UBAR 논문의 105.1과 나란히 놓기 전에 입력 이력을 확인해야 한다.

![Table 2 · 모델 크기와 평가 이력의 조건을 함께 확인할 수 있는 전체 데이터 실험](https://momozzing.github.io/assets/images/paper-2022-01-06/t2-p5.png)

*[원문 Table 2 · PDF 5쪽](https://arxiv.org/pdf/2109.14739v2#page=5) — 모델 크기와 평가 이력의 조건을 함께 확인할 수 있는 전체 데이터 실험.*

### 학습 데이터 비율을 바꾼 실험

<span id="대화를-얼마나-모아야-할까"></span><span id="conclusion"></span>MultiWOZ 학습 데이터의 1%를 썼을 때 base의 종합 점수는 76.41, 5%에서는 86.55, 20%에서는 95.32다. 1% 조건에서 Success는 52.44에 그친다. 초기 데모라면 어떤 정보를 자주 빠뜨리는지부터 확인하고 그 유형의 대화를 더 수집하겠다.

![Table 3 · 대화 학습 데이터 비율을 바꿨을 때의 Inform, Success, BLEU와 종합 점수](https://momozzing.github.io/assets/images/paper-2022-01-06/t3-p5.png)

*[원문 Table 3 · PDF 5쪽](https://arxiv.org/pdf/2109.14739v2#page=5) — 대화 학습 데이터 비율을 바꿨을 때의 Inform, Success, BLEU와 종합 점수.*

## **5. Further Analysis**

저자들은 대화 과제용 사전 학습을 거치지 않은 T5-small로 생성 순서와 DB 조회의 영향을 따로 비교했다. DB를 조회할 때는 먼저 대화 상태를 예측하고 조회 결과를 받아야 한다. 그다음에는 행동 선택과 응답 생성을 병렬로 실행할 수 있다.

## **6. Conclusion**

PPTOD에서는 같은 대화에 어떤 지시를 붙이는지에 따라 모델이 내놓는 결과가 달라진다. 한 번의 요청에서 여러 출력을 얻으려면 먼저 대화 이력만으로 답할 수 있는 과제와 조회 결과가 필요한 과제를 구분해야 한다.
