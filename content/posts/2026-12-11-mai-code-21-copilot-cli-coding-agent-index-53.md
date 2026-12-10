---
title: "MAI Code 2.1의 코딩 평가 53점: Codex와 같아도 강점은 달랐다"
slug: "mai-code-21-copilot-cli-coding-agent-index-53"
date: 2026-12-11T02:50:00+09:00
draft: false
tags: ["Microsoft","코딩 에이전트","벤치마크"]
summary: "Copilot CLI의 MAI Code 2.1과 Codex의 GPT-6.2 Astra Max가 같은 종합 점수를 기록했다. 코드 설명과 터미널 실행에서 차이가 컸다."
---

Artificial Analysis가 12월 10일 GitHub Copilot CLI에서 실행한 MAI Code 2.1의 새 측정값을 공개했다. 코딩 에이전트 지수 53점으로, Codex에서 GPT-6.2 Astra를 Max 설정으로 실행한 결과와 같았다. 전작 MAI Code 2보다는 14점 높았다. 모델 자체의 신규 출시가 아니라 모델과 실행 도구를 묶은 새 평가다.

## 같은 점수에 가려진 차이

- 저장소 코드를 따라가며 동작을 설명하는 SWE-Atlas-QnA-AA: MAI Code 2.1 68%, Astra Max 55%.
- 터미널 과제인 Terminal-Bench 4.1: MAI Code 2.1 54%, Astra Max 64%.
- 과제당 평균 턴은 보고 기준 208 대 51이었다. 턴 수의 차이를 동일한 비율의 대기 시간이나 비용 차이로 읽으면 안 된다.

지수 v2.1은 위 두 평가와 FrontierCode-AA 2.0의 동일 가중 평균이다. 모델뿐 아니라 도구 권한, 컨텍스트 구성, 추론 설정이 함께 결과에 영향을 준다. MAI의 과제당 0.52달러는 공개 당시 프로모션 단가를 반영한 평가 계산값이지 기업 좌석이나 일반 운영 비용의 견적은 아니다.

코드베이스 이해와 실제 변경·검증을 하나로 섞어 도구를 고르면 이 차이를 놓친다. 같은 저장소에서 변경 없는 코드 설명과 테스트가 따라붙는 구현 과제를 나눠 실험하면 종합 점수 하나로 보기 어려운 차이를 확인할 수 있다.

출처: [Artificial Analysis 발표](https://x.com/ArtificialAnlys/status/2131058213025894543) · [평가 방법](https://artificialanalysis.ai/methodology/coding-agents-benchmarking/) · [Codex 평가 상세](https://artificialanalysis.ai/agents/coding-agents/codex)
