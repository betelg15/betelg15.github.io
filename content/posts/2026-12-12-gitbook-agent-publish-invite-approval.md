---
title: "GitBook Agent, 사이트 발행·멤버 초대 전에 승인 요청"
date: 2026-12-12T01:40:00+09:00
tags: ["GitBook","Agents","Documentation"]
summary: "문서 수정 제안과 공개 또는 접근 권한을 바꾸는 실행을 구분하는 업데이트."
draft: false
---

GitBook은 12월 11일(현지 발표 기준) **GitBook Agent**가 사이트 발행이나 멤버 초대처럼 영향이 큰 작업 전에 확인을 요청하도록 바꿨다고 발표했다. 승인 카드에는 실행에 따른 영향을 설명한다. 기존 문서 변경 요청을 작성하는 동작과 팀 밖에 영향을 주는 동작을 구분하는 업데이트다.

같은 발표에는 Jira 티켓에 gitbook 라벨을 붙이면 문서 변경 요청을 만들고, 이를 병합하면 티켓을 Done으로 옮기는 흐름도 포함됐다. GitBook의 Linear 공식 통합은 별도로 티켓 문맥을 문서 변경에 활용한다고 설명한다.

실제 팀에서는 테스트 공간에서 누가 발행·초대를 승인할 수 있는지와, 병합 후 Jira 상태 변경이 팀의 검수 절차와 맞는지를 확인할 만하다. 모든 작업에서 승인이 요구된다는 뜻은 아니며, 적용 플랜과 개별 워크스페이스 정책은 확인하지 않았다.

- [GitBook 공식 발표](https://x.com/GitBookIO/status/2131415761214201899)
- [GitBook Agent 문서 편집 안내](https://gitbook.com/docs/gitbook-agent/write-and-edit-with-ai) · [Linear 통합](https://www.gitbook.com/integrations/linear-channel)
