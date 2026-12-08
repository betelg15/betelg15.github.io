---
title: "ComfyUI에 Nano Banana 3 파트너 노드 추가, 로컬 모델과는 다르다"
date: 2026-12-09T04:32:18+09:00
slug: "comfyui-nano-banana-3-partner-nodes"
tags: ["AI", "기술 소식"]
draft: false
---

[ComfyUI 공식 발표](https://x.com/ComfyUI/status/2130377828873240878)에 따르면 Gemini Nano Banana 3를 ComfyUI의 **Partner Nodes**에서 사용할 수 있게 됐다. 구글의 모델 출시와 별개로, 기존 이미지 제작 그래프에서 이 모델을 호출하는 통합 소식이다.

ComfyUI는 마스크나 지시문으로 일부만 편집하거나, 투명 배경 이미지와 레이어를 만들고, 색상과 글꼴을 지정하는 용도를 소개했다. 예를 들어 제품 이미지에서 배경을 없앤 뒤 다음 합성 단계에 넘길 수 있다. 어떤 결과 형식과 옵션을 노드에서 직접 제공하는지는 실제 노드 문서를 확인할 부분이다.

[ComfyUI 파트너 노드 안내](https://docs.comfy.org/tutorials/partner-nodes/overview)에 나온 방식은 외부 모델 서비스에 요청을 보내는 것이다. ComfyUI를 내 PC에서 실행해도 이미지 편집 모델이 로컬에서 돌아가는 것은 아니다. 비용과 입력 이미지 처리 조건은 로컬 워크플로와 구분해서 봐야 한다.
