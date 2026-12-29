---
title: "Tableau 12월 업데이트: AI 데이터 변환과 검증 가능한 시맨틱 모델 관리"
summary: "Tableau 공식 12월 기능 안내에서 Agentic Transforms 베타, 시맨틱 모델 자동 저장·버전 이력, CSV 기반 검증 질의 및 Data Apps 개선의 제공 상태를 구분했다."
date: "2026-12-30 02:00:00 +0900"
slug: "2026-12-30-tableau-december-agentic-analytics-governance"
tags: ["Tableau", "Salesforce", "AI 에이전트", "데이터 플랫폼", "시맨틱 모델", "BI"]
---

## 핵심 소식

Tableau가 공식 X를 통해 2026년 12월 업데이트를 다시 안내했다. 공식 월간 변경 목록에서 AI가 데이터 정제·분석을 지원하는 기능과 기업 운영에 필요한 권한 관리, 검증, 변경 이력 기능을 확인했다. 모든 항목이 12월 29일에 처음 출시됐다는 뜻은 아니다.

## 12월 제공 상태

| 기능 | 대상 | 제공 상태 |
|---|---|---|
| Agentic Transforms | Tableau Next | 베타 |
| Semantic Model Builder 자동 저장과 버전 이력 | Tableau Next | 일반 제공 |
| 검증 질문 및 답변 CSV 일괄 등록 | Tableau Next | 일반 제공 |
| Tableau Knowledge 충돌 해결 | Tableau Cloud+·Tableau+ | 일반 제공 |
| Tableau Data Apps 개선 | Tableau Cloud·Server | 일반 제공 |

Agentic Transforms는 자연어 요구를 기반으로 데이터 변환 로직을 제안하고 사람이 검토한 결과를 재사용할 수 있도록 저장한다. 일반 제공된 시맨틱 모델의 변경 관리에서는 작업 중인 변경을 곧바로 운영에 반영하지 않고, 확정 시 적용하며 과거 버전을 조회하거나 복원할 수 있다.

검증 질문의 CSV 등록은 기업에서 이미 확인한 정답과 질의를 모델 평가에 사용하는 경로다. Knowledge 충돌 해결은 비슷한 계산식·필드·업무 기준을 찾아 수정안을 제안한다. Data Apps에는 프로젝트 설계 맥락을 담는 Markdown 파일을 통합 패키지에 보관할 수 있는 개선과 관리자의 앱별 연결 대상·승인 상태 확인이 포함된다.

## 제품 설계 관점

이러한 기능은 자연어로 차트를 만드는 능력보다 변경 검토, 정답 기준, 이전 결과 복원이 중요해지는 흐름을 보여준다. AI가 생성한 변환을 운영 환경에 곧바로 적용하지 않고 승인 단계를 두는 것은 데이터 오류가 여러 보고서로 전파되는 위험을 줄이는 설계다. 직접 평가할 때는 기존 기준 질의의 회귀 실패율, 오류 원인 확인 시간, 모델 버전 복구 시간을 측정할 만하다.

## 검증 범위

공식 기능 문서에서 제공 범위만 확인했다. 기업별 요금·사용 권한, 실제 처리량과 정확도, 데이터 거버넌스 효과를 직접 시험한 것은 아니다. 이미 11월부터 제공된 Tableau Studio를 12월 신규 출시로 해석하지 않았다.

## 출처

- [Tableau 공식 X 안내](https://x.com/tableau/status/2137911524878671898)
- [Tableau 2026년 12월 공식 신규 기능](https://www.tableau.com/products/new-features)
- [Tableau Studio 공식 시작 가이드](https://help.tableau.com/current/pro/desktop/en-us/tableau-studio.htm)
