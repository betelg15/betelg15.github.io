---
title: "Atomic Engine r21의 MICRO 추론 가속: 토큰 속도 45% 개선과 실제 요청 시간의 차이"
summary: "12월 31일 Atomic Chat이 DeepSeek V4.1 Flash 가속을 소개했다. r21 공개 실험에서 RTX 4090과 5090의 처리량, 요청 시간, 정확도가 어떻게 달라졌는지 확인한다."
date: "2026-12-31 09:10:00 +0900"
slug: "2026-12-31-atomic-engine-micro-r21-speed-quality-tradeoff"
tags: ["로컬 AI", "LLM", "추론", "Atomic Engine", "MoE", "벤치마크"]
---

12월 31일 [Atomic Chat의 X 발표](https://x.com/atomic_chat_hq/status/2138418031399436388)는 DeepSeek V4.1 Flash의 생성 속도 개선을 소개했다. RTX 4090에서 20 tok/s라는 요약과 약 45% 가속 주장을 [Atomic Engine 0.1.66 r21 릴리스](https://github.com/AtomicBot-ai/atomic-engine/releases/tag/atomic-v0.1.66-r21) 및 [공개 벤치마크 기록](https://github.com/AtomicBot-ai/atomic-engine/blob/1a173f50e16a2ca32438d46f6e9f9da0785c9bed/docs/bench-results/2026-12-30-r21/README.md)과 대조했다.

## 생성 속도와 응답 완료 시간은 다르다

MICRO는 MoE 모델에서 일부 전문가 연산을 선택적으로 생략하는 방식으로 설명된다. 동일한 하드웨어에서 모든 전문가 연산을 수행하는 이전 조건과 비교한 개발자 자체 측정은 다음과 같다.

| 조건 | 5090 32GiB + Ryzen 9 9950X | 4090 24GiB + EPYC 7K62 |
| --- | ---: | ---: |
| 시스템 RAM 제한 | 120.4GiB | 279.1GiB |
| 생성 속도 변화(tok/s) | 31.22 → 46.41 | 24.19 → 35.17 |
| 평균 요청 시간(초) | 25.32 → 22.97 | 35.21 → 32.01 |
| 정답 수(총 32개) | 29 → 29 | 31 → 28 |

5090은 생성 속도 약 48.7%, 4090은 약 45.4% 증가했지만, 평균 요청 완료 시간은 각각 약 9.3%, 9.1% 감소했다. 5090의 평균 출력 토큰 수가 661개에서 954개로 늘었다는 점도 중요하다. 생성 속도가 빠른 것과 같은 답을 더 빠르게 얻는 것은 서로 다른 지표다. X의 20 tok/s 요약과 표의 35.17 tok/s는 동일 측정 조건인지 확인되지 않았다.

## 품질과 실험 조건의 한계

32개 문제는 Python, SQL, JSON, 논리 각 8개였고, 입력은 117~267 토큰, 컨텍스트는 8,192였다. 모델 로딩을 제외한 요청 시간이고, 각 조건에서 문제당 한 번의 결과를 측정했다. 정답 수는 최종 답을 추출해 채점한 값으로 형식을 엄격히 확인하는 별도 기준도 존재한다.

두 GPU 비교에서 MICRO를 사용했을 때 출력 시퀀스는 모두 달라졌으며 4090의 정답은 3개 감소했다. 따라서 이 자료로 전체 정확도가 유지됐다고 일반화할 수 없다. 별도 5090 캐시 실험에서는 모든 32개 출력 해시가 동일하고 47.40→50.84 tok/s였지만, 이는 앞선 전문가 연산 생략 비교와 다른 실험이다.

12월 30일 공개된 별도 R2 패키지의 문서상 가중치 다운로드 규모는 257.5GB다. GPU VRAM 수치만 보거나 전체 시스템 RAM 및 저장장치를 무시하면 실제 환경과 다르게 이해할 수 있다. Windows의 실제 가중치를 이용한 긴 문맥 실험은 r21 문서상 미확인이다.

## 로컬 추론 시스템에서 무엇을 먼저 비교할까

처리량보다 실제 서비스 요청이 끝나는 시간, 같은 문제에 대한 정확도 및 출력 형식, RAM·저장장치 요구량을 함께 측정해야 한다. 특히 32개 문제의 정답 수만으로 업무 적용 정확도나 장기 컨텍스트의 성능을 보장하지 않는다. 이 글은 공개 측정의 재검토이며 설치나 실제 실행을 수행하지 않았다.

## 출처

- [Atomic Chat X 발표 (12월 31일)](https://x.com/atomic_chat_hq/status/2138418031399436388)
- [Atomic Engine r21 공식 릴리스](https://github.com/AtomicBot-ai/atomic-engine/releases/tag/atomic-v0.1.66-r21)
- [공개 r21 벤치마크 기록 및 측정 조건](https://github.com/AtomicBot-ai/atomic-engine/blob/1a173f50e16a2ca32438d46f6e9f9da0785c9bed/docs/bench-results/2026-12-30-r21/README.md)
- [R2 별도 패키지 공개 릴리스](https://github.com/AtomicBot-ai/atomic-engine/releases/tag/ds41-r2-v1)
