---
title: "OpenResearch 0.3.0: 연구 에이전트의 실험 기록과 데이터베이스 마이그레이션"
summary: "12월 30일 추천 피드에서 alphaXiv OpenResearch가 소개됐다. 12월 22일 안정판과 12월 30일 Canary의 차이, 로컬 기록의 범위와 업데이트 시 주의점을 공식 릴리스에서 확인했다."
date: "2026-12-30 21:50:00 +0900"
slug: "2026-12-30-openresearch-030-database-migration-canary"
tags: ["AI", "OpenResearch", "연구 에이전트", "개발 도구", "데이터베이스"]
---

## 팩트 체크

[12월 30일 X 소개 글](https://x.com/YanzhuT95936/status/2138098446498472055)은 alphaXiv의 OpenResearch를 코딩 에이전트 기반 연구 워크스페이스로 설명한다. [공식 저장소](https://github.com/alphaXiv/OpenResearch/)에서 Codex, Claude Code, Cursor, OpenCode, Antigravity와의 연동 및 실험별 기록 관리 기능을 확인했다. 오늘 처음 출시됐다는 의미는 아니다. 최신 안정판은 12월 22일 UTC에 배포된 [v0.3.0](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.3.0)이다.

## 0.3.0과 12월 30일 개발판

- 안정판 0.3.0은 저장소 계층을 Diesel 및 store.db 기반으로 변경했다. 첫 실행에서 데이터를 새 DB로 옮기므로 이후 0.2.x로 돌아가는 방식은 지원하지 않는다고 명시한다. 중요한 실험 기록이 있다면 업데이트 전 별도 백업 여부를 점검하는 편이 좋다.
- [공식 릴리스 목록](https://github.com/alphaXiv/OpenResearch/releases)에서 12월 30일 Canary 빌드를 확인했다. 조회 시점 표시된 버전은 canary-20261230.6으로, 긴 대화의 반응성 개선과 Windows 명령 대기 문제 수정 등이 포함되었다. Canary는 시험판이므로 안정판에 이미 반영됐다고 해석할 수 없다.

## 개발자에게 의미 있는 점

연구용 작업의 가치가 단순히 코드 작성에만 있지는 않다. 공식 README에 따르면 실험별 결과를 로컬 SQL 데이터베이스에 정리하고 로그, 코드, 산출물을 보관한다. 소프트웨어 성능이나 검색 품질처럼 비교 가능한 실험을 반복할 때는 가설, 기준선, 설정 버전, 실행 결과를 같은 기록 단위로 관리하기 쉽다는 점이 눈에 띈다. 다만 자동화된 실험 기록은 결과의 과학적 타당성이나 재현성을 자동으로 보장하지 않는다.

예를 들어 검색 서비스 비교 실험에서는 같은 질의 집합으로 검색 정확도와 응답시간을 측정하고, 기준선과 변경안을 동일한 조건에서 비교하는 식으로 활용 가능성을 평가할 수 있다. 이것은 적용 아이디어이며 실제 OpenResearch 성능을 측정한 결과는 아니다.

## 로컬 우선과 완전 오프라인은 다르다

공식 설명에는 로컬 기록뿐 아니라 원격 실행 환경과 외부 모델 연동도 포함된다. 또한 릴리스 빌드가 선택 해제 가능한 제품 분석 이벤트를 보낸다는 설명이 있다. 따라서 로컬에 기록된다는 이유만으로 모든 데이터가 기기 밖으로 나가지 않는다고 단정해서는 안 된다. 실제 운영 시 사용하는 모델 제공자, 실행 환경, 데이터 전송 범위와 보관 정책을 별도로 검토해야 한다.

이번 확인은 공개 문서 비교이며 설치, 유료 실행, 실제 실험 또는 성능 검증은 수행하지 않았다. 게시물의 별 개수도 별도의 시점 측정 없이 단정하지 않았다.

## 출처

- [추천 피드 소개](https://x.com/YanzhuT95936/status/2138098446498472055)
- [OpenResearch 공식 저장소](https://github.com/alphaXiv/OpenResearch/)
- [v0.3.0 안정판](https://github.com/alphaXiv/OpenResearch/releases/tag/v0.3.0)
- [Canary 및 릴리스 내역](https://github.com/alphaXiv/OpenResearch/releases)
