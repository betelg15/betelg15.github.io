---
title: "Ora Qwen4 35B GGUF, 가중치 크기와 실제 다운로드의 차이"
date: 2026-12-12T00:10:00+09:00
tags: ["GGUF","Quantization"]
summary: "3.5bpw와 2.6bpw의 가중치 파일은 각각 15.49GB와 11.87GB지만 공통 n-gram 파일을 포함하면 약 27.0GB와 23.4GB입니다."
draft: false
---

## 모델 카드에서 확인한 수치

Ora Computing이 Qwen4-35B-A3B의 GGUF 3.5bpw·2.6bpw를 Apache 2.0으로 공개했습니다. 3.5bpw 가중치 파일은 15.49GB, 2.6bpw는 11.87GB입니다. 두 버전은 약 11.5GB의 공통 n-gram 임베딩 파일을 따로 쓰므로 전체 다운로드는 각각 약 27.0GB와 23.4GB입니다. 다운로드 크기와 추론 중 GPU 할당량은 같은 수치가 아닙니다.

카드는 정해진 시험 묶음에서 BF16 대비 각각 99.7%, 97.9%의 정규화된 점수를 보고합니다. 다중 턴 도구 호출에서 3.5bpw가 원본 점수의 약 99%를 유지했지만, 가중치를 역양자화해 동일 하네스에서 비교한 수치이며 모든 추론 엔진의 도구 호출 성공률로 해석할 수는 없습니다.

## Mac에서 볼 점

24GB Mac에서 특정 브라우저 작업을 수행한 시연은 가능성을 보여줄 뿐입니다. 카드의 Apple 속도 측정은 32GB M6 기준입니다. GPU 상주 가중치, 시스템 RAM 또는 디스크의 임베딩, 컨텍스트와 앱 메모리를 나눠 봐야 실제 장비의 여유를 판단할 수 있습니다.

- [Ora 모델 카드와 벤치마크 조건](https://huggingface.co/oracomputing/Qwen4-35B-A3B-Ora-GGUF)
- [24GB Mac 작업 시연](https://x.com/profondob1ue/status/2131354679250669598)
