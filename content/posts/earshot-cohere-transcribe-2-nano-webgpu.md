---
title: "Earshot, Cohere Transcribe 2 Nano를 브라우저에서 실행하는 4비트 ONNX 공개"
date: 2026-12-09T19:00:00+09:00
slug: earshot-cohere-transcribe-2-nano-webgpu
tags: ["Cohere","WebGPU","음성 인식","ONNX"]
draft: false
---

개발자 rjwittams가 Cohere Transcribe 2 Nano를 브라우저에서 구동하는 **Earshot**용 모델을 공개했습니다. Cohere의 4억 5천만 매개변수 음성 인식 모델을 ONNX로 변환한 커뮤니티 프로젝트이며, 새로 학습하거나 미세 조정한 모델은 아닙니다.

## 브라우저에서 어떻게 실행하나

모델 카드에 따르면 가중치는 4비트로 양자화됐고 브라우저에서 ONNX Runtime Web으로 실행됩니다. WebGPU를 사용하며, 지원되지 않는 환경에서는 WebAssembly로 대체할 수 있습니다. 단어별 타임스탬프를 위한 정렬 모델이 별도 파일로 제공됩니다. 일부 연산은 ONNX Runtime 전용이므로 아무 ONNX 실행기에나 그대로 옮길 수 있는 구성은 아닙니다.

프로젝트 설명상 음성은 기기에서 처리됩니다. 모델을 처음 불러오는 네트워크 요청과 음성 자체를 서버에 보내는 일은 구분해야 합니다. 브라우저마다 속도와 실시간 처리 여부가 달라질 수 있고, iOS 기본 전사보다 좋다는 소개는 개인 사용 소감이지 동일 데이터로 비교한 벤치마크가 아닙니다.

출처: [Earshot 변환 모델 카드](https://huggingface.co/rjwittams/cohere-transcribe-2-nano-onnx-q4) · [Cohere 원본 모델 카드](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
