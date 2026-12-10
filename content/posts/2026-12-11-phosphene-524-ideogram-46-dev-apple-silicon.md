---
title: "Phosphene 5.2.4, Apple Silicon에서 Ideogram 4.6 Dev 로컬 편집"
slug: "phosphene-524-ideogram-46-dev-apple-silicon"
date: 2026-12-11T05:40:00+09:00
draft: false
tags: ["Phosphene","Ideogram","Apple Silicon","이미지 편집"]
summary: "무료 Mac 앱에 약 15GB의 로컬 이미지 모델이 추가됐다. 프롬프트 보조 기능의 메모리 조건과 가중치 라이선스는 별도로 봐야 한다."
---

Phosphene은 12월 10일 공개한 5.2.4에서 Image Studio에 Ideogram 4.6 Dev를 추가했습니다. 새로 나온 것은 모델 자체가 아니라 **Apple Silicon용 로컬 편집 앱에서 이 모델을 쓸 수 있게 된 것**입니다.

## 무엇이 달라졌나

사진 한 장을 기준으로 바꿀 부분을 지시하거나, 최대 4장의 참조 이미지를 넣고 각각 무엇을 가져올지 지정할 수 있습니다. 예를 들어 원본 제품 사진을 첫 슬롯에 두고 두 번째 사진의 소재만 참조하는 방식입니다. Canvas에서는 이미지와 글을 프레임에 배치한 뒤 한 장을 생성합니다. 앱의 보존 옵션이 원본의 모든 나머지 픽셀을 수학적으로 고정한다고 보기는 어렵습니다. 상품 컷이라면 로고, 글자, 모서리를 원본과 나란히 확인하는 편이 좋습니다.

## 저장 공간, 메모리, 사용 조건

릴리스 노트에 따르면 모델은 한 번 약 15GB를 내려받습니다. 이미지를 읽는 Magic Prompt에는 통합 메모리 24GB 이상이 필요합니다. 배포자는 그보다 작은 Mac에서도 이 보조 기능 없이 편집과 Canvas를 사용할 수 있다고 설명합니다. 공식 X 게시물의 Fast 모드 1분 55초는 M4 Max 64GB에서의 자체 측정으로, 다른 Mac이나 이미지 크기에 그대로 적용할 수 없습니다. 앱에서 실행 기능이 무료라는 점과 모델 가중치 사용 조건은 별개입니다. Ideogram 모델 카드에는 비상업용 라이선스가 표시돼 있으므로 상업적 워크플로에 넣기 전 약관을 따로 확인해야 합니다.

- [Phosphene 5.2.4 릴리스](https://github.com/mrbizarro/Phosphene/releases/tag/v5.2.4)
- [Ideogram 4.6 Dev 모델 카드](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
- [Phosphene 실행 시간 공개](https://x.com/PhospheneAI/status/2131113297869250872)
