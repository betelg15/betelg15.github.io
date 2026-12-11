---
title: "OpenBot의 Google 연결: Gmail·Drive·Calendar 권한은 어떻게 다른가"
date: 2026-12-11T23:10:00+09:00
tags: ["OpenBot","Google Workspace","MCP"]
summary: "OpenBot이 세 연결의 사용 가능 소식을 알렸다. Drive 파일 복사와 Calendar 일정 변경이 가능할 수 있어 읽기 전용으로 가정하면 안 된다."
draft: false
---

[OpenBot 공식 공지](https://x.com/OpenBot_/status/2131388547865497966)는 12월 11일 Gmail, Google Drive, Google Calendar 연결을 사용할 수 있다고 안내했다. [설계 문서](https://github.com/nightly-labs/openbot/blob/main/docs/architecture/integrations.md)에 따르면 Google이 호스팅하는 MCP에 접속하되, Google 로그인 앱과 토큰 갱신에는 OpenBot의 연결 서비스를 쓴다. 이용자가 별도 Google Cloud 프로젝트를 만들 필요는 없다.

## 세 서비스의 쓰기 권한은 다르다

- [Gmail](https://openbot.run/plugins/gmail): 검색·열람과 초안 작성 외에도 라벨과 휴지통 조작이 가능하다. OpenBot 문서상 발송은 받는 사람·본문이 표시된 확인 카드에서 사람이 승인해야 진행된다.
- [Drive](https://openbot.run/plugins/google-drive): 읽을 수 있는 파일을 검색하고, 승인 범위에 따라 파일을 생성하거나 복사한다. 기존 파일을 옮기거나 삭제하는 기능을 소개한 것은 아니다.
- [Calendar](https://openbot.run/plugins/google-calendar): 일정과 빈 시간 조회에 더해, 권한에 따라 일정 생성·수정·삭제와 초대 응답도 가능하다.

공식 문서 기준 Google MCP 서버는 개발자 프리뷰다. ‘메일 하나 찾아 줘’ 같은 읽기 작업이 목적이라면 로그인 동의 화면에서 실제 요청 권한을 먼저 확인해야 한다. Gmail 발송 확인 규칙을 다른 커넥터의 모든 쓰기 작업에도 적용된다고 보면 안 된다.
