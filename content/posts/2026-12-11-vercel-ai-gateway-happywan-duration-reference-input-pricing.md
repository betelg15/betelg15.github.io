---
title: "Vercel AI Gateway에서 HappyWan 호출: 생성 길이와 참조 영상 비용을 따로 본다"
slug: "vercel-ai-gateway-happywan-duration-reference-input-pricing"
date: 2026-12-11T06:40:00+09:00
draft: false
tags: ["Vercel","HappyWan","AI Gateway","영상 생성"]
summary: "2~45초 영상과 참조 미디어를 받는다. 표시 시작가는 초당 0.05달러이며 영상 입력 단가가 별도다."
---

Vercel 개발자 계정이 Alibaba HappyWan을 AI Gateway에서 쓸 수 있다고 안내했습니다. HappyWan 자체의 첫 발표가 아니라 Vercel SDK와 Gateway를 쓰는 앱에서 추가 경로가 생긴 소식입니다.

공식 모델 페이지에는 2~45초, 480p·720p·1080p 출력이 안내돼 있습니다. 텍스트로 생성하거나 첫·끝 프레임을 주고, 이미지·영상·오디오를 참조하는 흐름도 지원합니다. AI SDK의 실험적 영상 생성 함수로 호출하면 Gateway가 공급자 요청을 보내고 결과가 준비될 때까지 상태를 확인합니다. 45초는 생성물의 길이이며 45초 안에 작업이 완료된다는 뜻은 아닙니다.

## 비용을 잡을 때 놓치기 쉬운 부분

모델 페이지의 최저 구성은 초당 0.05달러입니다. 제공자 표에는 영상 입력이 초당 0.20달러로 따로 표시되고, 출력에는 여러 요율이 있습니다. 참조 영상 길이와 목표 해상도를 함께 보면 재생성 횟수를 늘렸을 때의 예산을 더 현실적으로 잡을 수 있습니다. 고객 영상이나 음성을 입력할 때는 Gateway를 쓴다고 해서 Alibaba Cloud의 이용·개인정보 조건이 없어지지 않습니다.

- [Vercel AI Gateway의 HappyWan 요금과 API](https://vercel.com/ai-gateway/models/alibaba/happywan)
- [Vercel 개발자 채널의 공개 안내](https://x.com/vercel_dev/status/2131136480936657276)
