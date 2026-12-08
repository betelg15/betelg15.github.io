---
title: "구글 Nano Banana 3 정식 공개, 이미지를 PNG 레이어로 분리한다"
date: 2026-12-09T02:32:03+09:00
slug: "google-nano-banana-3-layered-image-editing"
description: "Gemini API 유료 티어에 공개된 이미지 모델의 투명 PNG, 레이어 분해, 마스크 편집을 살펴봅니다."
tags: ["AI", "모델 공개"]
draft: false
---

구글 딥마인드가 한국 시각 12월 9일 **Nano Banana 3**를 발표했다. [Gemini API 릴리스 노트](https://aistudio.google.com/docs/changelog#12-08-2026)에는 12월 8일자로 모델 ID `gemini-nano-banana-3`의 정식 출시(GA)가 올라왔다. Interactions API와 `generateContent`에서 사용할 수 있고, API 무료 티어에는 제공되지 않는다.

## 한 장을 편집 가능한 재료로 나눈다

가장 눈에 띄는 변화는 **레이어 분해**다. 이미지를 한 번 호출해 원본과 같은 캔버스 크기의 래스터 PNG 레이어 3~6장으로 분리할 수 있다. 예를 들어 제품 사진에서 제품과 배경을 나눠 배경만 바꾸거나, 투명 PNG로 추출한 물체를 다른 시안에 합성하는 데 쓸 수 있다. 레이어 분해 결과가 포토샵 PSD라는 뜻은 아니다. 구글은 편집 가능한 SVG 생성도 별도 기능으로 설명한다.

[공식 릴리스 노트](https://aistudio.google.com/docs/changelog#12-08-2026)는 단일·다중 물체 분리, 알파 채널을 갖는 RGBA PNG 생성·편집, 바이너리 마스크의 흰 영역에 편집을 제한하는 기능도 명시한다. 기존 이미지를 2K·4K·8K로 확대하는 기능도 추가됐다. 해상도와 별개로 사진의 머리카락이나 반투명 물체 같은 경계가 얼마나 잘 분리되는지는 작업별로 확인할 부분이다.

## 확인된 범위

[딥마인드 공식 발표](https://x.com/GoogleDeepMind/status/2130347348953845824)와 API 릴리스 노트에서 출시와 기능을 확인했다. API가 유료로 정식 출시됐다는 사실과 Gemini 앱에서 모든 계정에 기능이 배포됐다는 주장은 별개다. 앱의 계정별 제공 범위와 실제 편집 품질은 이번 글에서 확인하지 않았다.
