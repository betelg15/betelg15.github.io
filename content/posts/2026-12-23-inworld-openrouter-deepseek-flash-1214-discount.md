---
title: "Inworld의 DeepSeek Flash 1214 반값 제공: OpenRouter 요금표와 데이터 보존 조건 확인"
summary: "OpenRouter의 Inworld 경로에 입력·출력·캐시 읽기 50% 할인이 표시됐다. 직접 API 요금 및 데이터 보존 조건과는 구분해야 한다."
date: "2026-12-23 08:20:00 +0900"
slug: "2026-12-23-inworld-openrouter-deepseek-flash-1214-discount"
tags: [LLM, API, Pricing, Privacy]
---

12월 22일 X에서 Inworld가 OpenRouter를 통해 DeepSeek V4.1 Flash 1214를 50% 할인하고 미국 서버에서 데이터를 보존하지 않는다는 소식이 공유됐다. 모델 자체의 신규 출시라기보다 **이미 제공 중인 모델의 특정 추론 경로 가격과 데이터 처리 조건**에 관한 소식이다. 12월 23일 한국시간 기준 공개 자료를 대조했다.

## 실제 표시된 요금

OpenRouter의 모델별 공급자 표에서 Inworld 행에 50% 할인 표시를 확인했다. 아래는 100만 토큰당 미국 달러 기준이다.

| 항목 | 표시된 이전 단가 | 할인 단가 |
| --- | ---: | ---: |
| 입력(캐시 미적중) | $0.30 | $0.15 |
| 출력 | $1.20 | $0.60 |
| 캐시 읽기 | $0.006 | $0.003 |

Inworld의 자체 [모델 페이지](https://inworld.ai/models/inworld-models-deepseek-v4-1-flash-1214)는 여전히 이전 단가와 약 524,300 토큰 컨텍스트, 최대 약 131,100 출력 토큰을 보여준다. 따라서 OpenRouter 공급자 표의 프로모션과 직접 API의 표준 단가를 혼용하면 안 된다. 예를 들어 캐시를 제외한 입력·출력 각각 100만 토큰의 단순 합산 요금은 $1.50에서 $0.75로 줄어든다. 실제 결제 금액, 추가 요금, 할인 종료일과 적용 조건은 사용 시점에 확인해야 한다.

## 미국 처리와 데이터 보존

OpenRouter의 [Inworld 공급자 설명](https://openrouter.ai/provider/inworld)은 미국 소재 데이터센터를 안내하며 공개 엔드포인트의 프롬프트·응답을 일반적으로 보존하지 않는다는 설명에 예외 조건을 명시한다. 다만 이전 시점의 공급자 설명에는 보존 가능성도 명시되어 있었으므로 현재 경로의 세부 정책을 확인해야 한다.

Inworld의 [직접 API 문서](https://docs.inworld.ai/portal/zero-data-retention)는 해당 옵션을 지원하는 요금제에서 활성화한 자체 호스팅 LLM의 콘텐츠 보존을 제한한다고 설명한다. 과금용 모델명, 토큰 수, 요청 식별자 등 메타데이터는 남고, 다른 모델 공급자에 전달되는 요청에는 동일한 조건이 적용되지 않는다. 직접 계약과 중계 경로는 별개다. 미국 데이터센터가 있다는 사실 역시 모든 요청의 미국 처리나 국내 개인정보 보호 요건 충족을 자동 보장하지 않는다.

## 서비스 개발 관점

이번 소식은 모델의 정확도 개선을 보여주는 것은 아니다. 동일한 서비스에서도 공급자 단가, 캐시 적중률, 응답 지연, 오류율, 데이터 보존 및 지역 조건을 따로 비교해야 한다. X에서 함께 언급된 Muse Glimmer 1.5는 Inworld 공식 모델 목록에서 제공 사실을 확인했으나 출시 후 9시간 만에 제공했다는 시간 차이는 검증되지 않았다. 특정 경로의 할인은 지속적인 최저가나 성능 보증으로 해석하지 않는 편이 좋다.

## 출처

- [OpenRouter DeepSeek V4.1 Flash 1214 공급자·가격표](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214)
- [OpenRouter Inworld 공급자 정보](https://openrouter.ai/provider/inworld)
- [Inworld DeepSeek V4.1 Flash 1214 직접 API 모델 정보](https://inworld.ai/models/inworld-models-deepseek-v4-1-flash-1214)
- [Inworld 데이터 보존 문서](https://docs.inworld.ai/portal/zero-data-retention)
- [Inworld Muse Glimmer 1.5 직접 API 모델 정보](https://inworld.ai/models/inworld-models-muse-glimmer-1-5)
