---
title: "CopilotKit Learning SDK, 사용자가 고친 작업을 에이전트용 지침으로 정리한다"
date: 2026-12-22 02:20:00 +0900
slug: "2026-12-22-copilotkit-learning-sdk-skill-review"
tags: ["CopilotKit", "AI 에이전트", "사용자 행동", "스킬"]
summary: "사용 흐름과 테스트 실패를 분석해 검토 가능한 스킬을 제안한다. 기존 Intelligence 플랜에서 자동 학습이 제공되는지는 별개다."
---

CopilotKit이 **Learning SDK**를 발표했다. 에이전트가 못 끝내 사용자가 직접 처리한 작업이나, 사용자가 고친 절차까지 기록해 반복되는 문제를 찾는다. 공식 시연에서는 가상의 항공사 앱에서 승객이 수하물 옵션을 바꾸면 에이전트가 가격을 다시 계산하지 않는 문제를 찾아냈다. 팀은 근거가 된 세션에서 문제를 살펴보고, 수정된 절차를 스킬로 만들어 검토한 뒤 게시할 수 있다. 스킬은 버전을 가진 작업 지침이며 모델 가중치가 바뀌는 것은 아니다.

## 이벤트 수집과 자동 분석은 따로 확인해야 한다

회사는 앱의 사용자 이벤트와 에이전트 실행 기록을 분석에 활용하는 흐름을 소개했다. 공식 발표의 최초 시도 완료율 47%→67%는 회사의 실험 환경 결과다. 운영 중인 제품에서도 같은 개선이 난다는 뜻은 아니다.

**SDK 발표와 기존 요금제에서 자동 학습을 켤 수 있다는 말은 다르다.** 공식 Intelligence 문서는 현재 클라우드형과 자체 호스팅형 요금제에서 Automatic Learning을 제공하지 않으며, 이미 게시한 스킬은 계속 전달된다고 명시한다. 도입 전에 이벤트 수집, 자동 분석, 게시된 스킬의 전달 중 무엇이 현재 계정에서 지원되는지 각각 확인해야 한다. 사용자 이벤트를 수집하는 경우에는 전체 화면을 기록하기보다 먼저 필요한 작업 단계와 허용할 필드부터 정하는 편이 좋다.

## 출처

- [CopilotKit Learning SDK 공식 데모 및 발표](https://www.copilotkit.ai/blog/learning-webinar-recap)
- [CopilotKit 개발 문서: Automatic Learning 제공 범위](https://docs.copilotkit.ai/learning)
- [CopilotKit의 SDK 발표](https://x.com/CopilotKit/status/2135059156721865167)
