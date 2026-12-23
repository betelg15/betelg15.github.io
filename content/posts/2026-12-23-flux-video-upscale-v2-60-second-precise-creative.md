---
title: "FLUX Video Upscaler V2: 최대 60초와 5배 확대, 원본 보존 모드는 3배"
summary: "12월 22일 공개된 FLUX 동영상 업스케일 V2는 지원 길이와 확대 배율을 늘렸다. Precise·Creative의 차이와 실제 제공사별 입력·출력 조건을 확인했다."
date: "2026-12-23 20:50:00 +0900"
slug: "2026-12-23-flux-video-upscale-v2-60-second-precise-creative"
tags: [AI Video, FLUX, Upscale, API]
---

Black Forest Labs의 동영상 업스케일러가 V2로 업데이트됐다. [Runware의 12월 22일 업데이트 내역](https://runware.ai/docs/changelog/models)과 [Replicate의 BFL 모델 페이지](https://replicate.com/black-forest-labs/flux-video-upscale-v2)에서 달라진 입력 길이와 확대 배율을 확인할 수 있다. 기존 영상 생성 모델을 새로 출시한 것이 아니라 이미 만들어진 영상의 해상도를 끌어올리는 도구다.

## 두 가지 모드의 차이

| 항목 | Precise | Creative |
| --- | --- | --- |
| 최대 선형 확대 배율 | 3배 | 5배 |
| 방향 | 영상 원본에 가깝게 개선 | 고주파 질감 등 세부 사항을 생성 |
| 주의점 | 원본과 완전 일치하는 것은 아님 | 원래 영상과 다른 디테일이 생길 수 있음 |

5배라는 수치는 가로·세로 기준 확대 배율에 가깝다. 파일 크기가 5배라는 뜻이 아니다. 입력 영상의 크기와 최대 출력 픽셀 수에 따라 실제 적용 배율은 낮아질 수 있다. Creative 모드는 세부 무늬를 새로 만들어낼 수 있으므로 복원한 영상이 실제 촬영된 디테일이라는 증거로 간주하면 안 된다.

## 20초에서 60초로 확장

Runware 변경 이력 기준 입력 영상의 최대 길이는 20초에서 60초로 늘었다. V1의 24fps 고정 출력과 달리 V2는 원본의 프레임률을 30fps까지 유지한다. 예를 들어 50fps 원본은 25fps, 60fps 원본은 30fps로 줄어든다.

Replicate 모델 문서에서 확인한 입력 제한은 MP4, 최대 60초, 50MB, 2560×1440이며 출력 픽셀은 약 13.75메가픽셀까지다. 이 조건은 해당 제공사의 모델 페이지 기준이므로 다른 인터페이스나 웹 서비스에 그대로 적용되지 않을 수 있다.

## 통합과 비용에서 확인할 점

Runware에서는 모델 ID가 바뀌지 않은 채 V2로 교체됐다. 같은 요청이 V1과 다른 결과를 만들 수 있다는 의미다. 공지에 따르면 가이드 문구를 지정하는 옵션도 모드에 따라 동작 조건이 바뀌었다. 기존 영상 처리 파이프라인에서 출력 품질과 오류 처리를 다시 확인해야 한다.

[Replicate 모델 설명](https://replicate.com/black-forest-labs/flux-video-upscale-v2)은 결과 영상의 픽셀 수와 재생 시간을 기준으로 과금한다고 안내한다. 제공사의 [fal 요금 예시](https://fal.ai/models/blackforestlabs/flux-video-upscale)는 1080p 10초 결과물을 Precise $0.84, Creative $1.20로 표시한다. 이는 fal의 예시이며 해상도와 모드가 다르면 비용도 달라진다. 동일한 단가의 보장이나 무료 사용을 의미하지 않는다.

[기존 BFL 제품 설명](https://bfl.ai/blog/flux-video-upscale)은 V1 당시 사양이므로 60초 지원 여부와 V2의 실제 처리 시간을 확인하려면 사용하는 제공사의 최신 문서를 기준으로 하는 것이 좋다. 이번에는 생성 요청을 실행하지 않았으며, 4K 결과물의 품질이나 처리 속도를 독립 측정하지 않았다.

## 참고 자료

- [Runware 모델 변경 이력](https://runware.ai/docs/changelog/models)
- [Replicate FLUX Video Upscale V2 모델](https://replicate.com/black-forest-labs/flux-video-upscale-v2)
- [fal FLUX Video Upscale](https://fal.ai/models/blackforestlabs/flux-video-upscale)
- [BFL의 V1 소개](https://bfl.ai/blog/flux-video-upscale)
