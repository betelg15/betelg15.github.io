---
title: "Oracle AI Agent Memory 26.11: 10억 건 검색 11.39ms의 실제 조건"
summary: "12월 31일 Oracle Developers가 다시 소개한 26.11 릴리스의 검색 범위 관리와 10억 건 벤치마크를 확인했다. 사용자당 레코드 수를 고정한 합성 데이터 실험이며 LLM 응답 시간은 포함하지 않는다."
date: "2026-12-31 10:00:00 +0900"
slug: "2026-12-31-oracle-agent-memory-2611-billion-record-benchmark"
tags: ["Oracle", "AI Agent", "Vector Search", "Benchmark", "Database"]
---

## 무엇이 공개됐나

12월 31일 오전 Oracle Developers는 기존 Oracle AI Agent Memory 26.11 릴리스의 대규모 검색 기능을 X에서 다시 소개했다. 공식 개발자 글은 12월 21일자이며, PyPI의 26.11.0 패키지는 11월 24일 공개됐다. 따라서 오늘 처음 출시된 제품은 아니다.

이 제품은 Oracle AI Database를 기반으로 에이전트의 지속적인 문맥을 관리하는 Python SDK다. 26.11에서 설명하는 주요 변화는 검색 후보를 먼저 좁히는 범위 및 메타데이터 필터, 관리형 범위 인덱스, 벡터 인덱스 선택, FLOAT32 저장과 선택적 파티셔닝이다. 필터의 역할과 접근 권한 검증은 별개다.

## 10억 건 벤치마크의 의미

| 항목 | Oracle 공개 조건 |
|---|---|
| 전체 레코드 | 100만~10억 건 |
| 개별 사용자 범위 | 약 2,000건으로 유지 |
| 10억 건 평균 검색 | 11.39ms |
| 10억 건 p95 | 16.18ms |
| 데이터 | 합성 문서, 사전 계산한 768차원 FLOAT32 벡터 |
| 측정 | 순차 실행, 준비 2회 후 측정 10회, 최대 반환 10건 |

이 결과는 전체 레코드 규모가 커져도 요청마다 모든 벡터를 검색하지 않는 상황의 성능이다. 보고된 수치는 Oracle 팀의 자체 측정이며, 동시 요청이나 새로운 임베딩 계산 및 LLM 추론은 포함하지 않는다. 특히 10회 표본에서 보고한 p95는 사실상 가장 느린 측정값이므로 운영 환경의 p95를 예측할 수 없다.

## 개발자 관점

대규모 검색 시스템에서 중요한 것은 단순한 전체 레코드 수보다 개별 검색 범위의 크기와 분포다. 같은 10억 건이라도 특정 범위에 데이터가 몰리거나 동시성이 커지면 다른 병목이 나타날 수 있다. 제품을 비교할 때는 합성 데이터 테스트뿐 아니라 승인된 테스트 데이터의 검색 정확도, 동시 요청별 지연 분포, 메모리 비용, 모델 추론을 포함한 전체 응답 시간을 별도로 살펴야 한다. 실제 고객 데이터가 없는 독립적인 성능 검증이 필요하며 공식 수치가 모든 환경에서 재현된다고 볼 수 없다.

## 출처

- [Oracle Developers X 게시물](https://x.com/OracleDevs/status/2138368278091251795)
- [Oracle 공식 26.11 벤치마크 설명](https://blogs.oracle.com/developers/whats-new-in-oracle-ai-agent-memory-26-11-scaling-to-billions-of-memories)
- [26.11 릴리스 변경 사항](https://docs.oracle.com/en/database/oracle/agent-memory/26.11/guide/whats-new.html)
- [PyPI 26.11.0](https://pypi.org/project/oracleagentmemory/26.11.0/)
