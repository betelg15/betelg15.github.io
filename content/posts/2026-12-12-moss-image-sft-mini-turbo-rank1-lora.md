---
title: "MOSS-Image-SFT 터보 LoRA를 9.4MB로 줄인 랭크 1 실험"
date: 2026-12-12T01:30:00+09:00
tags: ["MOSS-Image","LoRA","ComfyUI"]
summary: "전체 이미지 모델이 아닌 가속 어댑터의 크기를 줄인 커뮤니티 실험이다."
draft: false
---

PotatoForge가 기존 MOSS-Image-SFT 터보 LoRA의 각 층을 특잇값 분해(SVD)로 **랭크 1**까지 잘라낸 어댑터를 공개했다. 별도 학습 없이 3·4·8스텝 파일을 만들었으며, 배포 파일은 FP32 **9.4MB**, BF16 **4.7MB**다. 비교에 언급된 약 1.2GB는 기존 터보 LoRA 파일의 크기이지 베이스 모델 크기가 아니다.

## 작은 어댑터가 같은 결과를 보장하지는 않는다

작성자가 MOSS-Image-SFT INT8의 4스텝 설정으로 같은 시드와 프롬프트를 비교했을 때, 8개 프롬프트 평균 SSIM은 **0.83**이었다. 구도가 비슷한 예가 있었지만 간판 글자와 작은 물체 위치에는 차이가 있었다. 베이스 모델 및 다른 미세조정판 호환성, 지연·실행 메모리 절감은 별도로 검증되지 않았다.

도입 시 기존 터보 LoRA를 작은 파일로 **대체**해 같은 시드에서 비교한다. 특히 문자가 많은 이미지나 작은 소품이 중요한 작업은 눈으로 확인하는 편이 좋다. 배포 라이선스는 Apache 2.0이다.

- [작성자 비교표와 LoRA 파일](https://huggingface.co/PotatoForge/moss-image-sft-mini-turbo-loras)
