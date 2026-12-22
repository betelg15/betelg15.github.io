---
title: "Antigravity의 Gemini Helium: 무료 기본 모델과 API 요금은 다르다"
summary: "Helium은 무료·Plus·일반 Pro 체험 계정의 기본 모델이다. 앱 이용 한도, API 비용, 병렬 실행의 역할을 구분한다."
date: "2026-12-22 16:30:00 +0900"
slug: "2026-12-22-antigravity-helium-free-plan-orchestrator"
tags: ["Gemini", "Antigravity", "AI 코딩"]
---

구글의 12월 18일 Antigravity 발표에 따르면 Gemini Helium은 모든 요금제에 순차 제공된다. 모델 선택 공식 도움말은 Free, Google AI Plus, 일반 Google AI Pro 체험 계정에서 Helium을 기본으로 사용한다고 명시한다. 25개 병렬 게임 QA 시연과는 별도로, 이 내용은 개발 도구에서 모델을 실제로 쓸 수 있는 범위에 대한 것이다.

### 무료 제공과 이용량은 별개

무료 계정에서 모델을 선택할 수 있다는 것이 무제한 API 호출을 뜻하지는 않는다. Antigravity의 계정별 사용 한도와 Gemini API를 직접 호출할 때의 토큰 과금은 각각 확인해야 한다. 출시 발표는 앱, CLI, IDE 확장에도 순차 적용된다고 설명하므로 자신의 클라이언트에서 모델이 아직 보이지 않을 수 있다.

### 작업을 짧게 반복하는 용도

Antigravity는 Helium의 네 가지 추론 강도를 제공한다. 내부 코딩 실험에서 기존 저장소의 파일을 반복해 읽는 횟수가 줄어들었다고 구글은 밝혔다. 이 결과는 해당 내부 실험의 수치이며 모든 저장소의 시간이나 비용을 보장하지 않는다. Orchestrator에서도 Helium을 실행 모델로 활용할 수 있다고 발표했는데, 계획을 세우는 모델과 실제 작업을 수행하는 모델의 소비량은 별도로 봐야 한다.

요금제 전환을 결정하기 전에 동일한 작은 개발 작업에서 수정 파일 수, 테스트 통과 여부, 응답 완료 시간, 한도 소모를 비교하는 것이 유용하다. 모델을 고르는 화면에 보이는 기본값만으로 제품 전체의 작업 능력이나 비용을 판단할 수는 없다.

- [Google Antigravity 공식 Helium 발표](https://antigravity.google/blog/gemini-helium-in-google-antigravity/)
- [모델 선택 공식 도움말](https://antigravity.google/docs/models/)
- [Antigravity 요금제 안내](https://antigravity.google/pricing/)
