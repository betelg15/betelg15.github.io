---
title: "nanoattention 0.3.85, Qwen4의 단일 사용자 속도와 대량 배치 처리량을 분리해 공개했다"
date: 2026-12-11T15:10:00+09:00
draft: false
tags: ["LLM 추론", "CUDA", "Qwen4"]
summary: "RTX PRO 6000 Blackwell 한 장에서 단일 요청 370.1 tok/s와 배치 전체 6,950 tok/s를 보고했다. 두 수치는 같은 조건이 아니다."
---

nanoattention은 12월 11일 v0.3.85의 CUDA 경로를 공개했다. 네이티브 Zig와 CUDA로 Qwen4-35B-A3B를 실행하는 경로이며, RTX PRO 6000 Blackwell 96GB 한 장에서 측정했다. DFlash2를 적용한 단일 요청 최고 370.1 tok/s, 짧은 프롬프트 3종의 평균 349.0 tok/s라고 제작진은 밝혔다.

6,950 tok/s는 동시 배치 640개를 처리한 디코딩 합계다. 이때 요청당 평균 10.9 tok/s, VRAM 82.3GiB를 보고했다. 토큰 100만 개당 약 0.136달러는 그 조건의 GPU 사용료를 처리량으로 나눈 추정치이며 API 판매가나 서비스 총비용은 아니다. SGLang·vLLM과 비교한 일부 수치도 배치 설정이 달라 같은 동시성에서의 우위로 읽으면 안 된다.

릴리스 자산의 Linux CUDA 바이너리는 `sm_120a`용이며 이 비교는 RTX 4080에서의 지원이나 속도를 검증한 것이 아니다. 서버 용량 판단에는 배치 합계, 단일 응답 속도, 첫 토큰까지 걸리는 시간, 부하 시 지연을 분리하는 편이 낫다. 엔진 코드는 MIT이고 모델 가중치 등의 조건은 별도다.

출처: [v0.3.85 릴리스](https://github.com/justrach/nanoattention/releases/tag/v0.3.85) · [개발진 성능 보고서](https://standardharness.com/research/qwen4-rtx-pro-6000)
