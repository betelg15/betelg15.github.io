---
title: "GitHub Copilot에 Claude 5.6 정식 추가: Opus·Sonnet의 요금제와 데이터 정책 차이"
date: "2026-12-22 07:33:00 +0900"
slug: "2026-12-22-github-copilot-claude-56-plan-retention"
tags: ["GitHub Copilot", "Claude", "Anthropic", "데이터 보존"]
summary: "Copilot에서 두 5.6 모델을 쓸 수 있게 됐다. 개인 요금제와 조직 관리자 정책은 같지 않다."
---

GitHub가 12월 21일 [Claude Opus 5.6과 Sonnet 5.6을 Copilot에 정식 추가했다](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/). Anthropic의 모델 공개와 별개로, 이번 변경은 Copilot 앱·CLI·Visual Studio Code 등에서 모델을 선택할 수 있게 된 것이다.

## 어떤 요금제에서 쓸 수 있나

Copilot Pro에서는 Sonnet 5.6이 제공되지만 Opus 5.6은 제공되지 않는다. GitHub 공지에 따르면 두 모델 모두 Pro+, Max, Business, Enterprise에서 제공된다. 조직 계정에서는 플랜에 포함되는 것과 관리자가 해당 모델을 켜는 것이 별개다. 제공 계획만으로 특정 조직의 모델 선택기에 이미 나타난다고 단정할 수 없다.

## Opus는 조직의 데이터 설정이 중요하다

GitHub는 무보존(ZDR)이 적용되지 않으면 Anthropic이 안전 분류기를 운영하기 위해 Opus 5.6의 프롬프트와 출력을 보존한다고 설명한다. 해당 데이터는 Anthropic 모델 학습에 쓰이지 않는다고 명시했다. 무보존 적용 자격이 있는 기업은 정상 기본 모델 정책을 따르며, 그 외 조직에서는 Opus 5.6이 기본적으로 꺼져 있고 관리자가 고지를 확인한 뒤 켜야 한다. Sonnet 5.6은 일반 기본 정책을 따른다. 새 모델부터 선택하기 전에 조직의 승인 범위와 데이터 처리 조건을 확인할 이유다.

GitHub는 초기 내부 테스트에서 이전 세대보다 더 많은 터미널·다단계 코딩 과제를 해결했다고 보고했다. 특정 조직 코드나 작업에서 같은 개선이 보장되는 것은 아니다. 반복적인 수정을 맡길 모델을 고른다면, 테스트 통과 여부와 검토·재작업 시간부터 같은 과제에서 비교하는 편이 유용하다.
