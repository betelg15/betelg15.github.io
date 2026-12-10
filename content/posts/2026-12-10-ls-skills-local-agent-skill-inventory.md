---
title: "ls-skills, Claude Code와 Codex의 로컬 스킬을 한곳에서 확인"
date: 2026-12-10T13:51:01+09:00
slug: ls-skills-local-agent-skill-inventory
tags: ["코딩 에이전트", "CLI", "오픈소스"]
draft: false
---

Claude Code와 Codex를 함께 쓰다 보면 설치한 스킬이 홈 폴더, 프로젝트, 플러그인에 흩어집니다. 개발자가 공개한 ls-skills는 이 파일들을 한 번에 훑고 로컬 브라우저 화면에서 보여주는 도구입니다. npm에서 0.0.6 패키지와 공개 저장소를 확인했습니다.

## 무엇을 볼 수 있나

저장소 안내에 따르면 Claude와 Codex의 홈 경로, 현재 프로젝트, Claude Code 플러그인 등을 훑습니다. 스킬 원문을 확인하거나 에디터에서 열 수 있고, 잘못된 것으로 판단한 스킬을 표시합니다. 별도 JSON 출력도 지원합니다. MIT 라이선스이며, 제작자는 스킬을 읽고 표시하는 과정은 로컬에서 동작한다고 설명합니다.

## 숫자를 해석할 때 주의할 점

스킬마다 표시되는 컨텍스트 크기는 점검용 지표입니다. 에이전트가 매 세션 같은 원문을 읽는 것은 아니므로 실제 모델별 토큰 사용량이나 청구액과 같다고 볼 수 없습니다. JSON을 팀에 공유하려면 먼저 경로·스킬 이름 등 사내 정보가 들어 있지 않은지 확인하는 게 좋습니다. 이 글은 공개 문서와 패키지의 확인 결과이며, 설치하거나 로컬 환경에서 실행한 것은 아닙니다.

출처: [공개 소스와 사용 설명](https://github.com/thatbeautifuldream/ls-skills) · [npm 패키지](https://www.npmjs.com/package/ls-skills) · [개발자 공개 X 게시물](https://x.com/milindmishra_/status/2130880671287746976)
