---
title: "Gemini 플러그인을 제거해도 앱 연결은 남는다: 설치와 권한 해제의 차이"
summary: "Google Cloud의 12월 31일 연말 회고와 12월 23·29일 갱신된 공식 관리 문서를 대조했다. 플러그인 제거, 작업별 연결 끄기, 커넥터 권한 해제는 서로 다른 상태 변경이다."
date: "2026-12-31 15:10:00 +0900"
slug: "2026-12-31-gemini-plugin-uninstall-connector-access-lifecycle"
tags: ["Gemini", "Google Cloud", "MCP", "기업 AI", "권한 관리"]
---

12월 31일 Google Cloud Partners는 올해의 Gemini 에이전트 통합 생태계를 다시 소개했다. 20개 이상의 파트너 플러그인과 300개 이상의 MCP 커넥터는 12월 9일 발표에 이미 포함된 숫자다. 새로 늘어난 개수로 해석할 수 없다. 이번에는 12월 23일과 29일 갱신된 Enterprise 계열의 공식 문서에서 실제 운영 시 중요한 차이를 확인했다.

## 플러그인을 제거한 뒤 무엇이 달라질까

플러그인은 업무 스킬, 외부 서비스 연결, 시작 프롬프트를 묶는 단위다. 하나의 연결을 여러 업무에서 공유할 수 있기 때문에, 플러그인 설치와 외부 데이터 접근 상태는 독립적으로 관리된다.

| 동작 | 공식 문서에 설명된 결과 |
| --- | --- |
| 사용자가 플러그인을 제거 | 해당 스킬이 작업에서 사라지지만 연결된 커넥터는 유지될 수 있다. |
| 현재 작업에서 커넥터 끄기 | 해당 작업의 새 조회를 중단한다. 다른 작업과 기존 문맥 또는 메모리에 저장된 정보까지 지우는 기능은 아니다. |
| 사용자가 별도 커넥터 연결 해제 | 새 작업의 해당 콘텐츠 접근을 차단한다. 과거 작업은 영향을 받지 않는다. |
| 관리자가 조직의 플러그인을 비활성화 | 조직 사용자가 그 플러그인을 사용할 수 없게 된다. 다른 업무가 사용하는 별도 커넥터 설정은 유지된다. |

특히 관리 문서에 따르면 플러그인을 활성화하는 것은 조직 전체에 대한 가용성 설정이며, 특정 사용자나 그룹으로 플러그인 자체의 제공 범위를 제한하는 기능은 명시되어 있지 않다. 다만 실제 커넥터 접근은 개별 데이터 시스템의 권한과 관리자 정책에 따르며, 기본 제공 연결 등 예외도 있다.

## 기업 내부 적용 시 확인할 세 가지

- **기능 가용성:** 어떤 스킬과 연결이 사용자에게 노출되는가.
- **실제 접근:** 연결이 살아 있는지, 조회가 필요한 데이터로만 제한되는지.
- **외부 변경:** 실행할 동작과 대상이 무엇인지 확인하고 중요한 변경에 사람의 승인을 요구하는가.

작업에서 연결을 끄거나 플러그인을 제거하는 것만으로 데이터 접근이 모두 철회되었다고 판단하지 않는 것이 핵심이다. 공식 관리 문서는 연결 해제 뒤에도 과거 작업의 내용은 영향을 받지 않는다고 설명한다. 그 정보의 삭제 여부와 보존 정책은 별도로 확인해야 한다.

예를 들어 조직에서 자체 업무 플러그인의 수명주기를 설계한다면 실제 업무 데이터가 아닌 가상의 프로젝트와 최소 권한 테스트 계정으로 설치, 제거, 연결 해제 상태를 비교할 수 있다. 각 상태에서 새 작업의 조회 가능 여부와 기존 작업의 표시 여부를 분리해 확인하는 방식이다. 이 글에서는 실제 조직 계정이나 데이터를 이용한 테스트를 하지 않았다. Google의 제품 범위 및 관리 옵션은 플랜에 따라 달라질 수 있다.

## 출처

- [Google Cloud Partners의 12월 31일 X 게시물](https://x.com/gcloudpartners/status/2138379602590322877)
- [Google Cloud 2026년 연간 회고](https://cloud.google.com/blog/products/gcp/the-year-in-google-cloud-2026)
- [파트너 플러그인 공식 발표, 12월 9일](https://cloud.google.com/blog/topics/partners/introducing-partner-plugins)
- [플러그인 사용자 문서, 12월 23일 갱신](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/plugins)
- [커넥터 관리 문서, 12월 29일 갱신](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/web/customize-connectors)
- [관리자 플러그인 문서](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/admin/manage-plugins)
- [관련 글: MCP 연결과 업무 절차의 차이](https://betelg15.github.io/posts/gemini-agent-partner-plugins-mcp-skills/index.html)
