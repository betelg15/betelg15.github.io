---
title: "DeepSeek 1214와 GPT-6.2 Sol, 코딩 평가 49점은 같아도 비용과 시간은 달랐다"
date: 2026-12-21 14:50:00 +0900
slug: 2026-12-21-deepseek-1214-sol-agent-cost-comparison
tags: [AI, 코딩 에이전트, DeepSeek, 벤치마크]
summary: "Artificial Analysis 공개표에서 DeepSeek와 Sol의 두 Max 조합은 49점이다. 평균 API 비용과 실행 시간, 세부 평가 결과는 서로 달랐다."
---

Together AI는 DeepSeek V4.1 Flash 1214와 GPT-6.2 Sol이 코딩 에이전트 평가에서 같은 점수를 얻고, DeepSeek 쪽이 과제당 72% 저렴하다고 소개했다. **동점은 확인되지만 현재 공개표의 같은 두 조합에서 72%는 재현되지 않는다.**

| Artificial Analysis v2.1 조합 | 종합 점수 | 평균 API 비용 | 평균 실행 시간 |
| --- | ---: | ---: | ---: |
| DeepSeek Harness + DeepSeek V4.1 Flash 1214 (Max) | 49 | $0.43 | 19.4분 |
| Codex + GPT-6.2 Sol (Max) | 49 | $1.22 | 17.5분 |

공개표의 표시값으로 계산하면 DeepSeek 조합의 평균 API 비용은 약 65% 낮지만, 평균 실행은 1.9분 길었다. 공급자가 언급한 72%에 어떤 가격 기준을 적용했는지는 확인하지 못했다.

## 종합 점수가 같아도 결과가 같지는 않다

FrontierCode-AA 2.0은 DeepSeek 29점과 Sol 42점, SWE-Atlas-QnA-AA는 DeepSeek 63점과 Sol 46점이었다. 종합 평균은 이런 차이를 한 숫자로 묶는다. 또 실행 도구도 DeepSeek Harness와 Codex로 다르므로 이 비교만으로 모델 자체의 우열을 단정하기 어렵다.

과제당 비용은 API 토큰 가격으로 계산한 평균이다. 구독 청구액이나 검토·재시도 비용을 포함한 실제 업무 비용은 아니다. 팀에서 선택할 때는 같은 저장소의 반복 작업 몇 개로 테스트 통과율과 사람이 수정해야 했던 시간을 함께 보는 것이 더 실용적이다.

출처: [Together AI 공개 게시물](https://x.com/togethercompute/status/2134881721401163991) · [Artificial Analysis 원본 비교표](https://artificialanalysis.ai/agents/coding-agents/comparisons/codex-vs-deepseek-harness)
