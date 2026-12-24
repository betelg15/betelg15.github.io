---
title: "cPanel Claude 커넥터: 호스팅 관리와 AI의 접근 권한을 나눠서 설계한다"
summary: "12월 18일 공개된 Claude 디렉터리 연동을 확인하고 Meridian과 호스팅 제공자 조건, 읽기 전용과 변경 권한의 차이를 정리합니다."
date: "2026-12-25 06:30:00 +0900"
slug: "2026-12-25-cpanel-claude-connector-hosting-permissions"
tags:
  - AI
  - MCP
  - cPanel
  - Claude
  - 호스팅
---

cPanel은 12월 18일 공식 블로그에서 Claude 커넥터 디렉터리에 cPanel이 추가됐다고 발표했습니다. 기존 관리 화면을 대체한다기보다 대화형 인터페이스로 호스팅 상태를 조회하고 지원되는 작업을 다루는 선택지를 추가한 것입니다.

## 무엇이 새로워졌나

cPanel의 MCP 지원은 이미 도입된 기능입니다. 이번 발표에서 새롭게 강조한 것은 Claude의 공식 커넥터 디렉터리를 통한 접근입니다. 운영자는 자연어로 자신의 계정에 대해 질문할 수 있고, 지원되는 호스팅 관리 기능을 사용할 수 있다는 설명입니다.

모든 호스팅 계정에서 자동으로 이용할 수 있는 것은 아닙니다. 공식 안내의 조건은 cPanel & WHM 138 이상에서 제공되는 Meridian 인터페이스, 연동된 WebPros 계정, 호스팅 제공자가 허용한 사용자 단위 MCP입니다. Claude Team·Enterprise는 조직 소유자의 활성화가 추가로 필요합니다.

## 먼저 읽기 전용으로 검토할 이유

cPanel은 읽기 전용과 변경 가능 권한을 구분하고, 사용자 단위 범위에서 동작한다고 설명합니다. 계정 상태를 파악하는 작업과 실제 설정을 바꾸는 작업은 영향이 다릅니다. 운영 서비스에서는 조회 단계에서 필요한 정보만 제공하고, 변경이 필요한 경우 관리자가 영향 범위와 승인 여부를 직접 확인하는 정책이 적절합니다.

읽기 전용이어도 계정 정보가 연결된 AI 서비스에 전달될 수 있으므로 데이터 민감도에 대한 검토는 필요합니다. 연결 해제와 권한 변경 가능성도 운영 정책에 포함해야 합니다. 기존 서비스의 DNS, 인증서, 배포 등에 대한 변경이 자동으로 승인되는 구조를 피하는 것이 중요합니다.

## 제품 개발 관점

이번 사례는 AI 에이전트가 운영 도구에 접근할 때 사용 편의성뿐 아니라 접근 범위, 권한 구분, 변경 검토를 제품의 첫 단계부터 설계해야 한다는 점을 보여줍니다. 공식 발표와 문서를 기준으로 정리했으며 실제 계정 연결이나 호스팅 설정 변경은 수행하지 않았습니다.

## 출처

- [cPanel 공식 발표 (2026-12-18)](https://www.cpanel.net/blog/products/cpanel-connector-for-claude/)
- [cPanel 공식 X 안내](https://x.com/cPanel/status/2136105384347632095)
- [공식 MCP 문서](https://docs.cpanel.net/cpanel/meridian/getting-started/connect-to-mcp/)
- [Meridian 릴리스 노트](https://docs.cpanel.net/release-notes/meridian-release-notes/)
