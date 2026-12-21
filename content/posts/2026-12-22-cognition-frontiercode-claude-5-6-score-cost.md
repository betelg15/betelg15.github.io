---
title: "FrontierCode 2.0: Opus 5.6 57.6점과 Sonnet 5.6 52.1점을 읽는 법"
date: "2026-12-22 05:10:00 +0900"
slug: "2026-12-22-cognition-frontiercode-claude-5-6-score-cost"
tags: ["AI","Cognition","Claude","코딩 벤치마크"]
summary: "같은 Claude Code 조건에서 나온 점수·통과율·실행 비용을 분리해 비교했다."
---

Cognition의 [FrontierCode 2.0 순위표](https://cognition.com/frontiercode)에 Claude Opus 5.6과 Sonnet 5.6의 결과가 추가됐다. 두 모델은 같은 Claude Code 실행 환경과 xhigh 추론 설정으로 평가됐다. 직전 선두 Fable 5.2는 같은 환경·추론 설정에서 50.2%였다.

| 모델 | 점수 | 통과율 | 실행 1회 비용 |
| --- | ---: | ---: | ---: |
| Opus 5.6 | 57.6% | 62.3% | $3.12 |
| Sonnet 5.6 | 52.1% | 56.5% | $1.61 |

57.6%는 점수 열의 값이며, 별도 통과율은 62.3%다. 이 벤치마크는 실제 코드의 변경을 본떠 만든 132개 과제에서 테스트 통과 여부 외에도 변경 범위, 코드 스타일, 테스트 품질 등을 채점한다. 그렇다고 57.6%가 조직에서 그대로 병합할 수 있는 PR의 비율이거나, 62.3%가 모든 코드 수정에서 재현된다는 의미는 아니다. 비용 역시 시도 1회 기준으로, 사람이 검토·재작업하는 시간은 포함하지 않는다.

이 표에서는 Sonnet이 Opus보다 점수는 5.5%p 낮고 실행 비용은 약 절반이다. 자체 저장소에서 두 모델을 평가한다면 같은 추론 옵션으로 테스트를 통과한 비율뿐 아니라 리뷰 요청 후 다시 수정한 횟수까지 기록하는 편이 유용하다. 다른 모델의 표에는 Codex나 Antigravity CLI 등 서로 다른 실행 환경도 섞여 있으므로 모델만의 차이로 해석하지 않는 것이 맞다.

- [Cognition 평가 방법](https://cognition.com/blog/frontier-code-2.0)
- [Cognition 결과표](https://cognition.com/frontiercode)
