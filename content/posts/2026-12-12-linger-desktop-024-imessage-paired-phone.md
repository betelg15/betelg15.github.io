---
title: "Linger Desktop 0.2.4: macOS iMessage와 원격 휴대폰 연결"
date: 2026-12-12T01:50:00+09:00
tags: ["Local AI","Linger","macOS"]
summary: "로컬 추론과 외부 채널 전달의 경계를 구분해야 하는 개인 에이전트 업데이트."
draft: false
---

Linger Desktop **0.2.4** 릴리스 노트에 iMessage·WeChat 채널과 휴대폰 연결 기능이 추가됐다. iMessage는 macOS에서 별도의 두 번째 Apple ID를 쓰고 대화가 별도 작업방으로 연결되는 방식이다. 휴대폰은 같은 Wi-Fi 또는 Tailscale 경로를 사용할 수 있으며 Relay 사용 여부를 선택할 수 있다고 설명한다.

출시 소개는 8GB VRAM에서 Qwen4-35B-A3B를 구동한 자체 예도 공개했다. 이는 모든 8GB 카드에서 별도 시스템 메모리 없이 전체 모델이 올라간다는 뜻이 아니다. 추론을 로컬에서 돌리더라도 외부 메시징 경로와 외부 모델·음성 서비스의 처리 범위는 각각 확인해야 한다.

릴리스 문서의 연결 조건을 확인했지만 실제 계정 연결이나 성능 측정은 하지 않았다.

- [Linger Desktop 0.2.4 릴리스](https://github.com/simplexai-labs/linger/releases/tag/desktop-v0.2.4)
- [프로젝트 저장소](https://github.com/simplexai-labs/linger)
