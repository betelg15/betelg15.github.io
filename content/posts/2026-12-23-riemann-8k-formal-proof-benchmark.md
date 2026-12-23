---
title: "Riemann-8K 연구: 형식 증명 데이터에서 확인한 수학 문제 풀이 성능"
summary: "12월 19일 공개된 논문은 Lean으로 검증한 수학 증명 데이터의 실험 결과를 보고했다. 4개 평가에서 Qwen3.8-27B의 평균 네 번 시도 성공률은 22.45%에서 46.38%로 올랐다."
date: "2026-12-23 20:20:00 +0900"
slug: "2026-12-23-riemann-8k-formal-proof-benchmark"
tags: [AI Research, Mathematics, Lean, Benchmark]
---

12월 19일 공개된 [Riemann-8K 논문](https://arxiv.org/abs/2612.32252)은 리만 가설의 형식화된 증명 자료를 바탕으로 수학 증명 모델의 평가 결과를 보고했다. 이번 소식은 리만 가설을 새로 증명했다는 발표가 아니라, 기존 수학 자료를 활용한 후속 연구다.

## 배경: 증명과 검증은 별개다

리만 가설은 리만 제타 함수의 비자명한 영점이 모두 실수부 1/2를 갖는다는 명제다. 소수 분포에 관한 중요한 문제로 [Clay Mathematics Institute의 설명](https://www.claymath.org/millennium/riemann-hypothesis/)을 참고할 수 있다.

2026년 11월 20일 Levent Alpöge가 Lean 형식 증명 라이브러리를 공개했다. 이튿날 [Lean FRO와 Mathlib Initiative 공동 성명](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)은 공개 코드가 명제를 정확히 표현하고 여러 독립 검증기로 검증됐다고 설명했다. 약 1,700만 줄은 관련 라이브러리 전체 규모를 뜻한다. 본 논문은 별도의 수학 학술 검토 결과나 상금 수여를 발표한 문서가 아니다.

## 무엇을 평가했나

논문에 따르면 연구에 사용된 자료는 4,139개 원천 정리에 대응하는 8,058개의 검증된 증명 예시로 구성된다. 저자들은 Qwen3.8-27B, Muse-Glimmer-30B, Gemma-4-26B-A4B-it의 네 가지 공개 증명 평가 결과를 비교했다.

Qwen3.8-27B의 논문 보고 수치는 다음과 같다. pass@4는 같은 문제에서 최대 네 번의 시도 중 하나 이상을 성공한 비율이며, 답변 문장이 그럴듯한지 판단하는 것이 아니라 형식 증명이 검증됐는지 기준으로 삼는다.

| 평가 | 기존 pass@4 | 논문 실험 pass@4 |
| --- | ---: | ---: |
| miniF2F | 39.34% | 70.49% |
| ProofNet | 8.60% | 22.04% |
| ProverBench | 25.64% | 42.31% |
| FATE-M | 16.22% | 50.68% |
| 4개 평가 동일 가중 평균 | 22.45% | 46.38% |

논문 결과에서 평균 성공률은 약 두 배가 됐지만 절대 변화는 23.93%p다. 또한 ProofNet의 실험 결과는 22.04%에 그쳤다. 개선이 곧 대부분의 대학 수학 문제를 풀 수 있다는 의미는 아니다.

## 적용 범위

연구 결과는 네 가지 형식 수학 벤치마크에 관한 것이다. 일반 자연어 추론, 코드 생성, 전체 수학 문제, 독립적인 새 정리 발견에 대해 같은 수준의 개선이 나타난다고 결론 내릴 수 없다. 공개된 논문은 아직 연구자 보고이며 제3자의 재현 결과를 여기서 확인하지 못했다.

수학 답변을 검토할 때는 시도 횟수와 정답 판정 방식이 같은 조건인지, 증명의 명제와 전제가 실제 질문과 일치하는지 확인해야 한다. 검증기가 답을 받아들였다는 사실만으로 모델이 모든 문제에서 신뢰할 만하다는 뜻은 아니다.

## 출처

- [Riemann-8K 논문, arXiv 2612.32252](https://arxiv.org/abs/2612.32252)
- [Lean FRO·Mathlib Initiative 공동 성명](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
- [Clay Mathematics Institute 리만 가설 설명](https://www.claymath.org/millennium/riemann-hypothesis/)
