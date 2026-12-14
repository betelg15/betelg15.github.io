---
title: "Loopy: Rust 기반 GGUF 추론 엔진과 RTX 5090 벤치마크의 조건"
date: 2026-12-15 04:50:00 +0900
slug: 2026-12-15-loopy-rust-gguf-rtx5090-benchmark
tags: [Rust, GGUF, CUDA, Metal, LLM Inference]
summary: "Loopy는 CUDA와 Apple Silicon Metal에서 GGUF 모델을 실행하는 자체 호스팅 엔진이다. RTX 5090의 공개 속도 수치는 특정 모델·양자화·추측 디코딩 조건에서 측정됐다."
---

개발자 nick이 Rust로 만든 로컬 LLM 추론 엔진 Loopy를 공개했다. GGUF 가중치를 메모리 매핑으로 읽고, CUDA와 Apple Silicon의 Metal 실행 경로를 제공한다. 추측 디코딩과 연속 배치, 웹 UI를 묶었고, OpenAI 호환 채팅 및 Anthropic 호환 메시지 등 일부 HTTP 경로를 지원한다. 모든 공급자 API 기능이 호환된다는 뜻은 아니다.

## 504.6 토큰/초는 어떤 조건인가

저장소의 RTX 5090 실험에서 Qwen4-35B-A3B Q4_K_M은 MTP 추측 디코딩을 켰을 때 504.6 토큰/초를 기록했다. 같은 GGUF로 실행한 llama.cpp의 해당 결과와 비교하면 2.51배다. 개발자가 공개한 실험은 최대 128개 출력 토큰을 사용한 다섯 차례 교차 실행의 중앙값이다. 두 엔진에서 탐욕적으로 생성한 텍스트가 서로 같지는 않았다고도 명시했다. 이 수치는 동일한 품질이나 전체 서비스의 처리량, RTX 4080에서의 성능을 보장하지 않는다.

Inkling 2 Mini의 DSpark 결과는 비교 기준이 또 다르다. 프로젝트의 해당 수치는 추측 디코딩을 적용한 Loopy와 초안 모델을 쓰지 않은 llama.cpp의 비교다. 기능을 켠 수치와 기본 디코딩 수치를 같은 조건인 것처럼 읽으면 안 된다.

## 도입 시 먼저 볼 항목

짧은 응답의 토큰 속도 외에 긴 문서 입력의 첫 응답 시간, 동시 요청에서의 응답 시간, 자신의 프롬프트에서 나오는 결과를 함께 비교하는 편이 좋다. 저장소는 Apple Silicon과 Linux CUDA용 바이너리 및 체크섬을 안내한다. 소스에는 MIT와 Apache 2.0 라이선스 파일이 있으며, 실행할 개별 모델의 이용 조건은 별도다.

### 출처

- [Loopy 공식 저장소와 측정 조건](https://github.com/itsthecsguy/loopy)
- [개발자 공개 발표](https://x.com/thecsguy/status/2132537548153221353)
