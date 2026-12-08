---
title: "Sogni에 HappyWan·Prime 추가, 빠른 요금제가 더 저렴해지는 조건"
date: 2026-12-09T07:21:59+09:00
slug: sogni-happywan-prime-api-pricing
tags: ["Sogni", "HappyWan", "영상 생성"]
draft: false
---

Sogni가 자체 생성 화면과 Creative Agent, REST API 및 JavaScript·Python SDK에 HappyWan과 HappyWan Prime을 추가했습니다. [앞서 소개한 알리바바의 모델 출시](https://betelg15.github.io/posts/alibaba-happywan-video-api/)와 별개로, Sogni 연동에서 눈에 띄는 점은 빠른 Prime의 **입력 영상 단가는 낮고 출력 단가는 높다**는 것입니다.

## 720p에서 어느 쪽이 더 저렴한가

[Sogni 공식 문서](https://docs.sogni.ai/models/happywan/)의 2026년 12월 요금표를 기준으로, 일반형은 720p 입력과 출력 모두 초당 $0.14입니다. Prime은 입력 $0.1176, 출력 $0.196입니다. 구독 할인 전 가격으로 계산하면, **과금되는 입력 영상이 출력 길이의 2.5배를 넘을 때** Prime이 일반형보다 저렴해집니다.

- 입력 영상 없이 5초를 만들면 일반형 $0.70, Prime $0.98입니다.
- 과금 대상 참조 영상 15초를 넣어 5초를 만들면 일반형 $2.80, Prime 약 $2.74입니다.

이 계산은 Sogni의 두 요금제를 비교한 것이지 알리바바 직접 API의 가격과 비교한 것이 아닙니다. 이미지·오디오 참조에는 입력 **영상** 초당 요금이 붙지 않습니다. Sogni의 외부 API 모델이라 두 옵션 모두 Premium Spark로 결제하며, Unlimited의 무제한 렌더링에 포함되지 않습니다.

두 옵션은 모두 최대 45초, 1080p를 지원합니다. Sogni가 공개한 속도 비교에서 Prime이 더 빠르긴 했지만 짧은 720p 테스트 결과이므로 모든 해상도와 작업에 같은 배수를 적용할 수는 없습니다. API로 연결할 때는 새 클립 생성과 연장에는 길이를 명시하고, 편집에서는 입력 영상 길이를 바탕으로 계산된 견적을 확인하는 것이 좋습니다.

[Sogni 연동 발표](https://blog.sogni.ai/blogs/happywan-alibaba-video-generation/)
