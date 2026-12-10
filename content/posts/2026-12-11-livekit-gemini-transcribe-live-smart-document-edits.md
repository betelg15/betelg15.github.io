---
title: "LiveKit 음성 받아쓰기에서 이전 문장을 고칠 때: Gemini Smart 모드의 이벤트 처리"
slug: livekit-gemini-transcribe-live-smart-document-edits
date: 2026-12-11T06:50:00+09:00
draft: false
tags: ["LiveKit","Gemini","음성 인식"]
summary: "LiveKit Agents에서 Gemini Transcribe Live 1의 Smart 모드를 쓰면 마지막 발화와 편집된 전체 문서가 별도로 도착한다."
---

LiveKit은 Gemini Transcribe Live 1을 Agents에서 제공한다고 발표했습니다. 이 연동에서 눈여겨볼 부분은 음성으로 앞 문장을 수정할 수 있는 Smart 모드입니다. 기본 Verbatim 모드는 말한 내용을 그대로 옮기지만, Smart는 군더더기와 말하다 고친 부분을 정리합니다. 단순히 자막을 더 깔끔하게 표시하는 옵션으로 보면 문서 편집 이벤트를 놓치기 쉽습니다.

## 마지막 문장을 이어 붙이는 방식이 깨지는 경우

사용자가 음성으로 앞서 입력한 지명을 바꾸면 최종 전사 이벤트의 텍스트에는 이번 턴이 추가하거나 바꾼 부분만 들어옵니다. 편집이 반영된 전체 문서는 음성 이벤트의 `alternatives[0].metadata` 아래 `document`에 있습니다. 삭제만 일어나면 최종 텍스트는 비어 있어도 전체 문서가 달라질 수 있습니다. LiveKit 문서에 따르면 기본 `AgentSession`은 빈 최종 전사를 건너뛰므로, 받아쓰기 편집기를 만들 때는 커스텀 STT 노드에서 메타데이터를 읽어 문서 상태를 갱신해야 합니다.

## 운영에서 확인할 조건

- 관리형 LiveKit Inference에서는 모델 ID가 `google/gemini-transcribe-live-1`이고, 파이썬의 경우 `extra_kwargs`에서 `mode`를 지정합니다. 자체 Google 자격 증명을 쓰는 플러그인 경로는 문서에 베타로 표시됩니다.
- 한국어는 지원 목록에 있습니다. 다만 해당 관리형 모델에는 EU 엔드포인트가 표시되지 않아 데이터 지역 요구가 있다면 먼저 확인해야 합니다.
- Live 세션은 최대 10분이며 재연결 때 모델 쪽 문서가 초기화됩니다. 긴 받아쓰기 제품이라면 앱에 문서 상태를 별도로 보관하고, 재연결 후 삭제나 수정이 어느 문서에 적용되는지 테스트하는 편이 좋습니다.

LiveKit 발표의 지연·정확도 평가는 제공사 경험에 해당합니다. 특히 한국어 통화에서는 일반 추가, 이전 문장 수정, 삭제만 하는 턴을 따로 넣어 최종 텍스트와 전체 문서가 일치하는지부터 확인할 만합니다.

[LiveKit Gemini STT 연동 문서](https://docs.livekit.io/agents/models/stt/gemini/#transcription-mode) · [LiveKit 발표](https://x.com/livekit/status/2131135233894514841)
