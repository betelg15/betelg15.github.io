---
title: "GitHub Copilot Fusion Max, 코딩 평가 60점과 과제당 비용 공개"
date: 2026-12-09T06:21:43+09:00
slug: github-copilot-fusion-coding-agent-benchmark
tags: ["GitHub","Copilot","코딩 벤치마크"]
draft: false
---

GitHub가 [Copilot Fusion Max 평가 결과와 설계](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)를 공개했다. Fusion은 요청에 따라 여러 모델을 조합하는 기능이다. 이번 결과는 Fusion 출시 자체가 아니라, 어떤 실행 환경과 비용을 기준으로 비교했는지에 대한 후속 자료다.

### 60점은 Copilot CLI에서 측정한 값

12월 4일자 Artificial Analysis Coding Agent Index v2.1에서 GitHub Copilot CLI의 Fusion Max는 17개 평가 대상 중 60점으로 1위였다. GitHub가 인용한 표에서 과제당 비용은 **4.13달러**였고, Claude Code의 Opus 5.5 Max 조합은 58점에 **12.61달러**였다. 약 3분의 1이라는 표현은 이 두 조합의 해당 실험 비용 비교다. 표는 공개 API 정가를 기준으로 하며 프로모션과 구독 요금은 반영하지 않았다.

### VS Code의 비교는 별도 기능

[VS Code 문서](https://code.visualstudio.com/docs/agents/run/compare-models)는 같은 코드 과제를 격리된 작업 트리에서 나란히 실행해 변경점과 테스트 결과를 비교하는 방법을 설명한다. 다만 [모델 선택 가이드](https://code.visualstudio.com/docs/agents/guides/choose-a-model)에 따르면 Compare Models에 Fusion이나 Auto를 직접 넣는 방식은 지원하지 않아 Fusion은 별도 실행과 비교해야 한다. CLI 순위가 IDE의 모든 작업에서도 같다고 해석할 수는 없다.

출처: [GitHub 기술 블로그](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) · [VS Code 모델 비교 문서](https://code.visualstudio.com/docs/agents/guides/choose-a-model) · [VS Code 공식 발표](https://x.com/code/status/2130407068670599228)
