---
title: "Claude Code 2.1.339, 전 플랫폼 바이너리에 Bun 사전 컴파일 적용"
date: 2026-12-09T06:02:30+09:00
slug: claude-code-2-1-339-bun-aot
tags: ["Anthropic","Claude Code","Bun"]
draft: false
---

Anthropic의 [Claude Code 2.1.339 변경 이력](https://code.claude.com/docs/en/changelog#2-1-339)은 모든 플랫폼용 바이너리를 실행 전에 컴파일하는 방식으로 바꿨다고 안내한다. 기존에도 Bun으로 실행 파일을 만들었지만, 이번에는 사전 컴파일 범위를 넓혔다. 모델 성능 변경이 아니라 로컬 CLI 실행 방식의 변경이다.

Bun 개발자 Jarred Sumner의 [비교 자료](https://x.com/jarredsumner/status/2130400680649359760)는 2.1.337 대비 2.1.339의 메모리 사용량 중앙값이 macOS에서 59%, Linux에서 41%, Windows에서 40% 감소했다고 보고한다. 같은 비교에서 CPU 사용량은 각각 43%, 44%, 40% 줄었다. 시작 시간이 20% 짧아졌다는 수치와 바이너리 크기가 22% 줄었다는 수치도 개발자 발표에 따른 것으로, 모든 환경에 적용되는 보장값은 아니다.

호환성도 달라졌다. 변경 이력은 새 바이너리가 BUN_INSPECT와 대부분의 BUN_OPTIONS 플래그를 무시하며, Linux와 macOS에서는 최소 540KB의 스택 한도가 필요하다고 명시했다. 환경 변수를 붙여 실행하거나 제한된 빌드 환경에서 CLI를 쓰는 팀은 업그레이드 뒤 스크립트가 그대로 동작하는지 확인할 만하다.

출처: [Claude Code 변경 이력](https://code.claude.com/docs/en/changelog) · [Bun 개발자 측정 자료](https://x.com/jarredsumner/status/2130400680649359760)
