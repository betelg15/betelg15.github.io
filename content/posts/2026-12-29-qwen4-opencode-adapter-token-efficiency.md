---
title: "Qwen4 OpenCode 어댑터: 성공한 코딩 과제의 출력 토큰 최대 45% 절감"
summary: "Harness Hub의 OpenCode 전용 LoRA 모델 카드에서 추론 강도별 성능을 확인했다. 성공한 실행의 토큰 감소와 전체 비용, 성공률을 구분한다."
date: "2026-12-29 09:40:00 +0900"
slug: "2026-12-29-qwen4-opencode-adapter-token-efficiency"
tags: ["Qwen4", "OpenCode", "LoRA", "Coding Agent", "Benchmark"]
---

## 새로 공개된 어댑터

[X 추천 게시물](https://x.com/HuggingModels/status/2137656087130288532)이 소개한 모델은 Qwen4-35B-A3B의 전체 독립 모델이 아니라 Harness Hub가 OpenCode 실행 환경에 맞게 훈련한 LoRA 어댑터다. [원본 모델 카드](https://huggingface.co/harness-hub/Qwen4-35B-A3B-opencode-adapted)는 하나의 어댑터로 low, high, xhigh 추론 강도를 지원하며 Apache 2.0 라이선스를 표시한다.

## 공개 비교 결과

OpenCode 2.2.7 환경에서 같은 과제를 기본 모델과 어댑터로 각각 3번 수행했다. SWE-bench Pro는 어려운 51개 과제를 대상으로 했다. 아래 숫자는 저자 자체 평가이며 정확도와 토큰 사용량을 함께 읽어야 한다.

| 벤치마크 및 강도 | 평균 성공률 기본→어댑터 | 성공 실행 출력 토큰 평균 |
|---|---:|---:|
| Terminal-Bench 2.1 low | 70.9%→67.9% | 30.4k→16.7k |
| Terminal-Bench 2.1 high | 75.9%→74.5% | 34.0k→19.6k |
| Terminal-Bench 2.1 xhigh | 72.6%→75.0% | 35.6k→24.9k |
| SWE-bench Pro high | 80.4%→77.8% | 46.8k→30.9k |

모든 성공률 차이의 95% 신뢰구간에 0이 포함됐다. 최대 45%는 Terminal-Bench low에서 양쪽 모두 해결한 과제의 성공 실행을 기준으로 계산한 출력 토큰 감소다. 실패와 재시도, 입력 토큰, 실행 비용을 포함한 전체 비용 절감은 이 수치로 확정할 수 없다.

## 훈련과 검증의 범위

훈련에는 어려운 UltraTerminal 과제 447개를 세 가지 추론 강도로 반복 사용했다. 성공 여부를 중심으로 보상하면서 긴 출력 및 과도한 도구 사용을 줄이는 방향으로 최적화했다. 공개 체크포인트는 150단계 중 140단계 결과다. 평가 시 OpenCode 자체 웹 탐색 기능은 꺼져 있었고, 서버가 텍스트만 처리하여 이미지가 필요한 일부 과제는 두 모델 모두 실패했다.

## 제품 개발 관점

모델을 더 크게 만드는 것 이외에 실제 코딩 에이전트의 실행 환경에 맞춰 학습하는 것도 비용과 지연을 줄이는 연구 방향이다. 다만 실제 서비스에서는 해결률, 실패 비용, 코드 리뷰를 통과한 변경 비율을 함께 측정해야 한다. 다른 에이전트 환경이나 양자화 모델에서 동일한 절감폭을 보장하지 않는다.

## 출처

- [Harness Hub 공식 OpenCode 어댑터 모델 카드](https://huggingface.co/harness-hub/Qwen4-35B-A3B-opencode-adapted)
- [Qwen4 기본 모델](https://huggingface.co/Qwen/Qwen4-35B-A3B)

제공자의 공개 평가를 확인했으며 독립적인 재현 시험은 하지 않았다.
