---
title: "llama.cpp OpenVINO 제안: Intel NPU에서 KV 캐시 복사 줄이기"
date: 2026-12-09T14:42:05+09:00
slug: llama-cpp-openvino-npu-kv-row-decode
tags: ["llama.cpp","OpenVINO","Intel NPU"]
draft: false
---

[llama.cpp PR #34147](https://github.com/ggml-org/llama.cpp/pull/34147)은 Intel NPU가 출력 토큰을 생성할 때 KV 캐시 전체를 복사하는 비용을 줄이는 변경입니다. 새 토큰의 캐시 행만 내보내고 호스트가 그 행을 반영하는 방식입니다. 아직 병합되지 않은 제안이며, 변경 자체도 기본값이 아닌 선택 기능입니다.

## 약 19배는 어느 조건에서 나왔나

작성자의 Core Ultra 7 155U(Meteor Lake), Windows 11, OpenVINO 2026.5, Qwen3-4B Q4_K_M 테스트에서 4,096토큰 문맥 깊이 기준 출력 속도가 0.13→2.49토큰/초였습니다. 1,024 깊이에서는 0.45→4.92토큰/초였습니다. 같은 조건에서 프롬프트를 읽는 단계는 거의 바뀌지 않았습니다. 19배는 느렸던 4,096 깊이의 생성 구간 대비이며, 실제 결과도 초당 약 2.5토큰이라는 점을 같이 봐야 합니다.

작성자는 테스트한 모델들의 최우선 토큰 출력이 같았다고 보고했습니다. 다른 NPU 세대에서 같은 개선이 나오는지는 확인하지 않았고, 정식 배포에 포함된 기능도 아닙니다.
