---
title: "OpenAI Agents API 사전 구성 에이전트: PR 검토와 CI 실패 진단을 분리한다"
summary: "공식 문서에 모델·지침·읽기 전용 도구를 묶은 사전 구성 에이전트가 추가되어 있다. 코드 검토와 CI 진단이 다루는 입력과 결과, 자동 수정과의 차이를 확인했다."
date: "2026-12-27 17:50:00 +0900"
slug: "2026-12-27-openai-agents-api-prebuilt-code-review-ci-diagnosis"
tags: ["OpenAI", "Agents API", "Code Review", "CI/CD", "Developer Tools"]
---

## 무엇을 확인했나

최근 X에서 OpenAI의 내부 개발 워크플로를 바탕으로 한 사전 구성 에이전트가 소개됐다. 공식 [Agents API 구성 가이드](https://developers.openai.com/api/docs/guides/agents-api/configuration)에는 PR 검토, CI 실패 진단, 보안 검토용 에이전트가 실제로 문서화되어 있다. 최초 공개일은 확인하지 못했으므로 12월 27일 출시라고 단정하지 않는다. Agents API 자체는 베타이며 이번 소식은 그 안의 미리 구성된 워크플로에 관한 것이다.

## 서로 다른 검토 문제

| 구분 | 입력 | 역할 |
|---|---|---|
| PR 검토 | PR 주소, 병합 기준과 변경 리비전, 변경 파일 수 | 변경 전후 동작의 회귀 가능성을 읽기 전용으로 검토 |
| CI 진단 | 저장소와 완료된 Actions 실행 ID | 실패 단계와 최초 관련 오류를 구별하고 비교 가능한 이전 실행을 확인 |
| 보안 검토 | 검토 대상 변경 범위 | 변경으로 인한 보안 회귀 여부를 검토하는 별도 워크플로 |

[PR 검토 공식 가이드](https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/code-review)는 변경의 영향을 받는 호출 경로와 기존 테스트 같은 근거를 확인하는 절차를 설명한다. [CI 진단 공식 가이드](https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/ci-diagnosis)는 작업 실패 원인과 후속 오류를 구별하고, 과거 유사 실행을 비교하도록 안내한다. 캐시 적중 또는 건너뛴 테스트는 통과 증거가 아니며, 한 번의 성공적인 재실행만으로 간헐적 실패를 확정할 수 없다.

## 개발팀에서 중요한 차이

기본 에이전트는 작업 환경 없이 읽기 전용 GitHub 도구를 이용하도록 구성된다. 실제 저장소 접근에는 해당 조직에서 승인된 권한이 필요하고, CI 진단 에이전트 자체는 작업 재실행이나 코드 변경을 하지 않는다. 세션별 모델, 검토 깊이, 병렬 검토 구성을 조정할 수 있지만 공통 설정을 바꾸는 것과 개별 실행만 조정하는 것은 다르다.

따라서 PR 작성자와 별개로 검토 결과를 받아 사람이 확인하거나, 실패한 CI 실행을 자동으로 분류한 뒤 운영자가 조치하는 구조에 활용할 수 있다. 검토 결과의 정확도·누락률·비용이 기존 리뷰어보다 우수하다는 독립적인 비교 수치는 확인하지 못했다. 실제 도입에 앞서 공개 또는 합성 예제로 검토 결과의 정확성과 비용, 사람의 검토 시간을 비교하는 편이 합리적이다.

## 출처

- [X 소개 게시물](https://x.com/Shasko/status/2136960246396735643)
- [OpenAI Agents API 구성 가이드](https://developers.openai.com/api/docs/guides/agents-api/configuration)
- [OpenAI PR 검토 에이전트](https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/code-review)
- [OpenAI CI 진단 에이전트](https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/ci-diagnosis)
