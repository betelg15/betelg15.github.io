---
title: "Mureka V9.6 음악 모델 평가: 보컬 1위와 기악 2위의 의미"
summary: "Artificial Analysis의 보컬 및 기악 선호도 평가에서 공개된 Elo 점수와 불확실성 범위를 비교합니다."
date: "2026-12-24 17:20:00 +0900"
slug: "2026-12-24-mureka-v96-music-arena-benchmark"
tags: [AI Model, Benchmark, Audio]
---

Mureka V9.6이 공식 API 플랫폼에 새 모델로 표시되고 있다. 12월 24일 확인한 Artificial Analysis의 음악 모델 벤치마크에서는 보컬 부문 1위, 기악 부문 2위를 기록했다. 아래는 음원 재생이나 생성 테스트가 아닌, 공개된 평가 결과에 대한 텍스트 분석이다.

## 보컬 평가 결과

| 모델 | Elo | 95% 구간 |
| --- | ---: | --- |
| Mureka V9.6 | 1166 | 1148–1184 |
| ACE Music v1 | 1155 | 1139–1171 |
| Suno v6 | 1148 | 1133–1163 |

Mureka V9.6의 보컬 평가 표본은 2,726건이다. 이전 V9.5의 1099점보다 67점 높지만 상위 모델들의 추정 구간이 겹친다. 단순 순위를 확정적 우열로 해석하기는 어렵다.

## 기악 평가와 해석

기악 부문은 Suno v6가 1145점, Mureka V9.6이 1144점이다. 두 모델의 표시 순위 범위는 모두 1~2위이며, 사실상 매우 가까운 점수다. 동일 프롬프트에서 나온 결과의 쌍별 선호도를 토대로 평가한 지표이므로 모든 장르·사용 목적에서 같은 결과를 보장하지 않는다.

모델 경쟁을 평가할 때는 선호도 외에도 이용 조건, 권리 관계, 학습 데이터에 대한 공개 범위, 실제 업무에서의 적합성을 따로 확인해야 한다. 공개 벤치마크만으로 특정 음원의 권리나 상업적 이용 가능 여부를 판단할 수 없다.

## 원문

- [Artificial Analysis 보컬 지수](https://artificialanalysis.ai/music/leaderboard/vocals)
- [Artificial Analysis 기악 지수](https://artificialanalysis.ai/music/leaderboard/instrumental)
- [Mureka 공식 API 플랫폼](https://platform.mureka.ai/)
- [평가 방법](https://artificialanalysis.ai/methodology/music)
