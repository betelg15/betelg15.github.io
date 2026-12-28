---
title: "Claude OpenTelemetry 정식화: 앱 요청과 모델·MCP 실행을 하나의 트레이스로"
summary: "12월 15~16일 Claude API 추적 범위가 확장되고 OpenTelemetry 내보내기가 정식화됐다. SDK 추적과 서버 추적을 나누고 민감정보 수집 설정을 살핀다."
date: "2026-12-29 06:30:00 +0900"
slug: "2026-12-29-claude-opentelemetry-ga-sdk-api-spans"
tags: ["AI", "Claude", "OpenTelemetry", "백엔드"]
---

12월 28일 X에서 Anthropic SDK의 OpenTelemetry 추적 기능이 다시 소개됐다. 신규 기능의 근거는 12월 15~16일 공식 릴리스 노트다. 16일부터 내보내기 기능이 베타를 벗어났으며, 텔레메트리 목적지 API에서 이전 베타 헤더가 필수가 아니게 됐다.

## 추적 범위

애플리케이션 안에서 SDK가 생성하는 추적 정보와 Claude API 내부에서 기록하는 추적 정보는 별개다. 앱 쪽에서는 사용자 요청 아래에 SDK 호출과 앱이 실행한 도구의 시간을 기록한다. 서버 쪽에서는 모델 실행이나 서비스가 호출한 도구 등 API 내부의 작업을 확인할 수 있다. 두 정보를 연결하면 어디에서 지연과 비용이 발생했는지 추적하기 쉬워진다.

12월 업데이트는 다음 범위를 확장했다.

- OpenAI 호환 채팅 엔드포인트 요청과 서버가 보내는 MCP 호출을 추적한다.
- Advisor 모델 호출과 Managed Agents의 컨텍스트 압축 과정도 하위 모델 요청으로 기록한다. 기존에 압축 스팬에서 모델·토큰 수치를 읽던 집계는 변경된 위치를 확인해야 한다.
- Anthropic이 관리하는 Google Cloud 서비스에도 API 추적을 제공한다.

## Java 서비스에 적용한다면

공식 SDK 안내는 Java 의존성 3.27.0, OpenTelemetry API 1.57.0 이상을 예시로 든다. 첫 호출 전에 앱의 tracer provider를 등록하고 기존 HTTP 자동 계측과 중복 여부를 점검하는 것이 좋다. 한 요청에 SDK와 API 스팬의 이름이 같더라도 종류와 서비스 명을 기준으로 구분할 수 있다.

## 운영상 주의할 점

메타데이터 중심 모드부터 시작해 지연, 토큰, 도구 호출 횟수 등 필요한 값만 저장하는 것이 합리적이다. 전체 콘텐츠 추적을 활성화하면 요청·응답이 관측 도구에 전달될 수 있다. 고객 문서와 인증 정보가 섞인 서비스는 수집 항목 및 접근 권한을 먼저 검토해야 한다. 사용자를 구분할 필요가 있더라도 이메일 대신 별도의 불투명한 식별자를 사용한다.

## 출처

- [Claude Platform 12월 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview)
- [Anthropic SDK OpenTelemetry 안내](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk)
- [API와 SDK 추적 개요](https://platform.claude.com/docs/en/manage-claude/opentelemetry)
- [X에서 확인한 소개](https://x.com/adocomplete/status/2137654827064988131)
