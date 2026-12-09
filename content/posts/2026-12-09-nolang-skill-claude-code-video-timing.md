---
title: "NoLang Skill 영상 제작 비교: 293초 대 112~146초를 어떻게 읽을까"
date: 2026-12-09T13:52:22+09:00
slug: nolang-skill-claude-code-video-timing
tags: ["NoLang","Claude Code","영상 생성"]
draft: false
---

[Claude Code 연구소의 공개 비교](https://www.claude-code-lab.com/blog/nolang-skill-claude-code)에서는 같은 주제의 60초 설명 영상이 스킬 없는 Claude Code에서 293초, NoLang Skill을 연결한 경우 요청 작성 시간을 포함해 추정 112~146초 걸렸습니다. 두 조건을 각각 한 번 실행한 사례로, 일반적인 속도 차이나 모델 자체의 처리량을 측정한 벤치마크는 아닙니다.

## 비교 대상은 Claude의 속도가 아니라 제작 방식입니다

[NoLang 공식 문서](https://no-lang.com/en/feature/nolang-skill)에 따르면 이 스킬은 에이전트가 NoLang에 영상 제작을 요청하도록 연결합니다. 결과는 NoLang의 영상 제작 경로를 거쳐 반환됩니다. 같은 모델에서 한 옵션만 켜고 끈 비교로 읽으면 안 됩니다. 결과물 품질도 정해진 기준으로 반복 채점한 수치가 아니라 공개 사례의 관찰입니다.

팀에서 검토한다면 반복 제작하는 영상 유형으로 몇 차례 비교하면서 초안 시간뿐 아니라 자막·발음 수정, 재생성 횟수, 최종 전달까지 걸린 시간과 비용을 함께 확인하는 게 좋겠습니다.
