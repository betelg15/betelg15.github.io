---
title: "Reflection Beam 2.0, RL 전 중간 체크포인트를 외부 평가해 종합 31점"
date: 2026-12-12T05:20:00+09:00
tags: ["Reflection","LLM 평가","체크포인트"]
summary: "Artificial Analysis가 완성 모델이 아닌 Beam 2.0 중간 체크포인트를 측정해 같은 비교에서 Beam 1.0보다 13점 높다고 보고했다."
draft: false
---

Reflection의 Beam 2.0 중간 학습 체크포인트를 Artificial Analysis가 평가했다. **강화학습과 최종 후학습을 하기 전**의 모델이다. 앞선 Beam 2.0 사전학습 보고서에 이어 이번에는 외부 평가 결과가 공개됐으며, 모델 출시 발표는 아니다.

## 공개된 수치

Artificial Analysis의 발표에서 종합 Intelligence Index는 **31점**이었다. 같은 발표에서 비교한 Beam 1.0은 18점으로, 차이는 **13점**이다. Terminal‑Bench 4.1은 **3% → 36%**, AA‑Briefcase는 **Elo 976 → 1,595**로 보고됐다. 점수는 이번에 사용한 평가 구성 안에서 비교해야 한다. 다른 시기의 지수나 별도로 발표된 코딩 에이전트 지수와 바로 섞으면 안 된다.

## 도입 판단은 이르다

이 수치는 중간 체크포인트가 특정 작업에서 이미 개선됐다는 신호다. 중간 학습이 향상의 유일한 원인이라는 뜻은 아니며, 최종 모델의 응답 품질·지연·비용을 예측하는 근거로도 부족하다. 일반 사용자가 같은 가중치나 API를 쓸 수 있는 시점, 라이선스와 요금은 이번 공개로 확인되지 않았다.

- [Artificial Analysis 평가 발표](https://x.com/ArtificialAnlys/status/2131479206303580234)
- [Reflection의 체크포인트 설명](https://x.com/reflection_ai/status/2131479624739856448)
- [동일 지수에서 Beam 1.0 평가](https://artificialanalysis.ai/models/reflection-beam)
