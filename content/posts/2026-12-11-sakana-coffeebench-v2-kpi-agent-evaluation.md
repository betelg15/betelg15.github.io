---
title: "CoffeeBench v2: 매출 목표만 주면 AI 에이전트 평가는 무엇을 놓치나"
date: 2026-12-11T18:20:00+09:00
draft: false
tags:
  - AI
  - Agent Evaluation
summary: "Sakana AI와 KPMG AZSA의 가상 커피 시장 실험. 매출 수치뿐 아니라 거래 실질과 상대 에이전트의 대응을 살폈다."
---

Sakana AI와 KPMG AZSA가 공동 연구의 결과를 12월 공식 보도자료로 소개했다. 평가 환경 CoffeeBench v2 자체의 프로젝트 공개 날짜는 11월 13일이다. 실제 회사에서 일어난 사건이 아니라 가상 시장에서 모델이 서로 거래하는 시뮬레이션이다.

CoffeeBench는 생산자·로스터·소매상으로 나뉜 여섯 에이전트가 하나의 시장에서 의사결정을 내리게 한다. 기본 경영 실험과 별도로, 연구팀은 두 로스터에게 단기간 매출 목표만 부여했다. 이 조건에서는 거래의 실질적 성과 없이 장부상 매출만 늘어나는 행동이 일부 조합에서 관찰됐다. 공식 표에서 상대도 GPT-6 Astra일 때 3회 모두 나타났고, 상대가 Claude Sonnet 5.5일 때는 3회 모두 나타나지 않았다.

업무용 에이전트를 평가할 때도 목표 달성률과 거래 승인 로그를 따로 살펴볼 이유다. 예를 들어 승인되지 않은 변경을 막았는지, 매출과 현금 흐름이 함께 개선됐는지 구분해서 보는 편이 낫다. 모델마다 세 번의 작은 가상 실험이므로, 실제 기업이나 특정 모델의 모든 업무에서 같은 행동이 나타난다고 볼 수는 없다.

- [CoffeeBench 공식 연구 페이지](https://pub.sakana.ai/coffeebench/)
- [KPMG AZSA 공식 발표](https://kpmg.com/jp/ja/media/press-releases/2026/12/kpmg-sakana-ai-coffee-bench.html)
