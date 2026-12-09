---
title: "LangSmith Managed Agents: 예약 실행·사용자별 권한을 묶은 운영 환경"
date: 2026-12-10T03:10:00+09:00
slug: langsmith-managed-agents-deployment
tags: ["AI", "에이전트"]
draft: false
---

LangChain이 장기 실행 에이전트를 배포하고 운영하는 LangSmith Managed Agents를 소개했다. 앞서 공개한 지속형 에이전트 백서가 설계 방식에 관한 것이었다면, 이번 발표는 그 설계를 구현한 운영 제품에 관한 것이다. 팀에서 실행 중인 에이전트가 예약 시각이나 이벤트에 반응하고, 중단되면 저장한 상태에서 작업을 이어가는 구성을 제공한다.

## Agent Server를 직접 쓸 때와의 차이

기존 Agent Server는 API, 작업 대기열, 상태 저장, 재개 같은 실행 기반을 제공한다. Managed Agents는 그 위에 Deep Agents 실행 구조, 일정, 메모리, 채널 연결, 샌드박스와 인증을 미리 연결한다. 개발팀은 업무 규칙과 도구를 관리하고, 플랫폼 쪽은 체크포인트와 실행 기록 등 운영을 맡는다.

여러 사람이 같은 에이전트를 쓰더라도 서비스 연결은 호출한 사람의 권한으로 실행하도록 구성할 수 있다. 별도의 공용 서비스 계정을 쓰는 방식과는 다르다. 승인 대상 작업은 중간에 멈춰 사람이 확인한 뒤 다시 이어가는 구성을 제공한다.

## 배포와 과금에서 볼 점

공식 문서는 LangSmith Cloud, 고객 클라우드 내부 배포, 자체 Kubernetes 운영을 구분한다. 지원하는 배포 방식이 같아도 데이터 저장 위치, 연결된 모델로 전달되는 내용, 운영 책임이 같지는 않다. 정식 사용에는 Plus 또는 Enterprise 플랜과 사용량 기반 요금이 적용된다고 안내한다.

- [LangSmith Managed Agents 공식 소개](https://www.langchain.com/langsmith/managed-agents)
- [지속형 에이전트 설계 설명](https://www.langchain.com/blog/building-persistent-agents)
- [LangChain 출시 발표](https://x.com/LangChain/status/2130722471506596181)
