---
title: "MariaDB Enterprise Platform 2027과 BYOC: AI 데이터 플랫폼의 운영 책임을 나누는 방법"
summary: "MariaDB의 12월 31일 연말 회고를 11월 4일 플랫폼 출시 및 12월 28일 BYOC 공식 안내와 대조했다. 고객 클라우드에 데이터를 두는 관리형 운영의 조건과 비용 구조를 정리한다."
date: "2026-12-31 16:30:00 +0900"
slug: "2026-12-31-mariadb-enterprise-2027-byoc-ai-data-platform"
tags: ["MariaDB", "Database", "BYOC", "AI", "Cloud"]
---

12월 31일 MariaDB는 연말 회고에서 Enterprise Platform 2027과 오픈소스 생태계 협력을 주요 성과로 소개했다. 12월 28일 공개한 클라우드 운영 방식 안내까지 함께 살펴보면, AI 애플리케이션에서 모델뿐 아니라 데이터 인프라의 운영 책임을 어떻게 구성할지가 중요한 과제로 떠오른다는 점을 알 수 있다.

## 플랫폼 출시와 AI 기능의 구분

[11월 4일 공식 발표](https://mariadb.com/newsroom/press-releases/mariadb-launches-into-the-agentic-era-with-an-agent-ready-platform-and-a-bold-new-brand)는 Enterprise Platform 2027의 일반 제공을 알렸다. Enterprise Server 12.3을 비롯해 분석, 캐시, 관리 도구를 결합하는 방향이다. 벡터 검색 및 SQL 기반 업무 데이터를 함께 다루며 AI 애플리케이션이 사용할 데이터 계층을 간소화하려는 구상이다.

다만 플랫폼 전체의 일반 제공과 개별 AI 기능의 출시 상태가 동일한 것은 아니다. 발표문에서 AI Retrieval은 별도 공개 프리뷰 일정으로 구분됐다. 현재 이용 가능 기능과 지원 범위는 계약·제품별 문서를 통해 확인해야 한다.

공식 발표의 최대 처리량 56% 개선은 MariaDB Enterprise Server 12.3.3-0과 11.8.3-1을 Google Cloud에서 비교한 회사 후원 HammerDB TPROC-C 결과다. 공인 TPC-C 결과가 아니며, 모든 업무나 AI 질의에서 56% 성능 향상을 보장하는 것은 아니다.

## BYOC가 의미하는 것

12월 28일 MariaDB의 [공식 BYOC 제품 설명](https://mariadb.com/resources/blog/bring-your-own-cloud-with-mariadb-your-cloud-your-data-fully-managed/)은 AWS, Microsoft Azure, Google Cloud의 BYOC 일반 제공 상태를 설명한다. BYOC는 관리형 데이터베이스를 고객이 보유한 클라우드 계정에서 운영하는 방식이다.

| 영역 | 책임과 비용 |
| --- | --- |
| 데이터 저장 및 실행 환경 | 고객의 클라우드 계정에서 운영. 고객이 인프라 사용료 부담. |
| 관리형 운영 | MariaDB가 데이터베이스 운영을 담당. 별도 관리·라이선스·지원 비용 부담. |
| 적용 대상 | 조건을 갖춘 기업용 요금제, 지원 계약 및 최소 이용 약정. |

이 구조는 관리형 서비스의 편의와 고객 소유 인프라를 결합한다. 공급사가 설명하는 데이터 경계를 전체 AI 애플리케이션에 대한 자동적인 개인정보 보호 또는 규정 준수 보증으로 해석해서는 안 된다. 외부 모델 호출을 포함한 나머지 서비스의 데이터 흐름과 계약 조건은 별도로 검토해야 한다.

## 사용 조건과 비용의 현실

공식 안내에서는 Power 또는 PowerPlus 등급, 지정 지원 옵션, 연간 계약 또는 최소 사용 약정을 요구한다고 설명한다. 서버리스 서비스는 지원하지 않으며 같은 조직에서 공급사 관리형 방식과 BYOC를 동시에 사용하는 데도 제약이 있다.

따라서 기존 클라우드 약정이 큰 기업에서는 인프라 지출을 기존 계약과 결합할 수 있지만, 모든 기업에서 더 저렴하다고 단정할 수는 없다. 실제 비용은 관리 계약, 데이터 용량, 가용성 요구 및 클라우드 요금에 따라 달라진다.

AI 서비스를 운영하는 팀에 중요한 것은 거래 데이터와 AI 검색 데이터가 일관된 출처를 사용하도록 하면서도, 운영 책임과 비용을 명확히 구분하는 것이다. 통합 플랫폼은 이를 돕는 한 가지 선택지이며, 실제 지연 시간과 데이터 정합성, 비용 개선은 개별 서비스에서 검증해야 한다.

## 출처

- [MariaDB 공식 X 연말 회고 (12월 31일)](https://x.com/mariadb/status/2138455099097657572)
- [MariaDB Enterprise Platform 2027 출시 발표 (11월 4일)](https://mariadb.com/newsroom/press-releases/mariadb-launches-into-the-agentic-era-with-an-agent-ready-platform-and-a-bold-new-brand)
- [MariaDB Cloud BYOC 공식 설명 (12월 28일)](https://mariadb.com/resources/blog/bring-your-own-cloud-with-mariadb-your-cloud-your-data-fully-managed/)
