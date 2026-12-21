---
title: "fal에 Seedance 2.6 Flash 추가: 10초 영상도 해상도에 따라 비용이 달라진다"
date: 2026-12-22 01:46:00 +0900
slug: "2026-12-22-fal-seedance-26-flash-token-pricing"
tags: ["fal", "Seedance", "AI 영상", "API 요금"]
summary: "fal이 Seedance 2.6 Flash를 조기 공개했다. 텍스트→영상의 토큰 단가와 720p·1080p 10초 예시를 비교했다."
---

fal이 12월 22일(한국 시간) ByteDance의 **Seedance 2.6 Flash**를 조기 공개했다고 밝혔다. fal Agent, Playground, Create Mode에서 사용할 수 있다고 안내했고, 모델 목록에는 텍스트→영상, 이미지→영상, 참조→영상용 Flash 페이지가 각각 올라왔다. ByteDance 모델의 최초 발표가 아니라 fal에서의 제공 소식이다.

## 텍스트→영상 요금 예시

fal의 Flash 텍스트→영상 페이지는 720p 또는 1080p에서 기본 오디오를 포함한 4~30초 출력을 안내한다. 표기 단가는 1,000토큰당 0.0226달러다. fal의 근사식은 출력 영상 너비 × 높이 × 초 × 24 ÷ 1,024이다. 16:9 텍스트 입력으로 10초 한 편을 생성한다고 가정하면 다음과 같다.

| 출력 | 추정 토큰 | 추정 비용 |
| --- | ---: | ---: |
| 1,280 × 720 | 216,000 | 약 4.88달러 |
| 1,920 × 1,080 | 486,000 | 약 10.98달러 |

**같은 10초라도 1080p는 720p보다 픽셀 수가 2.25배다.** 같은 설정으로 여러 번 뽑아 한 편만 채택하는 작업이라면 초당 단가보다 재시도를 포함한 **채택 영상 한 편당 비용**으로 비교하는 편이 낫다.

위 금액은 공개 단가와 근사식으로 계산했다. 실제 결제나 생성 시간은 시험하지 않았고, 참조 영상을 넣는 다른 엔드포인트의 과금 규칙이나 fal 외 플랫폼의 비용으로 일반화할 수 없다. BytePlus 모델 카드 역시 Flash의 출력 해상도를 720p·1080p로 표시한다. 기본형 2.6에 있는 4K 옵션을 Flash에도 적용할 수 있다고 보면 안 된다.

## 출처

- [fal Flash 텍스트→영상 모델 및 요금](https://fal.ai/models/bytedance/seedance-2.6/flash/text-to-video)
- [fal ByteDance 모델 목록](https://fal.ai/explore/bytedance)
- [BytePlus ModelArk: Seedance 2.6 Flash](https://ai.byteplus.com/ark/region%3Aap-southeast-1/model/detail?Id=dreamina-seedance-2-6-flash)
- [fal 조기 공개 안내](https://x.com/fal/status/2135045835431833791)
