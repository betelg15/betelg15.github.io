---
title: "Microsoft Foundry의 강화학습 프리뷰: 에이전트 실행과 학습 제어를 분리"
slug: "microsoft-foundry-rl-rollout-programmed-training-preview"
date: 2026-12-11T03:40:00+09:00
draft: false
tags: ["Microsoft Foundry","강화학습","에이전트 평가"]
summary: "도구를 쓰는 에이전트의 실행 기록과 채점, LoRA 학습을 잇는다. 코드 리뷰 실험의 점수는 완주율까지 반영한다."
---

Microsoft가 12월 9일 갱신한 기술 글에서 Foundry의 에이전트 강화학습 인프라 프리뷰를 설명했다. 관리형 환경에서 에이전트가 시도한 도구 호출과 결과를 모으는 실행 서비스, 과제를 채점하는 보상, 가중치를 갱신하는 훈련을 나눠 제공한다. 관리형 학습 작업 외에 Programmed Training API로 학습 알고리즘과 실행 수집 일정을 직접 제어할 수 있다.

## 코드 리뷰 실험이 측정한 것

Microsoft는 공개 코드 리뷰 데이터에서 학습용 PR 150개와 평가용 PR 120개를 나눴다. 인터넷을 끈 격리 환경에서 리뷰를 생성하고, 작성자가 나중에 적용한 수정과 리뷰 의견을 비교해 채점했다. F2는 정밀도보다 발견율에 더 비중을 둔다. 공개 표에서 평가용 보정 F2는 SFT 직후 11.3%, 강화학습 38회 갱신 시점 18.2%였다. 완료한 리뷰의 평균 F2에 완료율을 곱했으므로, 중단된 실행을 빼고 잘된 답만 비교한 값이 아니다.

실제 고객 저장소 전체를 대표하는 검증은 아니다. 적용한다면 포착한 문제 외에도 불필요한 코멘트, 완료율, 실행 비용을 따로 비교할 만하다. 특히 에이전트가 도구를 쓰는 과제에선 응답 문장뿐 아니라 어떤 경로에서 실패했는지 남기는 설계가 학습과 운영 모두에 중요하다.

출처: [Microsoft Foundry 기술 글](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/rl-infrastructure-in-foundry-own-your-intelligence/4580110)
