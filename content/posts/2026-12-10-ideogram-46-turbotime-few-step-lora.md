---
title: "Ideogram 4.6에 TurboTime LoRA 이식: 2~4단계 편집의 속도와 품질"
date: 2026-12-10T16:52:15+09:00
slug: "ideogram-46-turbotime-few-step-lora"
tags: ["Ideogram","LoRA","ComfyUI","Diffusers"]
draft: false
---

커뮤니티 개발자가 기존 TurboTime 어댑터를 Ideogram 4.6 Dev에 이식해 2·4단계 이미지 편집용 LoRA와 ComfyUI 워크플로를 공개했다. Ideogram의 새 공식 모델이나 추가 학습 결과는 아니다. 기존 4.6 Dev 공식 실행의 기준은 12단계다.

공개 저장소의 H200·BF16 단일 실행에서 1024×1024 텍스트 이미지 생성은 기본 12단계가 4.073초, LoRA를 합친 4단계가 1.106초, 2단계가 0.677초였다. **기본 모델을 4단계만 실행했을 때는 1.074초**였다. 속도 차이를 LoRA의 효과로만 볼 수 없는 이유다. 이미지 편집에서 고양이 그림의 모자 색을 바꾸는 예는 LoRA 없는 2단계도 성공했고, 별도의 우주복 예에서는 LoRA 2단계에서 원본과 달라진 부분이 더 많았다. 이 수치는 Diffusers 실측이며 ComfyUI 속도를 검증한 결과는 아니다.

공개 파일에는 약 18.56GB의 BF16 병합 모델과 별도 어댑터가 있다. 프로젝트가 안내한 별도 어댑터와 공식 INT8 조합도 24GB급을 기준으로 하므로, 16GB 실행 가능성이나 기존 FineQuant와의 호환을 보장하지 않는다. 기본 모델의 비상업 라이선스와 접근 조건도 확인해야 한다. 실제 편집에서는 2단계 결과만 보지 말고 같은 이미지로 기본 4·12단계와 비교해 글자·얼굴·배경이 유지되는지 확인하는 편이 좋다.

- [TurboTime 어댑터와 비교 자료](https://huggingface.co/akhaliq/Ideogram-4.6-dev-TurboTime)
- [Ideogram 4.6 Dev 공식 모델 카드](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
