---
title: "Hindsight 에이전트 메모리 비교: DeepSeek 1214·Muse Glimmer·NemoChonk의 정확도와 비용"
date: "2026-12-29 02:00:00 +0900"
slug: "2026-12-29-hindsight-agent-memory-deepseek-glimmer-nemochonk"
summary: "Hindsight가 12월 28일 공개한 세 오픈 웨이트 모델의 메모리 평가를 비교하고 정확도와 지연, 비용의 절충점을 살펴본다."
tags: ["AI Agent", "Memory", "Hindsight", "DeepSeek", "Mistral", "Benchmark"]
---

Hindsight는 12월 28일 에이전트 장기 메모리를 구성하는 모델 세 가지의 자체 벤치마크 결과를 발표했습니다. 모델 자체의 일반 지능이 아니라 기억을 저장하고 갱신하고 답변에 활용하는 과정에 대한 평가입니다.

## 주요 결과

| 모델 | 단독 통과율 | 별도 판단 모델 사용 |
| --- | ---: | ---: |
| DeepSeek V4.1 Flash 1214 | 88.2% | 89.4% |
| Muse Glimmer 1.5 | — | 87.7% |
| NemoChonk (Mistral 5 Nano) | 89.5% | 88.2% |

DeepSeek의 단독 점수는 이전 V4.1 Flash 대비 6.3%p 높았습니다. 특히 기존 기억과 새로운 사실의 충돌을 처리하는 consolidation에서 50개 중 40개를 통과했습니다. 반복 입력에서 같은 사실의 중복을 정리하는 것은 여전히 약점이라고 발표자는 설명합니다.

Glimmer는 기억 저장과 정리에는 강했으나 기억을 기반으로 답하는 reflect는 단독 64.7%, 별도 판단 모델 사용 시 94.1%였습니다. Hindsight의 동일 비교에서 Qwen4 35B A3B는 판단 모델과 함께 90.5%를 기록해 Glimmer의 87.7%보다 높았습니다.

NemoChonk는 단독 평가에서 가장 높은 점수를 냈지만 처리량과 비용을 함께 볼 필요가 있습니다. 별도 판단 모델을 이용하면 사례당 호출이 5.2회에서 3.1회, 생성 토큰이 약 1만 2천 개에서 8천 5백 개로 감소했습니다. Hindsight가 제시한 비용 기준에서도 27달러에서 17달러로 줄었습니다. DeepSeek는 동일 기준 14달러로 보고됐습니다. 이는 자체 벤치마크의 연산별 1,000개 사례 비용이지 실제 모든 서비스에서 나오는 고정 요금은 아닙니다.

## 개발자 관점

새로운 메모를 기록하는 모델과 어떤 근거를 채택할지 판단하는 모델을 나누면, 가장 큰 모델을 모든 단계에 쓰지 않아도 되는 설계가 가능합니다. 서비스에서는 정답률 외에 입력 반복 시 중복률, 상충되는 기록을 처리하는 정확도, 처리시간, 저장 및 검색 비용을 따로 측정하는 편이 좋겠습니다.

## 제한 사항

이 수치는 Hindsight가 자체 메모리 시스템에서 수행한 평가이며 독립적인 범용 LLM 순위가 아닙니다. Glimmer의 24GB GPU 실행 설명과 NemoChonk의 로컬 오프로딩 설명도 모든 하드웨어에서 동일 성능을 보장하지 않습니다. 모델별 라이선스와 실제 제공자의 가격을 별도 확인해야 합니다.

## 원문

- [Hindsight 비교 실험 (2026-12-28)](https://hindsight.ai/oss/blog/2026/12/28/deepseek-1214-glimmer-nemochonk-agent-memory)
- [Hindsight 공개 벤치마크](https://benchmarks.hindsight.ai/)
