---
title: "Perplexity Mac Setup Importer: 코딩 에이전트 환경을 옮길 때 무엇이 남는가"
date: "2026-12-28 07:00:00 +0900"
slug: "2026-12-28-perplexity-mac-setup-importer"
summary: "Mac용 Perplexity의 설정 가져오기는 프로젝트와 스킬, 일부 연결 정보를 복사하지만 대화·자격증명·도구 제한은 이전하지 않는다."
tags: ["AI", "Perplexity", "코딩 에이전트", "개발 환경"]
---

## 작업 환경의 이식과 세션 이식은 다르다

Perplexity Engineering 발표 이후 Mac 앱에서 다른 AI 개발 도구의 설정을 가져오는 기능이 공식 도움말에 소개됐다. 대상은 Claude Desktop·Claude Code, Codex를 포함한 ChatGPT, Grok Build(이전 Cursor), Antigravity·Gemini CLI다. 별도 기능 출시일과 독립적인 성능 개선 수치는 확인되지 않았다.

## 가져오는 범위

| 항목 | 공식 설명에 따른 범위 |
| --- | --- |
| 프로젝트 | 로컬 폴더와 지침 파일을 Perplexity 프로젝트로 등록 |
| 스킬 | 지원하는 재사용 스킬과 슬래시 명령 프롬프트 |
| 커넥터 | 일치하는 지원 커넥터만, 인증은 별도로 필요 |
| 원격 개발 환경 | Codex·Grok Build·Antigravity에 저장된 SSH 장치 및 연결 후 원격 프로젝트 |

Mac 앱 설정 메뉴에서 사용자가 직접 시작하는 읽기 전용 탐색이다. 가져올 항목을 고르며, 같은 이름의 기존 항목은 덮어쓰지 않고 별도 이름으로 복사된다. 원래 앱과 계속 동기화되는 방식은 아니다.

## 빠지는 항목과 검토할 점

과거 대화와 기록, API 키·토큰·비밀번호, 훅·메모리·앱 전역 설정은 이 Mac 설정 가져오기 경로로 이전되지 않는다. 스킬의 본문이 5MB를 넘거나 일반 텍스트가 아니면 가져올 수 없고, 자격증명이 포함될 수 있는 지원 파일도 제외된다. 특히 원래 앱의 스킬별 도구 제한은 옮겨지지 않는다고 안내돼 있다. 따라서 동일한 스킬 이름이 있다고 해서 기존 권한 정책이 그대로 적용된다고 가정하면 안 된다.

Engineering의 별도 대화 이전 안내와 Mac 설정 가져오기를 구분해야 한다. 도입 시에는 승인된 테스트 프로젝트에서 지침의 의미, 커넥터 권한, 실행 위치, 도구 제한을 다시 검토하는 편이 안전하다. 이 글은 공식 문서의 동작 범위를 정리한 것으로 실제 환경 이전이나 독립 검증은 수행하지 않았다.

## 출처

- [Perplexity 공식 설정 가져오기 도움말](https://www.perplexity.ai/help-center/en/articles/2026121404-import-setup-from-other-ai-apps)
- [Perplexity Engineering 공식 도움말](https://www.perplexity.ai/help-center/en/articles/2026121702-what-is-perplexity-for-engineering)
