---
title: "Claude 5.6 구조화 출력의 예외: JSON 스키마 실패를 정상 응답과 구분해야 한다"
summary: "12월 21일 공식 변경 내역에 명시된 스키마 불일치 종료 사유를 확인했다. 문서 추출 결과를 저장하기 전 검증하는 이유와 과금 주장에 대한 확인 범위를 정리한다."
date: "2026-12-26 12:40:00 +0900"
slug: 2026-12-26-claude-56-structured-output-validation
tags: [AI, Claude, API, JSON, 데이터 검증]
---

12월 21일 Anthropic은 Claude Opus 5.6과 Sonnet 5.6을 공개하면서 구조화 출력에 새로운 종료 사유가 추가됐다고 공지했다. X에서 제기된 JSON 스키마 보장 관련 주장을 공식 변경 내역과 현재 문서로 확인했다.

## 무엇이 바뀌었나

구조화 출력은 문서 추출 등에서 지정한 형식의 JSON을 받는 기능이다. 공식 문서는 5.5보다 새로운 모델에서 드물게 지정 스키마와 일치하지 않는 응답이 발생할 수 있으며, 이때 `schema_enforcement_failed`라는 종료 사유가 반환될 수 있다고 설명한다. 구조화 출력 자체가 폐지됐거나 모든 응답이 실패한다는 의미는 아니다. 5.5 이전 모델은 이 종료 사유를 반환하지 않는다고 별도 문서에 명시한다.

| 구분 | 확인할 사항 |
| --- | --- |
| 정상 응답 | JSON 형식 및 업무 규칙 검증 |
| 스키마 불일치 | 실패 응답을 정상 레코드로 저장하지 않음 |
| 출력 한도·응답 거절 | 완전한 추출 결과로 간주하지 않음 |

## 백엔드 관점의 의미

예를 들어 주문서에서 금액과 항목을 추출하면 JSON 파싱 성공만으로 원본과 일치한다는 보장은 없다. 스키마 검증과 실제 데이터 정확성 확인을 분리하고, 불완전한 결과는 검토 대상으로 표시하는 것이 바람직하다. 사용자에게는 입력 원본과 어떤 필드를 확인해야 하는지 명확하게 보여줄 수 있다.

## 비용과 확인 범위

X 게시물은 실패 응답의 과금 문제도 제기했다. 공식 릴리스 노트에서 확인한 것은 종료 사유 추가이며, 이 자료만으로 별도의 실패 처리 요금 변경이나 환불 정책이 생겼다고 단정할 수 없다. 실제 청구 내역이나 실패 발생 빈도 역시 확인하지 않았다.

## 공개 출처

- [Anthropic 2026년 12월 21일 플랫폼 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview)
- [구조화 출력 공식 문서](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Claude 5.5 이하의 구조화 출력](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)
- [구조화 출력 문제 해결 문서](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)

공식 안내를 바탕으로 정리한 내용이며 실제 API 호출이나 청구 테스트는 수행하지 않았다.
