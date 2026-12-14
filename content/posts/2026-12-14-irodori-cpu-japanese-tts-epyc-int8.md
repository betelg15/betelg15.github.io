---
title: "irodori-cpu: GPU 없이 일본어 음성을 만드는 Irodori-TTS 실행기"
date: 2026-12-14 11:10:00 +0900
tags: ["음성 합성", "로컬 AI", "CPU"]
summary: "일본어 Irodori-TTS v5를 Linux CPU에서 실행합니다. 개발팀의 4 vCPU 실험에서 MF 모델의 int8 처리량은 초당 음성 7.69초였습니다."
---

**irodori-cpu**는 일본어 음성 합성 모델 Irodori-TTS v5를 GPU 없이 실행하는 별도 런타임입니다. 이미 공개된 speech.cpp의 v5 지원과 달리, 이 프로젝트는 CPU에서 추론을 빠르게 하는 데 초점을 맞췄습니다. Python과 CUDA 없이 바이너리로 실행하고, 애플리케이션에서는 JSON Lines 기반 워커로 연결할 수 있습니다.

## 7.69는 첫 응답 시간이 아니라 합성 처리량

공식 README의 12월 13일 측정은 AMD EPYC 9B45의 4 vCPU 환경에서 일본어 20문장, 약 150초 분량을 대상으로 했습니다. v5-Small-MF의 4단계 합성에서 4스레드 기준 f32는 계산 1초당 음성 2.69초, bf16은 4.79초, int8은 7.69초를 만들었습니다. int8의 피크 메모리는 2.0GiB였습니다. 같은 머신에서 측정한 총처리량이며 첫 음성이 나오기까지의 지연이나 다른 CPU의 성능을 뜻하지 않습니다.

## 도입 전에 확인할 점

공식 바이너리는 Linux x86-64와 glibc 2.34 이상을 대상으로 합니다. 제시된 고속 경로는 int8에 AVX512_VNNI, bf16에 AVX512_BF16을 요구합니다. 모델 파일의 Q8_0 크기 약 1.65GB와 실행 중 행렬 연산 정밀도는 별개입니다. 한 요청당 최대 60초를 생성하며, 스트리밍과 앞선 음성을 이어서 생성하는 기능은 지원하지 않습니다. 한국어 TTS로 소개할 수 있는 모델도 아닙니다.

코드는 Apache 2.0으로 공개됐고, 문서상 기본 모델 구성 요소는 MIT 라이선스입니다. 다른 사람의 음성을 동의 없이 모방하거나 사람을 속이는 용도로 사용하면 안 됩니다.

- [irodori-cpu 공식 코드 및 벤치마크](https://github.com/nyosegawa/irodori-cpu)
- [Irodori-TTS v5 Small MF 모델 카드](https://huggingface.co/Aratako/Irodori-TTS-v5-Small-MF)
