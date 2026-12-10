---
title: "Claude Tag, Slack에서 정식 출시: 채널 접근과 비용을 어떻게 설정하나"
date: 2026-12-10T13:51:02+09:00
slug: claude-tag-slack-general-availability
tags: ["Claude", "Slack", "기업 에이전트"]
draft: false
---

Anthropic이 12월 8일 Claude Tag를 Slack용으로 정식 출시했습니다. Team·Enterprise에서 조직 소유자가 워크스페이스를 연결하면 구성원이 Claude가 추가된 채널의 스레드에서 업무를 맡길 수 있습니다. 앞서 다룬 에이전트 인증 표준 WAG의 베타와는 다른 변경입니다. Claude Tag가 정식 출시됐다고 WAG나 Enterprise 관리 API까지 정식이 된 것은 아닙니다.

## 도입할 때 먼저 확인할 세 가지

1. **응답 범위:** 채널에서 태그 없이도 참여할 수 있습니다. 직접 호출할 때만 쓰고 싶다면 채널 설정에서 멘션에만 응답하도록 바꿀 수 있습니다.
2. **검색과 외부 채널:** 기본적으로 참여하지 않은 공개 채널도 검색할 수 있고, 조직 소유자가 이를 제한할 수 있습니다. 비공개 채널은 이 검색 범위에 들어가지 않습니다. 게스트 채널과 Slack Connect에서는 관리자가 별도로 활성화하기 전까지 꺼져 있습니다.
3. **비용과 조직 조건:** 추가 좌석료가 없다는 안내와 채널·그룹 DM의 사용량 기반 과금은 별개입니다. 1:1 DM은 연결한 사용자 좌석에 청구됩니다. 데이터 보존·암호화 키 등 특정 조직 설정은 지원되지 않으므로 도입 전에 공식 제한을 확인해야 합니다.

처음에는 업무용 채널 하나에서 멘션에만 응답하도록 두고, 공개 채널 검색 범위와 비용 한도를 확인한 뒤 확대하는 편이 좋습니다.

출처: [Anthropic 정식 출시 안내](https://claude.com/resources/articles/claude-tag-generally-available-in-slack) · [WAG 베타 안내](https://claude.com/resources/articles/workload-authorization-grant) · [공개 X 게시물](https://x.com/stellargent_lab/status/2130646325045985625)
