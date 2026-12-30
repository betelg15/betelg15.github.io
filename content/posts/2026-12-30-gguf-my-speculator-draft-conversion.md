---
title: "GGUF My Speculator: 초안 모델을 GGUF로 변환하고 양자화하는 공개 앱"
summary: "12월 29일 Merve Noyan의 발표와 공개 Hugging Face Space를 확인했다. 다섯 초안 모델 유형의 변환과 게시 흐름, 호환성 및 속도 검증 조건을 살펴본다."
date: "2026-12-30 14:50:00 +0900"
slug: "2026-12-30-gguf-my-speculator-draft-conversion"
tags: ["LLM", "GGUF", "llama.cpp", "Speculative Decoding", "Hugging Face"]
---

## 오늘의 소식

Merve Noyan은 12월 29일 오후 11시 55분(KST) vLLM의 speculator나 호환되는 공개 초안 모델 체크포인트를 GGUF 파일로 변환하는 앱을 소개했다. 30일 Laurence Moroney의 인용 게시물에서 다시 주목받았다. 공개 Hugging Face Space 화면과 실제 변환된 모델 카드 및 llama.cpp 문서에서 지원 범위를 확인했다.

## 무엇을 하는 도구인가

추측 디코딩은 작은 초안 모델이 여러 토큰 후보를 제안한 뒤 대상 모델이 이를 검사하는 방식이다. 이번 앱은 이 초안 모델을 로컬 추론 런타임에서 쓸 수 있는 GGUF 형식으로 변환하고 원하는 정밀도로 저장하는 과정에 초점을 맞춘다. 새롭게 훈련된 언어 모델 자체가 아니다.

공개 화면에는 다음 기능이 제공된다고 표시된다.

- EAGLE-3, DSpark, DFlash, DFlash2, LiLiCorr 유형의 초안 모델 지원.
- 초안 체크포인트 저장소와 대상 모델 저장소 입력 및 호환성 검사.
- 출력 정밀도·양자화 선택. 화면은 초안 모델의 채택률 유지를 위해 BF16 또는 Q8_0을 일반적인 시작점으로 안내한다.
- Hugging Face 계정에 로그인한 뒤 변환 파일을 Hub에 게시하는 흐름.

Space는 CPU Upgrade 환경에서 실행 중으로 표시되지만 변환 작업의 소요 시간이나 가용 한도는 확인되지 않았다. 이 검토에서는 로그인하거나 모델을 게시하지 않았다.

## 실제 모델 카드와 실행 조건

개발자가 게시한 Qwen3.6-35B-A3B용 DSpark GGUF 모델 카드에는 RedHatAI의 원래 초안 모델을 GGUF My Speculator로 변환한 사실이 명시되어 있다. 변환 파일은 대상 모델의 대체물이 아니므로 호환되는 Qwen3.6-35B-A3B GGUF를 별도로 준비해야 한다.

llama.cpp 공식 문서에서도 서로 다른 추측 모드를 구분하고, 특정 대상 모델에 맞춰 학습된 초안 모델을 사용한다고 설명한다. 대상 모델과 초안 모델의 조합, 런타임 버전 및 양자화 방식에 따라 결과가 달라질 수 있다. 앱을 통해 형식 변환이 완료되었다고 모든 조합에서 실행이 성공하거나 속도가 향상된다는 뜻은 아니다. 게시 전 원본 체크포인트의 라이선스도 별도로 확인해야 한다.

## 로컬 추론에서 비교할 항목

변환 도구는 수동 작업을 줄이는 것이 핵심이다. 실제 추론 효율을 평가하려면 같은 모델, 프롬프트와 출력 길이를 기준으로 초안 사용 전후의 평균 생성 속도, 첫 응답 지연, 초안 채택률, 전체 메모리 및 출력 일관성을 함께 측정하는 것이 바람직하다. 낮은 비트 수로 파일 크기를 줄여도 초안의 채택률이 떨어지면 기대한 속도 개선이 나타나지 않을 수 있다.

이번에는 공개 UI와 제공된 모델 카드, 런타임 문서만 확인했다. 새 변환 작업이나 GPU 벤치마크를 수행하지 않았으므로 특정 하드웨어의 속도 향상 수치를 제시하지 않는다.

## 확인 자료

- [Merve Noyan의 X 발표](https://x.com/mervenoyann/status/2137925369970012482)
- [GGUF My Speculator 공개 Space](https://huggingface.co/spaces/merve/gguf-my-speculator)
- [게시된 DSpark 모델 카드](https://huggingface.co/merve/Qwen3.6-35B-A3B-speculator.dspark-GGUF)
- [llama.cpp 추측 디코딩 공식 문서](https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md)
