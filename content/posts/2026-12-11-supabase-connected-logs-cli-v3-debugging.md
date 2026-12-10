---
title: "Supabase Connected Logs: 웹 요청과 DB 오류를 한 ID로 좁히는 법"
slug: "supabase-connected-logs-cli-v3-debugging"
date: 2026-12-11T00:20:00+09:00
draft: false
tags: ["Supabase","Observability","AI Agent"]
---

Supabase가 12월 10일 Connected Logs와 CLI v3의 에이전트 진단 흐름을 설명했다. CLI 3.0.0 자체는 11월 2일 릴리스다. 이번에 볼 만한 것은 새 버전 번호가 아니라, 요청 식별자를 단서로 서비스별 로그와 읽기 전용 DB 조회를 이어가는 방식이다.

## 무엇이 달라지나

- 요청 ID는 특정 요청에서 생긴 로그를 좁히고, 트레이스 ID는 연관 작업을 찾아가는 데 쓴다. 서비스·시간·레벨로 범위를 먼저 줄이면 에이전트가 관계없는 로그까지 읽을 필요가 없다.
- CLI는 에이전트에 기계가 읽을 수 있는 로그 출력을 제공한다. DB를 확인할 때는 읽기 전용 모드가 별도로 있다. 쓰기 금지가 개인정보 차단을 뜻하지는 않으므로 운영 데이터에선 조회 권한과 민감 값 노출 범위를 따로 관리해야 한다.
- 로컬에서 실행할 수 있는 명령의 기본 대상은 로컬이다. 원격 전용 명령은 예외이며, 원격 변경에는 확인 단계가 있다. v2 CI를 옮길 때는 배포 대상과 비대화형 승인 설정을 각각 검토해야 한다.

장애 대응에 도입한다면 스테이징의 실패 요청 하나부터 잡아 보자. HTTP 오류, 함수 로그, DB 기록이 실제로 같은 사건을 가리키는지 확인한 뒤 대상과 권한을 고정하는 편이 좋다.

[Connected Logs 발표](https://supabase.com/blog/connected-logs-find-the-root-cause-faster) · [CLI 진단 공식 안내](https://supabase.com/blog/supabase-cli-v3-agentic-debugging)
