---
title: "Sierra Unity: 고객지원 에이전트 설정을 Git 변경으로 검토"
date: 2026-12-12T02:10:00+09:00
tags: ["Sierra","CI/CD","Agents"]
summary: "Agent Studio와 코딩 에이전트의 설정 편집을 같은 브랜치에 기록하는 방식이다."
draft: false
---

Sierra가 12월 11일 **Unity**를 발표했다. Sierra 에이전트의 선언형 설정과 안내 파일을 Git 저장소에 두어, 엔지니어는 기존 코딩 도구를 사용하고 현업 팀은 Agent Studio의 Ghostwriter에서 같은 에이전트를 수정할 수 있다.

Sierra 설명에 따르면 Agent Studio 편집도 동일한 브랜치의 커밋으로 남는다. 따라서 상담 정책 수정과 이를 뒷받침하는 코드 변경을 같은 절차로 검토하고, 특정 버전이 어떤 테스트를 거쳐 배포됐는지 확인할 수 있다. 신규 고객에게 적용되는 플랜과 기존 저장소 연결 범위는 별도로 검증하지 않았다.

도입 시에는 정책·평가·연동 변경을 같은 리뷰에 올리되, 비밀값과 실제 상담 기록을 선언형 설정에 섞지 않는 것이 중요하다.

- [Sierra Unity 발표](https://sierra.ai/blog/unity)
