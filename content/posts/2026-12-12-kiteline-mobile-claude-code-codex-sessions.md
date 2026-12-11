---
title: "Kiteline, 폰에서 Claude Code·Codex 세션 확인"
date: 2026-12-12T00:10:00+09:00
tags: ["Coding Agents","Mobile"]
summary: "Mac·Linux에서 실행 중인 코딩 세션을 폰에서 보고, 권한 요청과 변경사항을 검토하는 Apache 2.0 도구입니다."
draft: false
---

## 무엇이 공개됐나

Kiteline이 12월 11일 공개 출시 안내에서 Claude Code와 Codex 세션을 휴대폰 한 화면에 모으는 기능을 시연했습니다. Mac 또는 Linux에서 서버를 자체 운영하고, 폰에서는 HTTPS 페이지를 홈 화면에 추가하는 구조입니다. 화면은 연출한 샘플 데이터이며, 코드는 Apache 2.0입니다.

변경 화면에서는 수정 파일의 diff를 보고 특정 줄에 메모를 남길 수 있습니다. 폰에서 커밋하거나 푸시하는 권한은 기본적으로 꺼져 있습니다. README는 Claude Code 승인에는 훅 연결, Codex 원격 응답과 승인에는 Kiteline을 통해 시작한 세션이 필요하다고 설명합니다.

## 운영 시 확인할 점

도구는 모델 실행을 폰으로 옮기지 않습니다. 작업은 원래 컴퓨터에서 계속됩니다. 외부 접속 방식을 고를 때는 페어링된 기기의 권한과 해제 방법을 먼저 확인하고, 원격 승인과 저장소 쓰기 권한을 별도로 관리하는 것이 좋습니다.

- [Kiteline 저장소와 문서](https://github.com/kitelinehq/kiteline)
