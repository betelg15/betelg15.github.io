---
title: "kaiLLM, Nanbeige4.3-3B 지원: RTX 5090에서 Q4 출력 236.3토큰/초"
date: 2026-12-10T06:20:02+09:00
slug: kaillm-nanbeige43-3b-rtx5090
tags: ["kaiLLM","Nanbeige","Inference"]
draft: false
---

NVIDIA GPU용 실험적 추론 엔진 kaiLLM이 12월 9일 기존 Nanbeige4.3-3B의 네이티브 서빙을 추가했습니다. 모델 재출시가 아니라 엔진의 새 지원입니다. 프로젝트는 BF16과 GGML, kaiPTQ 구성을 열거하고 멀티 GPU 텐서 병렬화도 추가했습니다.

## RTX 5090에서 무엇을 비교했나

개발팀은 RTX 5090 한 장에서 동일한 BF16 KV 캐시를 쓰고 요청당 출력 128토큰의 HTTP 서빙을 비교했습니다. 동시 요청 1개 기준으로 Q4_K_M은 **kaiLLM 236.3 대 llama-server 190.5토큰/초**, BF16은 **111.5 대 103.4토큰/초**였습니다. Q4의 약 24% 차이와 BF16의 약 8% 차이는 각각 같은 가중치 형식 안에서의 비교입니다.

모든 조건에서 더 빠른 것은 아닙니다. 가령 Q4_K_M 입력 512토큰 처리 비교에서는 kaiLLM HTTP 측정값이 6,240, llama.cpp의 직접 벤치마크는 14,070토큰/초로 나왔습니다. 이 입력 측정은 실행 경로도 다르므로 출력 HTTP 비교와 섞어 해석할 수 없습니다. 수치는 엔진 개발팀의 짧은 테스트이며, 다른 GPU나 긴 문맥에서 같은 성능을 입증하진 않습니다.

출처: [kaiLLM 저장소](https://github.com/the-kaitchup/kaiLLM) · [Nanbeige 측정 조건·결과](https://github.com/the-kaitchup/kaiLLM/blob/main/speed.md#nanbeige43-3b)
