---
title: "Qwen4-35B GSQ-RCO 실측: GB10에서 105 tok/s가 나온 조건"
date: 2026-12-14 20:40:00 +0900
tags: ["Qwen", "로컬 LLM", "GGUF", "벤치마크"]
summary: "ISTA의 14GB 가중치와 GPUwerk의 GB10 실측을 구분하고, MTP·동시 요청·SSD가 결과에 미치는 영향을 정리합니다."
---

X에 올라온 Qwen4-35B-A3B의 ‘69GB에서 14GB’는 **GPU에 올라가는 가중치 크기**입니다. 12월 14일 GPUwerk는 이 양자화판을 ASUS Ascent GX10 한 대에서 비교한 별도 속도 실측을 공개했습니다. 메모리 수치와 품질은 배포자 ISTA-DASLab 자료, 처리량은 GPUwerk 실측입니다. [배포 모델 카드](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) · [실측과 원본 로그](https://gpuwerk.com/blog/qwen4-35b-a3b-gsq-rco-gguf-gb10/)

## 한 명의 생성 속도와 열여섯 명의 합산 속도

같은 GB10 장비와 llama.cpp 빌드에서 MTP를 켰을 때, 2.75비트 IQ2_S는 단일 요청에서 **105.3 tok/s**, 3.25비트 IQ3_XXS는 **94.9 tok/s**, 비교용 ggml-org Q4_K_M은 **68.0 tok/s**였습니다. Q4_K_M은 별도 초안 모델을 사용했으므로 이 차이를 양자화만의 효과로 보면 안 됩니다. 16개 요청의 합산 처리량은 IQ2_S 259.7, IQ3_XXS 251.3, Q4_K_M 215.9 tok/s였습니다. 같은 IQ2_S의 16개 요청에서 MTP를 껐을 때도 255.5 tok/s로, 단일 요청만큼 큰 차이는 없었습니다. [실측 방법과 표](https://gpuwerk.com/blog/qwen4-35b-a3b-gsq-rco-gguf-gb10/)

측정은 512토큰 출력, 한 장비에서 진행됐습니다. 장문 입력, 이미지, 다른 GPU, vLLM에서 같은 결과가 나온다는 뜻이 아닙니다. 특히 105.3 tok/s는 14.03GB인 IQ3_XXS가 아니라 그보다 작은 IQ2_S의 수치입니다.

## 16GB GPU라면 파일 크기와 실제 메모리를 따로 보자

ISTA 모델 카드에서 BF16 가중치는 GPU 기준 69.06GB, IQ3_XXS는 14.03GB입니다. IQ3_XXS의 GGUF 본체 파일은 15.54GB이고, 실측에 사용한 별도 BF16 n-gram 테이블은 40.96GB입니다. 둘만 합쳐도 SSD 약 56.5GB가 필요합니다. 테이블은 디스크에서 읽고 임베딩은 시스템 RAM에 둡니다. 21.76GB Q8_0 테이블도 있지만 배포자와 GPUwerk 모두 여기 비교에 쓰지 않았습니다. 가중치 외에도 컨텍스트와 실행 버퍼가 필요하므로 16GB 카드에서 긴 컨텍스트까지 온전히 들어간다고 단정할 수 없습니다. [배포 모델 카드](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

품질은 배포자의 5개 과제 평균이 BF16 75.91, IQ3_XXS 76.08, IQ2_S 72.31이었습니다. IQ3_XXS의 작은 점수 차를 보편적인 성능 향상으로 보기 어렵고, GPUwerk는 품질을 재측정하지 않았습니다. 실사용에서는 품질을 우선하면 IQ3_XXS를 짧은 컨텍스트부터, 메모리 여유가 우선이면 IQ2_S를 먼저 비교할 만합니다. 같은 입력에서 MTP 유무·첫 토큰 지연·생성 속도·최대 VRAM을 따로 기록하면 비교가 쉬워집니다. 가중치 라이선스는 Apache 2.0입니다. [모델 카드](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) · [발견 경로: X](https://x.com/HeLi8866/status/2131467305129508892)
