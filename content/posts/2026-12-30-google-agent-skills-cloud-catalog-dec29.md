---
title: "Google Agent Skills: 클라우드 개발 지침 카탈로그와 12월 말 유지보수 변경"
summary: "Google의 Apache 2.0 공개 카탈로그는 Gemini, BigQuery, Cloud Run, GKE 등 제품별 작업 지침을 제공한다. 12월 말 커밋에서 모니터링 자원 변경 절차와 데이터 이전 검증 지침의 갱신이 확인됐다."
date: "2026-12-30 10:20:00 +0900"
slug: "2026-12-30-google-agent-skills-cloud-catalog-dec29"
tags: ["AI", "에이전트", "Google Cloud", "개발 도구", "운영"]
---

## Google 공식 카탈로그

12월 29일 X 추천 게시물에서 Google Agent Skills가 소개됐다. Google 공식 공개 저장소를 확인한 결과, Apache 2.0 라이선스의 에이전트 작업 지침 모음임을 확인했다. 조회 시 약 2.79만 별과 2,300개 포크가 표시된다. 각 지침은 특정 도구나 제품을 다룰 때 필요한 문맥을 공급하며, 새로운 파운데이션 모델이나 별도의 클라우드 서비스 사용권을 제공하는 것이 아니다.

README에는 Gemini API, Genkit의 Dart·Go·JS·Python, BigQuery 성능·데이터 이전 검증, GKE 추론 및 운영, Cloud Run 서비스 관리, Firebase, 관측 지표와 알림 관련 항목이 있다. 모든 항목을 쓰는 것이 아니라 필요한 스킬과 대상 에이전트 및 적용 범위를 선택하는 방식도 제공한다.

## 12월 말 실제 변경사항

공식 main 브랜치 커밋을 확인했다. 최근 변경에는 다음 항목이 포함돼 있다.

- **12월 29일:** AWS와 Azure의 Terraform 자원 생성 전 사용자의 확인을 받도록 하고, 변수 목록에서 장치 키가 노출되지 않도록 지침을 수정했다.
- **12월 29일:** BigQuery 이전 검증에서 추가 기록이 누적되는 열 변경 이력의 중복 처리 지침을 업데이트했다.
- **12월 30일:** 오프라인 상태인 여러 클라우드의 Monitoring Point를 재생성할 때 ID와 기존 이력을 보존하도록 내용을 보완했다.

이들은 제품 문서와 실행 지침의 변경이다. 실제 사용자 클라우드의 리소스가 자동으로 수정됐거나 최신 버전의 AI가 모든 과제를 성공한다는 의미가 아니다.

## AI 개발팀에 주는 시사점

제품별 지침을 버전 관리하는 카탈로그는 반복적으로 최신 SDK나 운영 절차를 조사하는 부담을 줄일 수 있다. 특히 인프라 작업에서는 데이터 조회와 실제 자원 변경을 구분하고, 사용자 확인, 비용, 접근 권한을 검토하는 기준을 함께 관리해야 한다. 오픈소스 스킬이라고 클라우드의 GPU, API, 저장소 등 유료 사용량까지 무료가 되는 것은 아니다.

프로젝트에 맞는 소수의 지침을 선택한 뒤 샌드박스에서 기존 방식과 비교해 문서 검색 시간, 배포 전 오류 발견 수, 불필요한 수정 건수 등을 측정할 만하다. 공식 저장소 또는 커밋에서 제공하는 문서 범위와 실행 결과는 구별해야 한다. 이번 조사에서는 스킬을 설치하거나 클라우드 환경을 변경하지 않았다.

## 출처

- [X 추천 게시물](https://x.com/DanKornas/status/2137916037467079035)
- [Google 공식 Agent Skills](https://github.com/google/skills)
- [12월 29일 Terraform 확인 절차 변경](https://github.com/google/skills/commit/76796dd0831c801f733a3d9af502adfd2e1fc7a2)
- [12월 29일 BigQuery 이전 검증 변경](https://github.com/google/skills/commit/2b9f949e896a768565e85b7f8ca34e8666ce2f95)
- [12월 30일 Monitoring Point 관련 변경](https://github.com/google/skills/commit/aa26401c87c91299c5482fe141509b6f802979a5)
