---
title: "Chrome의 Gemini Skills: 참고 파일과 자동 적용 추가"
slug: "gemini-chrome-skills-reference-files-auto-use"
date: 2026-12-11T04:40:00+09:00
draft: false
tags: ["Chrome","Gemini","업무 자동화"]
summary: "저장한 지침에 참고 파일을 붙이고 관련 대화에서 자동으로 적용하는 Chrome 업데이트를 정리합니다."
---

[Google Chrome 공식 발표](https://x.com/googlechrome/status/2131103415887687919)에 따르면 Chrome의 Gemini Skills에 참고 파일 첨부, 대화로 스킬 만들기, 관련 요청에 자동 적용하기가 추가됐습니다. 미리 저장한 지침을 매번 직접 고르는 대신, Gemini가 필요한 스킬을 골라 쓰게 할 수 있습니다.

## 팀 문서 검토에 적용한다면

예를 들어 공개용 릴리스 노트를 검토하는 스킬에 문체 가이드와 검토 기준을 붙여 두고, 초안을 연 탭에서 적용할 수 있습니다. [Chrome 도움말](https://support.google.com/chrome/answer/16988996?hl=en-um)에 따르면 새 스킬을 만들 때 대화에 참고 파일을 첨부할 수 있고, 기존 스킬에는 `chrome://skills/yourskills`의 **Edit with Gemini**를 통해 추가할 수 있습니다. 참고 자료로 스크립트나 코드 파일을 포함하는 기능은 현재 지원되지 않습니다.

## 자동 적용과 직접 호출을 구분하세요

Chrome의 Gemini가 스킬을 쓰면 답변 생성 중에 스킬 이름이 표시됩니다. 중요한 검토라면 `/`로 직접 호출하고, 자동 선택을 원하지 않는 스킬은 `chrome://skills`에서 자동 적용만 끌 수 있습니다. 이 기능은 활성 탭의 내용을 읽으므로 사내 문서와 민감한 참고 파일은 조직 정책을 먼저 확인해야 합니다.

[지원 지역 안내](https://support.google.com/chrome/answer/17140089?hl=en-GBMicrosoft)에 한국이 포함되지만 새 Skills 경험은 순차 배포됩니다. 최신 Chrome을 쓰더라도 계정별 노출 시점은 다를 수 있고, 관리형 계정은 관리자가 기능을 켜야 합니다.
