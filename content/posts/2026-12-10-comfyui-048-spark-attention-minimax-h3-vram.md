---
title: "ComfyUI 0.48.0: Spark Attention의 AMD 지원과 MiniMax-H3 메모리 개선"
date: 2026-12-10T21:00:00+09:00
slug: "comfyui-048-spark-attention-minimax-h3-vram"
tags: ["ComfyUI", "로컬 AI", "GPU"]
summary: "ComfyUI 0.48.0은 NVIDIA·AMD에서 Spark Attention을 지원하고, MiniMax-H3의 긴 시퀀스 처리 중 최대 VRAM 사용량을 낮추는 변경을 포함한다."
draft: false
---

ComfyUI 0.48.0 릴리스에는 로컬 영상 생성의 GPU 메모리에 영향을 주는 두 가지 변경이 들어갔다. 12월 9일 UTC 기준 공개된 버전으로, 한국시간으로는 12월 10일이다. Ideogram 지원과 별개로 이번 글에서는 어텐션과 MiniMax-H3의 메모리 변경을 살펴본다.

## NVIDIA와 AMD에서 Spark Attention

공식 릴리스는 두 GPU 계열 모두에서 Spark Attention을 지원하며 `Model Sparse Attention` 노드를 사용한다고 안내한다. 이 변경은 해당 경로를 쓸 수 있게 한다는 뜻이지, 모든 GPU와 모델에서 속도가 같거나 기존 워크플로가 자동으로 바뀐다는 뜻은 아니다. 현재 장비에서 같은 프롬프트와 길이로 결과 품질, 실행 시간, 최대 할당 메모리를 나눠 비교하는 편이 낫다.

## MiniMax-H3는 긴 시퀀스의 중간 값을 나눠 계산

MiniMax-H3의 MLP는 긴 시퀀스에서 큰 중간 텐서를 만든다. 이번 변경은 이 계산을 두 덩어리로 나눠 동시에 필요한 메모리를 줄인다. 구현 설명에는 해상도 1344×768, 124프레임에서 한 블록의 특정 중간 텐서가 약 2.2GB였다는 예가 나온다. 이는 전체 작업의 VRAM 요구량이나 절감량이 아니다. 작성자는 int8 가중치에서는 결과가 비트 단위로 같았지만 bf16에서는 커널 선택에 따라 반올림 차이가 날 수 있다고 설명했다.

- [ComfyUI 0.48.0 공식 릴리스](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
- [MiniMax-H3 메모리 변경과 측정 조건](https://github.com/Comfy-Org/ComfyUI/pull/18298)
- [업데이트를 정리한 공개 게시물](https://x.com/mapte_fireball/status/2130884591636631899)
