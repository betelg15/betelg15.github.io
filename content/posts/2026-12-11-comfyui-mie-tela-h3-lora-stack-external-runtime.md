---
title: "ComfyUI Mie Tela: MiniMax H3 영상과 음성에 LoRA를 겹쳐 적용한다"
slug: comfyui-mie-tela-h3-lora-stack-external-runtime
date: 2026-12-11T07:40:00+09:00
draft: false
tags: ["ComfyUI","MiniMax H3","영상 생성"]
summary: "LoRA마다 강도를 지정하고 외부 CUDA 런타임에서 실행한다. VRAM 예산과 전체 메모리 요구량은 다르다."
---

ComfyUI용 Mie Tela는 MiniMax H3의 영상·오디오 생성 작업을 별도 Tela 런타임에 넘기는 노드 묶음입니다. 시작·끝 프레임을 주는 FL2VA, 참조 미디어를 쓰는 Ref2VA, 생성한 잠재 표현을 확대하고 다시 다듬는 두 단계 작업을 지원합니다. 일반 ComfyUI 모델 객체를 직접 패치하는 노드와 달리 이 노드의 LoRA는 외부 런타임에서 적용됩니다.

## 어댑터를 여러 개 쓸 때

`Tela Add LoRA` 노드마다 가중치와 적용 모드를 정하고, 앞 노드 출력을 다음 노드의 스택 입력으로 연결한 뒤 마지막 출력을 샘플러에 넣습니다. 가속 어댑터는 학습에 사용된 샘플러·스텝 조건과 맞춰야 합니다. 작업이 느려지거나 품질이 변했다면 우선 어댑터를 하나씩 적용해 차이를 확인한 뒤 겹치는 편이 좋습니다. 최종 영상은 디코딩한 이미지와 오디오를 함께 저장하며, 두 번째 샘플링을 하려면 디코딩 전 영상 latent를 넘깁니다.

## GPU 메모리 수치는 작업 전체의 요구량이 아니다

공식 저장소가 안내하는 환경은 CUDA 가능 NVIDIA GPU가 있는 Windows x64 또는 Linux x86_64입니다. 노드의 VRAM 예산을 낮추면 시스템 RAM 사용량이 늘 수 있고, 참조 미디어 인코딩과 VAE 디코딩도 별도로 메모리를 씁니다. 저장소는 일부 낮은 예산 테스트를 소개하지만 24 GiB 시스템 RAM인 Linux 환경에서 메모리가 부족했던 사례도 명시합니다. 노드 코드의 MIT 라이선스와 실제 사용 모델·LoRA의 조건은 따로 확인해야 합니다.

[ComfyUI Mie Tela 공식 저장소](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · [노드 패키지 메타데이터](https://github.com/MieMieeeee/ComfyUI-Mie-Tela/blob/main/pyproject.toml)
