---
title: "Hugging Face Harness Adapters Radar, 모델·도구 조합별 성능과 비용 신호를 비교한다"
slug: "huggingface-harness-adapters-radar-baseline-metrics"
date: 2026-12-11T06:10:00+09:00
draft: false
tags: ["Hugging Face","코딩 에이전트","LoRA","평가"]
summary: "공개 저장소의 보고값을 모아 같은 기반 모델과 실행 도구 조합을 기준으로 비교한다. 통제된 통합 순위가 아니다."
---

Hugging Face의 Harness Adapters Radar가 공개됐습니다. 에이전트의 실행 도구와 작업 방식에 맞춰 조정한 모델 어댑터를 모은 표입니다. 개발 팀 입장에서는 어댑터 후보를 발견하는 데 유용하지만, 순위 숫자만 보고 가장 좋은 모델을 고르는 표는 아닙니다.

## 무엇을 같은 기준으로 볼 수 있나

Radar에서는 기반 모델과 에이전트 실행 도구를 골라 결과를 좁힐 수 있습니다. 예컨대 Qwen4-35B-A3B를 Hermes에서 쓸 때는 같은 모델과 Hermes 조합의 기본값을 비교 대상으로 삼습니다. 표에는 여러 번 평가했을 때의 점수, 기반 모델 대비 평균 도구 호출량, 기반 모델 대비 평균 출력 토큰이 나옵니다. 호출량 100%는 기준과 동일하다는 뜻입니다. 특정 점수를 수집하지 못한 경우에는 다른 종류의 평가 결과와 섞지 않습니다.

공개 저장소가 보고한 수치이기 때문에 실행 횟수와 조건은 항목마다 다를 수 있습니다. 도구 호출량이 낮아도 답을 빨리 포기한 결과라면 좋은 최적화가 아닙니다. 모델과 실행 도구를 고정한 뒤 자기 코드베이스에서 완료율, 호출량, 출력량을 함께 비교하는 편이 좋습니다. Radar는 어댑터를 자동 설치하거나 각 어댑터의 라이선스와 모델 요구 사양을 보증하지 않습니다.

- [Harness Adapters Radar](https://huggingface.co/spaces/harness-hub/harness-adapters-radar)
- [Hugging Face의 어댑터 프로젝트 설명](https://huggingface.co/blog/harness-adapters-for-all)
- [제작자의 Radar 공개 게시물](https://x.com/ben_burtenshaw/status/2131055637429645823)
