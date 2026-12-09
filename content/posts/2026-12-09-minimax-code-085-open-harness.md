---
title: "MiniMax Code 0.8.5, 코딩 에이전트 실행기와 Bunny를 오픈소스로 공개"
date: 2026-12-09T11:21:55+09:00
slug: "minimax-code-085-open-harness"
tags: ["MiniMax", "코딩 에이전트", "오픈소스"]
draft: false
---

MiniMax가 **MiniMax Code 0.8.5**의 코딩 에이전트 실행기와 로컬 런타임을 MIT 라이선스로 공개했습니다. 저장소에는 터미널 UI, 비대화형 CLI, TypeScript·Python SDK, ACP 서버가 포함됩니다. 데스크톱 앱을 내려받을 수는 있지만, 이번에 공개한 소스에 데스크톱 UI는 포함되지 않습니다. 실행기가 오픈소스라는 것과 모델 호출이 무료라는 것도 별개입니다. [공개 저장소](https://github.com/MiniMax-AI/minimax-code)

### 같은 모델을 써도 실행 방식에 따라 토큰이 달라진다

MiniMax는 같은 M4 체크포인트를 8개 실행 환경에서 230개 과제로 비교했습니다. 공개 보고서에서 MiniMax Code는 Claude Code와 비슷한 평가 점수를 기록하면서 토큰 사용량은 57% 적었다고 보고합니다. **MiniMax 자체 평가에서 같은 M4를 연결한 비교**이며, 각 제품의 기본 모델을 쓴 결과나 실제 팀의 청구액을 비교한 수치는 아닙니다. 도입할 때는 자체 저장소에서 완료율, 토큰 사용량, 사람이 검토에 쓴 시간을 함께 재는 편이 낫습니다. [기술 보고서](https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf)

장기 작업을 조율하는 **Bunny**도 미리보기로 공개했습니다. 진행 목표와 작업 상태를 SQLite에 남기고 오래된 대화 구간을 요약해, 여러 작업을 이어가되 매번 전체 대화를 다시 처리하지 않도록 설계했습니다. 소스가 공개됐더라도 배포된 제품에서 Bunny를 바로 쓸 수 있는지는 계정별 제공 여부에 따라 달라집니다. [Bunny 공개 범위](https://github.com/MiniMax-AI/minimax-code#bunny-coordinator-preview)
