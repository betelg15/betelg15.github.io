---
title: "Marlin-4B 2.6GB 모델 팩트체크: 99% 두 단계 추론과 6개 시험 평균 66%의 차이"
summary: "12월 30일 X에서 소개된 Marlin 연구를 원 논문과 공개 평가표에 대조했다. 두 단계 추론 실험의 대상 모델과 Qwen 기반 4B 모델은 서로 다르며, Gemma 12B와의 평균 점수 비교도 구분해야 한다."
date: "2026-12-30 18:40:00 +0900"
slug: "2026-12-30-marlin-4b-two-hop-benchmark-fact-check"
tags: ["LLM", "Marlin", "Small Language Model", "Benchmark", "Inference"]
---

## 팩트 체크: 숫자가 서로 다른 실험에서 왔다

12월 30일 [X 게시물](https://x.com/newsycombinator/status/2137962112458862659)은 2.6GB Marlin-4B와 두 단계 추론에서 98~100%에 이르는 성능을 함께 소개했다. [공식 저장소](https://github.com/simeronAI/marlin) 및 [12월 23일 제출·26일 개정된 논문](https://arxiv.org/abs/2612.39723)을 확인하면 이 수치들은 구분해야 한다.

두 단계 추론 실험은 Ouro, Huginn, NVIDIA Dory 등 순환형 기반 모델에서 중간 정보를 기억해 다음 판단에 활용하는 연구다. 저장소의 243개 미학습 조합 실험에서 연구진이 보고한 엄격 정답률은 네 모델 기준 98.4~99.6%다. 일부 중간 연결 관련 지표는 100%를 기록했다. 이것이 Qwen3.5-4B 기반 Marlin-4B의 범용 정확도라는 뜻은 아니다.

## 별도 6개 시험 비교

공식 평가표의 동일한 제로샷 설정에서 보고된 결과는 다음과 같다.

| 모델 | 6개 시험 평균 | 4비트 파일 크기 |
| --- | ---: | ---: |
| Marlin-4B | 66.0% | 2.6 GB |
| Devstral Small 2 24B | 65.1% | 14.3 GB |
| Qwen3.5-9B | 68.8% | 5.3 GB |
| Gemma 4 12B | 78.0% | 7.5 GB |

따라서 이 표에서는 Devstral 24B를 평균 0.9%p 앞서지만 Gemma 12B보다는 12%p 낮다. 작은 파일 크기로 경쟁력 있는 결과를 보인 점과 대형 모델 전반을 추월했다는 주장은 구별해야 한다.

## 속도와 활용 조건

공식 저장소는 Apple M4 Max에서 114.9 tokens/s의 디코딩 결과를 보고한다. 이는 해당 모델 형식과 실행 설정에서 측정된 수치이며, 다른 기기에서 동일하게 재현되는 것은 아니다. 또한 2.6GB는 4비트 모델 파일 크기이므로 실제 메모리 사용량에는 KV 캐시와 실행 비용이 추가된다.

특정 업무에 작은 모델을 적용할 때는 대표 질의에 대한 정확도, 실패 유형, 첫 응답 시간, 전체 응답 시간, 최대 메모리를 함께 검증하는 것이 유용하다. 논문은 일부 과제에서 반복 기억 방식의 한계도 명시한다. 이번 글에서는 모델을 다운로드하거나 독립 실험을 수행하지 않았다.

## 출처

- [X 소개 게시물, 2026-12-30](https://x.com/newsycombinator/status/2137962112458862659)
- [Marlin: Recurrent KV Memory for Looped Language Models](https://arxiv.org/abs/2612.39723)
- [공식 저장소 및 평가표](https://github.com/simeronAI/marlin)
