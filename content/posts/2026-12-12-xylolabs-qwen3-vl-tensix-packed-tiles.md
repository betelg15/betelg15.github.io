---
title: "Xylolabs, Qwen3-VL-4B에 Tensix 타일 형식 가중치 추가"
date: 2026-12-12T01:30:00+09:00
tags: ["Tenstorrent","Qwen","Quantization"]
summary: "기존 BFP4 혼합 정밀도 가중치를 Tensix 런타임에 맞는 타일 바이트로 저장한 배포다."
draft: false
---

Xylolabs가 12월 11일 Tenstorrent Tensix용 Qwen3-VL-4B-Instruct에 **bfp4-packed** 파일을 추가했다. 기존 **bfp4**와 같은 가중치를 Tensix 타일 형식으로 저장한 배포 변경이다. Wormhole·Blackhole NPU가 대상이며, 해당 형식은 모델 카드에 기재된 tensix-runner 리비전 1cd8d64 이상에서 로드할 수 있다.

## 작은 파일과 미리 패킹된 파일은 다르다

공개 표의 기존 파일은 **3.294GB**, 타일 형식은 **4.136GB**다. MLP는 bfloat4_b, 어텐션은 bfloat8_b, 나머지는 BF16을 사용하는 구성은 같다. 작성자가 풀어서 텐서를 대조한 결과, 영의 부호 표현을 제외하면 동일했다. 모델의 별도 학습이나 성능 개선 발표는 아니다.

파일 크기를 실행 메모리로 보거나, 타일 패킹만으로 지연이 줄었다고 해석하면 안 된다. 한국어 지원 태그와는 별개로 실제 문서 OCR 정확도와 지연은 이번 파일 추가에서 따로 검증되지 않았다. 가중치는 모델 카드 기준 Apache 2.0이다.

- [Xylolabs 모델 카드와 변경 기록](https://huggingface.co/Xylolabs/Qwen3-VL-4B-Instruct-Tenstorrent-Tensix)
