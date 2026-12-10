---
title: "Ideogram 4.6 dev 파생 모델 FineQuant: ComfyUI 12GB 실측 공개"
date: 2026-12-10T15:33:45+09:00
slug: studio-yebisu-ideogram-46-finequant-12gb-comfyui
tags: [AI, ComfyUI, 이미지 편집]
draft: false
---

StudioYebisu가 Ideogram 4.6 dev의 가중치를 줄여 ComfyUI에서 쓰는 **FineQuant** 파생판을 공개했습니다. 앞서 나온 ComfyUI 지원이 원본 모델과 Snapback 편집 기능에 관한 소식이었다면, 이번에는 더 적은 GPU 메모리로 같은 계열의 모델을 실행하는 별도 배포입니다. 제작자는 ComfyUI 0.48.0 이상용 워크플로를 제공합니다.

## 7.15GiB는 어떤 조건에서 나왔나

저장소의 실측은 NVIDIA L4에서 CUDA 메모리를 **11.2GiB**로 제한하고, 이미지 생성 모델과 텍스트 인코더에 모두 양자화 버전을 사용한 한 번의 종단간 편집 실행입니다. 이때 운영체제에서 본 GPU 메모리 최대치는 **7.15GiB**였습니다. 8GB GPU 전반에서 검증한 결과는 아닙니다. 해상도, 참조 이미지 수, 드라이버와 백그라운드 VRAM 사용량에 따라 달라질 수 있습니다.

제작자는 원본 워크플로의 12단계를 줄이는 6단계·4단계 LoRA도 제공했습니다. 편집을 여러 번 이어갈수록 작은 차이가 쌓일 수 있으니, 도입 전에는 같은 원본에서 글자나 제품 색상을 한 번씩 바꿔 보고 빠른 미리보기와 최종 출력의 차이를 비교하는 편이 좋습니다.

이번 패키지는 **비공식 파생 모델**입니다. 원본의 Ideogram 4.6 비상업용 라이선스가 적용되므로, 파일을 받을 수 있다는 이유로 상업 프로젝트에서 자유롭게 사용할 수 있는 것은 아닙니다.

출처: [FineQuant 배포·측정과 워크플로](https://huggingface.co/StudioYebisu-ship-it/Ideogram-4.6-dev-FineQuant-ComfyUI), [Ideogram 원본 모델 카드](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev).
