---
title: 'Codex CLI 0.175.0: Cloud 실행 스크립트를 바꿔야 하는 이유'
date: 2026-12-10T22:10:00+09:00
draft: false
slug: codex-0175-noninteractive-cloud-exec
tags: [AI, 개발도구]
---

OpenAI가 12월 9일 공개한 Codex CLI 0.175.0에서는 기존 `codex cloud`와 `codex apply` 명령이 제거됐습니다. 스크립트에서 Cloud 작업을 실행할 때는 새 `codex exec --cloud` 경로를 사용합니다. Cloud 기능 자체가 사라진 것은 아니지만, 옛 명령을 그대로 호출하는 스크립트는 업그레이드 전에 손봐야 합니다. [공식 릴리스](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

## 스크립트 이관에서 달라지는 것

- 새 Cloud 작업은 저장된 ChatGPT 로그인으로 제출합니다. `--cloud-env`로 저장된 환경을 지정하거나 작업 디렉터리의 GitHub 원격 주소에서 프로젝트를 찾게 할 수 있습니다. 기존 Cloud 스레드는 UUID로 이어갈 수 있습니다.
- `--json`을 쓰면 JSONL로 결과를 받을 수 있습니다. 승인이 필요하거나 추가 입력을 기다리는 상태에서는 비대화형 실행이 오류로 종료될 수 있으므로, 종료 코드를 확인한 뒤 결과를 소비하는 편이 안전합니다.
- `codex exec --cloud`는 Cloud 작업 실행 경로이지, 예전 `codex apply`처럼 로컬 작업 트리에 패치를 적용하는 대체 명령은 아닙니다. 두 호출을 스크립트에서 별도로 찾아 이관해야 합니다.

비중요 작업으로 환경 선택, 결과 파싱, 오류 처리부터 확인한 뒤 기존 자동화를 바꾸는 편이 좋습니다. 이 글은 공식 릴리스와 병합 기록을 대조한 결과이며 실제 계정에서 실행을 재현하지는 않았습니다.

[Cloud 비대화형 실행 변경사항](https://github.com/openai/codex/pull/65586) · [기존 두 명령 제거](https://github.com/openai/codex/pull/65173) · [X 제보](https://x.com/aburacadabra_/status/2130995967214387373)
