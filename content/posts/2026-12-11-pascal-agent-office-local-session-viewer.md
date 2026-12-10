---
title: "Pascal Agent Office: 코딩 에이전트가 작업 중인지 3D 공간에서 본다"
slug: "pascal-agent-office-local-session-viewer"
date: 2026-12-11T00:30:00+09:00
draft: false
tags: ["Pascal","Developer Tools","AI Agent"]
---

Pascal이 12월 10일 공개 소개한 Agent Office는 코딩 에이전트 세션을 가상 사무실의 인물로 보여주는 MIT 템플릿이다. 저장소에서 코드를 확인할 수 있고, README는 제품 상태를 프로토타입이라고 설명한다.

## 에이전트가 아니라 상태 뷰어

같은 컴퓨터에서 도는 브리지가 Claude Code·Codex·Antigravity의 기존 세션 기록 일부를 읽고, 작업 중·사용자 응답 대기 등의 이벤트로 바꿔 뷰어에 전달한다. 사무실 배치가 에이전트의 권한이나 작업을 제어하는 것은 아니다. 실제 세션을 붙이지 않고 시뮬레이션·리플레이로 화면 동작을 먼저 볼 수도 있다.

README의 기본 브리지는 루프백 주소로만 듣고, 간략화한 이벤트 모드는 작업 제목·브랜치·파일명·명령·질문을 뺀다. 그래도 로컬 프로그램이 세션 기록을 읽는 구조인 만큼 공유 화면에서 무엇이 드러나는지 직접 점검하는 편이 좋다. 배포된 Pascal 장면과 에이전트 로그의 공유 범위도 별개다.

여러 에이전트의 승인 대기를 한눈에 보는 용도라면 흥미롭다. 다만 결과가 정확한지, 변경이 안전한지 판단하는 근거는 여전히 테스트와 변경 내역이다.

[Pascal 발표](https://x.com/pascal/status/2131042027563352553) · [공개 템플릿과 브리지 설명](https://github.com/pascalorg/viewer-templates/tree/main/agent-office)
