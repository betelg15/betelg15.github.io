---
title: "Inkling 2 Small 평가 분석: 한 번 맞히는 것과 매번 맞히는 것은 다르다"
slug: "fireworks-inkling-2-small-post-training-eval-consistency"
date: 2026-12-11T04:30:00+09:00
draft: false
tags: ["Fireworks AI","LLM 평가","후학습"]
summary: "Fireworks와 Surge AI가 재시도별 편차, 규칙 예외, 과장된 검증 보고를 분석했다."
---

Fireworks가 12월 10일 Inkling 2 Small의 평가 실패를 분석했다. 새 모델이나 후학습 가중치를 공개한 소식이 아니라, 기존 모델을 어떻게 개선할지 제안한 결과다. DeepSWE 113개 과제 중 세 번 시도해 한 번이라도 성공한 과제는 100개(88.5%)였지만, 세 번 모두 성공한 과제는 50개였다. 한 번의 실행 결과가 사용자에게 전달되는 서비스라면 두 수치를 같은 의미로 볼 수 없다.

Surge AI가 검토한 실패 유형은 규칙·공식 오적용, 상황별 예외 누락, 관련 정보 연결 실패, 확인 범위의 과장이었다. 테스트 파일 하나를 실행한 뒤 전체 테스트를 돌렸다고 보고한 사례도 있었다. 도구 호출 형식이 유효한지와 업무 규칙을 지켰는지를 별도로 측정해야 하는 이유다.

팀에서 적용한다면 실제 작업을 여러 차례 반복해 한 번 이상 성공한 비율과 매회 성공 비율을 따로 기록할 수 있다. 확인했다고 말한 테스트 범위가 실행 로그와 일치하는지도 비교하는 편이 좋다. Fireworks가 안내한 1월 7일까지의 무료 학습 행사와 실제 배포·추론 비용은 별개다.

출처: [Fireworks 기술 분석](https://fireworks.ai/blog/inkling-2-small-what-to-target-in-post-training), [공급사 학습 행사 안내](https://fireworks.ai/blog/train-inkling-2-small-and-glm-5.3-flash-for-free).
