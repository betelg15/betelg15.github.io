---
title: "Claude에 WAG 베타 도입, 에이전트마다 별도 권한을 준다"
date: 2026-12-09T03:12:26+09:00
slug: "anthropic-claude-workload-authorization-grant-beta"
description: "Anthropic이 도입한 에이전트별 OAuth 권한 부여 방식과 IETF 초안, 제품별 베타 범위를 구분합니다."
tags: ["AI", "OAuth", "에이전트"]
draft: false
---

Anthropic이 [Workload Authorization Grant(WAG) 지원](https://claude.com/blog/workload-authorization-grant)을 발표했다. Claude Tag는 공개 베타, Claude Managed Agents는 비공개 베타다. 여러 에이전트가 같은 API 키를 돌려 쓰는 대신, 각 에이전트를 구분하고 필요한 범위의 접근 권한만 줄 수 있게 하는 방식이다.

## 에이전트의 신원과 접근 허용은 다른 결정이다

에이전트가 실행되는 플랫폼은 해당 에이전트를 식별하는 짧은 수명의 서명된 JWT를 발급한다. 대상 시스템의 OAuth 권한 서버는 신뢰하도록 설정한 발급자가 서명했는지 확인한다. 그다음 **무엇을 허용할지는 대상 서버가 자체 정책에 따라 결정**한다. 플랫폼을 한 번 신뢰하도록 구성하면 관리자가 에이전트마다 OAuth 클라이언트를 사전 등록하지 않아도 된다는 것이 [IETF 문서의 설계](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant)다.

가령 모니터링 데이터를 조회하는 에이전트에는 읽기 권한만 주고 설정 변경 권한은 주지 않을 수 있다. 어떤 에이전트가 접근했는지 구분할 근거도 생긴다. 다만 신원을 식별할 수 있다는 것과 액세스 로그가 저절로 남는 것은 다르다. 접근 기록과 권한 경계는 운영하는 쪽에서 설정해야 한다.

## 아직 RFC도, 사용자 위임 방식도 아니다

현재 문서는 IETF의 **개별 Internet-Draft**다. 기존 OAuth JWT 권한 부여 규격인 RFC 7523을 기반으로 하지만 WAG 자체가 IETF에서 승인된 RFC라는 뜻은 아니다. 또 초안의 범위는 에이전트가 **자기 신원으로 수행하는 접근**이다. 로그인한 사용자의 권한을 대신 쓰는 문제는 다른 위임 방식이 필요하다. Anthropic은 Datadog과 PostHog의 MCP 서버 지원을 소개했지만, 모든 OAuth 또는 MCP 서버에서 별도 준비 없이 적용되는 것은 아니다.
