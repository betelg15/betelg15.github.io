---
title: "qwen4-cpu 공개: 8GB VPS에서 13.2토큰/초, 한국어는 전체 어휘 필요"
date: 2026-12-12T01:20:00+09:00
tags: ["Qwen","Local AI","CPU"]
summary: "CPU 전용 추론에서 메모리 매핑과 어휘 축소가 속도와 언어 지원에 주는 영향을 살펴본다."
draft: false
---

개발자 alexfrih가 **qwen4-cpu**를 공개했다. Qwen4-35B-A3B용 양자화 GGUF와 CPU 추론 엔진으로, 저메모리 모드에서는 가중치를 메모리 매핑해 필요한 부분을 저장장치에서 읽는다.

## 8GB 결과를 읽는 법

저장소 자체 측정에서 4 vCPU EPYC Rome·8GB RAM·NVMe VPS는 메모리를 7.6GiB로 제한하고 스왑 없이 **콜드 7.5, 웜 13.2토큰/초**를 기록했다. 같은 요금대라 해도 SSD, 메모리 대역폭, 캐시 상태가 다르면 그대로 나오지 않는다. 저장소 자체 수치이며 독립 재현값은 아니다.

기본 LatinPure 어휘는 비라틴 문자 출력을 제한한다. 한국어 서비스는 먼저 전체 어휘 옵션에서 한글 출력·JSON 유효성·콜드 지연을 검증해야 한다. 영어 설정의 처리량을 한국어에 그대로 적용할 수 없다. 코드 저장소는 MIT, 배포된 GGUF 모델 카드는 Apache 2.0으로 표시한다.

- [코드와 측정표](https://github.com/alexfrih/qwen4-cpu)
- [GGUF 모델 카드](https://huggingface.co/alexfrih/Qwen4-35B-A3B-GSQ3-CPU-GGUF)
