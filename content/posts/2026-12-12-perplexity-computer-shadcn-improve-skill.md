---
title: "Perplexity Computer에 shadcn의 Improve 스킬 추가"
date: 2026-12-12T02:00:00+09:00
tags: ["Perplexity","Coding Agents","Code Review"]
summary: "저장소 개선 후보에 파일·라인 근거를 붙이고 구현 계획으로 넘기는 검토용 스킬."
draft: false
---

Perplexity Computer에 shadcn의 **Improve** 스킬이 추가됐다. 공개 스킬 설명은 저장소에서 버그·성능·테스트 공백과 같은 개선 후보를 찾고, 해당 파일·줄을 근거로 우선순위를 매긴 다음 후속 작업 계획을 정리하는 흐름을 제시한다.

제품 방향이나 새 기능 제안은 결함 목록과 별도로 둔다. 예를 들어 재현 가능한 느린 조회 문제와 새 플러그인 도입 제안을 한 순위에서 경쟁시키지 않는 방식이다. 다른 에이전트가 계획을 받아 구현할 수 있지만, 초안의 근거와 정상 동작에 미칠 영향은 별도 검토가 필요하다.

공개 스킬과 제공사 담당자의 배포 안내를 확인했다. 발견 정확도, 저장소 규모별 처리 범위, 사내 저장소 연동 조건은 별도로 검증하지 않았다.

- [Perplexity Improve 스킬](https://www.perplexity.ai/plugins/skills/2b41e076-ae1f-4f97-8aa5-cedfe09b2503)
- [플러그인 배포 안내](https://x.com/jeffgrimes9/status/2131427337908723958)
