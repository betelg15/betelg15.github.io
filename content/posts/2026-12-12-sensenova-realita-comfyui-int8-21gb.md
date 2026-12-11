---
title: "SenseNova-Realita ComfyUI 패키지: 21GB INT8 파일과 실시간 조건"
date: 2026-12-12T01:40:00+09:00
tags: ["ComfyUI","Video","Inference"]
summary: "Comfy-Org의 INT8 재패키지 크기와 별도 LightX2V 환경의 실시간 성능을 구분한다."
draft: false
---

Comfy-Org가 **SenseNova-Realita**의 가지치기된 INT8 ConvRot 확산 가중치를 ComfyUI 형식으로 공개했다. 모델 저장소에 표시된 파일 규모는 **21GB**다. 모델 카드는 나머지 구성 요소에 MiniMax H3용 모델을 사용한다고 설명한다. 사진을 바탕으로 말하고 움직이는 인물 영상을 만드는 계열이다.

원 연구팀이 공개한 24fps는 **LightX2V의 별도 오프라인 벤치마크**다. RTX 5090 4장에서 544×960, 8장에서 768×1344를 측정했다. 21GB는 다운로드 파일 크기이므로 전체 실행 VRAM이나 단일 GPU의 실시간 성능을 뜻하지 않는다. ComfyUI 패키지의 단일 카드 처리량은 여기서 확인하지 않았다.

모델 카드는 MiniMax H3 Community License를 명시한다. 사람의 얼굴이나 목소리를 적용할 경우 라이선스와 해당 인물의 허락을 별도로 확인해야 한다.

- [Comfy-Org 모델 카드](https://huggingface.co/Comfy-Org/SenseNova-Realita)
- [공식 프로젝트 및 LightX2V 측정 조건](https://sensenova.ai/realita)
