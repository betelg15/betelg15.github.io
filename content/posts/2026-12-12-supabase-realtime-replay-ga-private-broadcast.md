---
title: "Supabase Realtime Replay 정식 출시, 놓친 Broadcast 최대 100개 재생"
date: 2026-12-12T00:50:00+09:00
tags: ["Supabase","Realtime"]
summary: "비공개 채널에서 보관한 Broadcast를 재접속 때 가져옵니다. 기본 25개, 최대 100개이며 메시지 순서는 발신자별 기준입니다."
draft: false
---

## 무엇이 바뀌었나

Supabase가 12월 11일 Realtime Replay를 정식 출시했습니다. 클라이언트가 비공개 채널에 다시 접속할 때 저장된 Broadcast 메시지를 가져와, 화면이 잠깐 끊긴 동안 빠진 상태 변경을 반영할 수 있습니다. 재생 기본값은 25개이며 최대값은 기존 25개에서 100개로 올라갔습니다.

재생된 메시지는 실시간 메시지와 같은 Broadcast 핸들러로 오되 재생 여부를 알리는 메타데이터가 붙습니다. 공식 문서가 보장한다고 설명하는 순서는 각 발신자가 보낸 순서입니다. 여러 발신자의 이벤트가 항상 하나의 전역 순서로 정렬된다고 가정하면 안 됩니다. 일반 Broadcast가 모두 자동 저장되는 것도 아닙니다. 비공개 채널과 저장 옵션, 해당 권한이 필요합니다.

## 적용 시 확인할 점

짧은 접속 끊김을 복구하는 기능으로 쓰고, 오래 끊겼거나 재생 건수 상한을 넘었을 때는 원본 상태를 다시 조회하는 경로를 두는 편이 좋습니다. Supabase가 공개한 최근 재생 중앙값 7ms는 서비스 집계이며, 개별 연결이나 사용자 화면까지의 지연을 보장하지 않습니다.

- [Supabase Realtime Replay 정식 발표](https://supabase.com/blog/realtime-replay-generally-available)
