---
title: "OpenCode Rune용 Cua halo 0.3.0, 에이전트가 조작 중인 Windows 창에 표시"
date: 2026-12-11T13:50:00+09:00
draft: false
tags: ["agents", "Windows", "accessibility"]
summary: "창 둘레에 상태를 보여주는 별도 플러그인이며, 조작 허용 여부를 결정하는 기능은 아닙니다."
---

Cua halo 0.3.0은 OpenCode Rune에서 컴퓨터 조작 도구가 대상으로 삼은 Windows 창 둘레에 표시를 그립니다. 이번 릴리스에는 창 테두리만으로 무엇이 움직이는지 알기 어려운 상황을 위해 에이전트가 컴퓨터를 사용 중이라는 라벨이 추가됐습니다.

플러그인은 로컬 cua-driver 도구 호출을 관찰하는 Windows 오버레이입니다. 요구 환경은 Windows와 OpenCode Rune 1.15 이상이며, 다른 컴퓨터 사용 드라이버에서도 같은 방식으로 동작한다는 근거는 없습니다. 프로젝트는 MIT 라이선스이며, 0.3.0 릴리스는 배포 워크플로 의존성을 특정 커밋에 고정하고 설치 파일에 SHA-256 검사를 추가했다고 명시합니다.

이 표시는 사람에게 작업 대상을 알려주지만, 사용자가 조작을 승인했다는 표시도 아니고 접근 정책이나 작업 로그를 대신하지도 않습니다. 제품에 비슷한 오버레이를 넣는다면 대상 창, 실제 입력 여부, 중지·승인 제어를 구분해 보여주는 게 중요합니다.

- [Cua halo v0.3.0 릴리스](https://github.com/anak1n-twelf/opencode-rune-cua/releases/tag/v0.3.0)
- [요구 환경과 오버레이 설명](https://github.com/anak1n-twelf/opencode-rune-cua)
