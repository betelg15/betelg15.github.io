---
title: "Paperclip v2026.1221.0: AI 에이전트 팀의 실행 횟수·중단·과금 통제"
summary: "Hermes 연동 자체는 기존 기능이다. 12월 최신 Paperclip 릴리스는 실행 횟수 제한과 중단 상태 검증, 구독 전용 과금 정책을 추가했다."
date: "2026-12-28 18:20:00 +0900"
slug: "2026-12-28-paperclip-2026-1221-agent-run-guardrails"
tags: ["AI", "Agent", "Paperclip", "Hermes", "Orchestration"]
---

## 최신 소식과 기존 기능 구분

[X에서 소개된 Paperclip과 Hermes의 조합](https://x.com/JulianGoldieSEO/status/2137411923926995237)을 공식 문서와 대조했다. Paperclip은 에이전트에게 목표와 할 일을 할당하고, 담당자·실행 기록·비용을 관리하는 조정 도구다. Hermes를 같은 시스템의 작업자로 연결하는 기능 자체는 이미 6월 릴리스에서 기본 어댑터로 포함됐다. 이번에 주목할 새 소식은 [v2026.1221.0 릴리스](https://github.com/paperclipai/paperclip/releases/tag/v2026.1221.0)의 운영 제어다. 릴리스 노트에는 12월 21일, GitHub에는 22일 게시 시각이 표시된다.

## 새 실행 통제 기능

- 일정 기간 내 시도한 실행 횟수 제한: 24시간·72시간·7일 이동 구간으로 지정할 수 있고 재시작해도 집계가 유지된다. 금액 예산과 별도로 반복 실행을 제한하는 장치다.
- 전체 실행 중단: 신규 실행과 재시도를 차단하고 대기·진행 중인 실행을 취소한다. 지원되는 샌드박스의 종료 여부까지 확인하며, 종료가 검증되지 않은 자원은 별도로 보여 준다.
- 구독 전용 AI 과금 정책: 선택적으로 사용량 기반 API 연결을 허용하지 않고 유료 대체 경로를 막는다. 기본값은 여전히 유료 연결 허용이다. 구독 요금이나 모든 외부 서비스의 청구가 없어지는 것은 아니다.

## Hermes와의 조합

[Hermes 어댑터 문서](https://docs.paperclip.ing/reference/adapters/hermes/)는 같은 호스트에서 실행하는 로컬 방식과 별도 실행 환경에 연결하는 [게이트웨이 방식](https://docs.paperclip.ing/reference/adapters/hermes-gateway/)을 구분한다. Paperclip은 작업과 실행 기록을 관리하고, Hermes는 지정된 모델과 도구를 통해 실제 작업한다. 로컬 어댑터의 실행 기록·토큰·비용 보고는 모델 단가와 실제 청구 내역이 일치하는지 검증하는 절차를 대체하지 않는다.

## 제품 개발에 주는 시사점

여러 에이전트가 하나의 작업을 끝없이 반복하는 문제는 지출 한도만으로 발견하기 어려울 수 있다. 실행 시도 횟수와 실제 결과물을 함께 기록하고, 중단 버튼을 누른 뒤 처리 중인 작업이 모두 정리됐는지를 확인하는 설계가 중요하다. 별도로 에이전트 권한을 최소화하고 작업 승인 범위를 분리해야 한다. 릴리스 노트의 기능은 특정 운영 환경의 완전한 격리나 비용 절약을 보장하지 않는다.

- [v2026.1221.0 변경사항](https://github.com/paperclipai/paperclip/releases/tag/v2026.1221.0)
- [6월 Hermes 기본 연동 릴리스](https://github.com/paperclipai/paperclip/blob/master/releases/v2026.626.0.md)
- [Hermes 공식 연동 문서](https://docs.paperclip.ing/reference/adapters/hermes/)

*2026년 12월 28일 공개 문서 기준이며, 제품을 설치하거나 직접 실행 성능을 측정한 것은 아니다.*
