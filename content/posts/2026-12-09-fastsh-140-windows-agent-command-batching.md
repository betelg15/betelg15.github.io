---
title: "fastsh 1.4.0: Windows 코딩 에이전트에서 명령을 묶어 실행하는 Rust 도구"
date: 2026-12-09T12:30:00+09:00
slug: fastsh-140-windows-agent-command-batching
tags: ["Windows", "Rust", "코딩 에이전트", "MCP"]
draft: false
---

fastsh 1.4.0이 공개됐습니다. Windows 10·11 x64용 Rust 도구로, 코딩 에이전트가 명령을 호출할 때마다 새 셸을 띄우는 대신 실행 중인 MCP 서버에 명령을 전달합니다. 자주 쓰는 파일 검색·텍스트 처리 작업을 내장하고, 여러 명령을 한 번의 요청에 묶어 호출 횟수를 줄이는 방식입니다.

## 38배와 48%는 서로 다른 측정값

개발자의 Windows 11 벤치마크에서 Antigravity IDE의 **도구 실행 시간**은 38.0초에서 1.0초로 줄었습니다. 같은 비교에서 에이전트 작업 **전체 시간**은 61.5초에서 20.9초로 줄어 약 2.9배였습니다. Claude Code CLI의 별도 비교에선 API 지출이 0.43달러에서 0.22달러로 줄었습니다. 이 수치는 실행기 교체뿐 아니라 명령을 묶어 호출한 효과도 포함하며, 다른 저장소나 모델에서 재현된 절감률은 아닙니다.

## 적용 전에 볼 점

프로젝트는 MIT 라이선스입니다. 1.4.0 릴리스는 사전 빌드된 바이너리가 Windows Authenticode로 서명되지 않았다고 명시하고 SHA-256 체크섬을 제공합니다. 또 설치 방식에 따라 에이전트 설정이나 훅이 바뀔 수 있으므로, 기존 승인 정책을 그대로 유지한 별도 테스트 환경에서 전체 작업 시간과 변경 범위를 먼저 비교하는 편이 좋습니다.

출처: [fastsh 1.4.0 릴리스](https://github.com/QwinkleTee/fastsh/releases/tag/v1.4.0), [공식 저장소와 벤치마크 표](https://github.com/QwinkleTee/fastsh).
