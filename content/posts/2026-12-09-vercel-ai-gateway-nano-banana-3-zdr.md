---
title: "Vercel AI Gateway에 Nano Banana 3 추가, 4K 이미지와 ZDR 라우팅"
date: 2026-12-09T06:02:26+09:00
slug: vercel-ai-gateway-nano-banana-3-zdr
tags: ["Vercel","Google","이미지 생성"]
draft: false
---

Vercel이 [AI Gateway에 Google Nano Banana 3를 추가](https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway)했다. Google의 모델 출시와 별도로, Vercel의 통합 API에서 이미지 생성·편집 모델로 호출할 수 있게 된 것이다.

Vercel 변경 이력에 따르면 텍스트로 새 이미지를 만들거나 기존 이미지를 지시문으로 편집할 수 있다. 이 경로의 출력은 **최대 4K**이며, 기존 이미지를 2K 또는 4K로 업스케일할 수 있다. 투명 출력을 선택하면 알파 채널이 있는 PNG를 반환한다. 다른 제품에 표시된 최대 해상도를 AI Gateway의 한도로 해석하면 안 된다.

[공식 공지](https://x.com/vercel_dev/status/2130401456436171011)는 ZDR 지원을 명시한다. [Vercel 문서](https://vercel.com/blog/zdr-on-ai-gateway)에서 설명하는 ZDR 라우팅은 데이터 무보관 약정을 맺은 제공업체 경로로 요청을 제한하는 방식이다. 모델을 선택하는 것만으로 모든 요청과 외부 도구까지 무보관이 된다는 뜻은 아니다. 고객 이미지를 처리하는 팀이라면 앱에서 선택된 제공 경로와 자사 로그·저장 정책을 별도로 확인해야 한다.

출처: [Vercel 릴리스 공지](https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway) · [ZDR 라우팅 설명](https://vercel.com/blog/zdr-on-ai-gateway)
