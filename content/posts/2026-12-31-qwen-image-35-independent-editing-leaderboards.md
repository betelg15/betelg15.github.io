---
title: "Qwen-Image-3.5 이미지 편집 평가: Artificial Analysis 5위, Arena 1481점의 의미"
summary: "12월 31일 Alibaba Cloud가 공유한 두 독립 평가표를 대조했다. 편집·생성 순위, 모델과 연구소 순위, 이미지당 비용의 기준을 구분한다."
date: "2026-12-31 11:20:00 +0900"
slug: "2026-12-31-qwen-image-35-independent-editing-leaderboards"
tags: ["AI", "Image", "Benchmark", "Qwen"]
---

12월 31일 Alibaba Cloud는 Qwen-Image-3.5가 이미지 편집 평가에서 상위권에 진입했다고 발표했다. 어제의 [모델 출시 및 API 가격 정리](/posts/2026-12-30-qwen-image-35-multiturn-rgba-pricing/index.html)에 이어, 이번에는 실제 공개 순위표의 관측값을 비교한다.

## 두 평가에서 확인한 수치

| 평가 | 표시 순위 | 점수와 표본 | 비용 표기 |
|---|---:|---|---|
| Artificial Analysis 이미지 편집 전체 v2.1 | 5위 | Elo 1196±12, 6,104 표본 | 1,000장당 $12 |
| Arena 단일 이미지 편집 | 4위 (68개 모델) | 1481±12, 4,537표 | 배틀당 중앙값 $0.01 |
| Arena 텍스트→이미지 생성 | 8위 (91개 모델) | 1338 | 별도 평가군 |

Arena의 12월 29일 갱신 자료에서 3위 모델도 표시 점수가 1481이다. 운영 측 X 안내에서 공동 3위라고 표현한 이유다. Alibaba가 연구소 기준 2위라고 발표한 것과 모델 자체의 표시 순위는 구분해야 한다. Artificial Analysis의 현재 순위 범위는 4~7위, Arena 단일 이미지 편집 순위 범위는 2~6위로 표시된다. 두 Elo 점수는 서로 다른 평가 집단과 기준으로 산출되어 직접 비교하거나 평균낼 수 없다.

## 가격과 품질을 함께 볼 때

Artificial Analysis의 비용은 기본 설정의 1024×1024 출력 1,000장 기준이다. 이 조건에서는 1장당 약 $0.012이지만, Arena의 배틀당 비용 중앙값과는 측정 단위가 다르다. 입력 이미지 개수, 재시도, 해상도 등 실제 서비스 조건에 따라 총비용은 달라진다.

이번 결과는 블라인드 선호도 비교에 대한 관측이며, 100회 반복 편집의 안정성이나 모든 투명 배경 작업에서의 성공을 보증하지 않는다. 또한 Arena는 해당 모델의 라이선스를 proprietary로 표시한다. API 제공을 오픈 가중치 공개로 해석하지 말아야 한다. 순위는 투표가 누적되며 바뀔 수 있다.

## 출처

- [Alibaba Cloud: Artificial Analysis 5위 발표](https://x.com/alibaba_cloud/status/2138451658590032218)
- [Alibaba Cloud: Arena 순위 발표](https://x.com/alibaba_cloud/status/2138452265224859936)
- [Artificial Analysis 이미지 편집 전체 순위](https://artificialanalysis.ai/image/leaderboard/editing)
- [Arena 단일 이미지 편집 모델 상세](https://arena.ai/leaderboard/image/image-edit/single-image/models/qwen-image-3.5-xom5)
- [Arena 텍스트→이미지 모델 상세](https://arena.ai/leaderboard/image/text-to-image/models/qwen-image-3.5-d33h)
