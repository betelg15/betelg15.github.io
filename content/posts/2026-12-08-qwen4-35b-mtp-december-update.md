---
title: "Qwen4-35B-A3B의 MTP 업데이트: 초안 토큰 채택률이 올랐다"
date: 2026-12-08T12:40:00+09:00
slug: "qwen4-35b-mtp-december-update"
tags: ["Qwen","LLM","추론"]
summary: "Qwen이 다음 토큰 후보를 여러 개 예측하는 모듈을 갱신했다. Unsloth는 특정 GGUF 환경에서 생성 속도 개선을 측정했다."
---

Qwen 팀이 12월 7일 **Qwen4-35B-A3B의 MTP(Multi-Token Prediction) 가중치**를 갱신했다. MTP는 다음 토큰 후보를 여러 개 미리 제안한다. 본 모델이 검증한 후보가 많을수록 한 번에 더 많은 토큰을 확정할 수 있다.

## 속도 개선은 어떤 환경에서 나왔나

Unsloth가 공개한 GGUF 비교에서 내장 MTP는 초당 192.1개에서 220.8개(약 15%), 별도 Q8_0 MTP는 196.0개에서 237.9개(약 21%)로 늘었다. 별도 모듈에서 세 번째 초안 토큰이 채택된 비율은 15%에서 55%로 올랐다. 공개 설명의 측정 환경은 NVIDIA B200 한 장과 llama.cpp이며, Chat·코드·수학 등이 포함된 프롬프트를 사용했다.

이 수치는 이전 MTP와 갱신된 MTP를 비교한 결과다. 다른 GPU, 메모리에 모델이 다 들어가지 않는 환경, 이미지 입력에서도 같은 폭의 개선이 나온다는 뜻은 아니다. 기존 사용자는 배포 파일에 새 MTP가 포함됐는지 확인하고 같은 프롬프트에서 첫 토큰 지연과 이후 생성 속도를 따로 비교하는 게 좋다.

[Qwen 공식 변경 기록](https://huggingface.co/Qwen/Qwen4-35B-A3B/commit/e45bb9529f2e6c3f4c2c91984926a3e1619f296d) · [Unsloth 측정 결과](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/66) · [MTP 배포 문서](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/MTP/README.md)
