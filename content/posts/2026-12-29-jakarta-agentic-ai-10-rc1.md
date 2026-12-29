---
title: "Jakarta Agentic AI 1.0 RC1: Java 엔터프라이즈 에이전트 공통 API 초안"
summary: "12월 22일 공개 명세 초안의 실행 모델, LLM 접근 계층, 상태 관리와 기존 Java 플랫폼 연계 범위를 분석한다. 정식 표준 승인은 아직 아니다."
date: "2026-12-29 20:40:00 +0900"
slug: "2026-12-29-jakarta-agentic-ai-10-rc1"
tags: ["Java", "Jakarta EE", "AI 에이전트", "백엔드"]
---

## Java에서도 에이전트 흐름의 공통화를 시작한다

Jakarta Agentic AI 1.0의 Release Candidate 1이 공개됐다. Eclipse Foundation의 공식 명세 페이지에 API, 명세, 호환성 시험용 TCK가 나와 있으며 초안 문서의 날짜는 12월 22일이다. 아직 최종 명세 검토와 비준 전 단계다.

프로젝트의 목표는 Jakarta EE 런타임에서 에이전트를 선언하고 실행하는 공통 인터페이스를 제공하는 것이다. 자체 LLM을 새로 만드는 프로젝트나 Spring AI·LangChain4j를 전부 대체하는 라이브러리로 보기는 어렵다.

## 개발자가 확인할 구조

- 에이전트의 생명주기, 실행 흐름, 상태와 결과를 다루는 공통 프로그래밍 모델.
- 기존 모델 연동 라이브러리의 기능을 활용하기 위한 작은 LLM 추상화 계층.
- CDI 이벤트를 활용한 실행 시작점과 Java 코드 기반 조건 분기.
- Jakarta Validation, REST, JSON Binding, 데이터·트랜잭션 등 기존 엔터프라이즈 기술과의 연계 지향.

초안은 Java SE 17 이상, Jakarta EE 10 이상을 대상으로 한다. 현행 1.0 실행 모델은 이벤트를 호출한 스레드에서 동기적으로 진행되는 방식이 중심이다. 별도 관리 실행기로 호출할 수 있더라도 분산 작업·비동기 워크플로 전체가 표준에서 해결되는 것은 아니다. 에이전트 사이의 이벤트 연결과 향후 보다 직접적인 다중 에이전트 조정 기능도 구분해야 한다.

## 기존 백엔드에 적용할 때

Spring 기반 SaaS가 새 규격을 도입한다면 먼저 인증 후 사용자·테넌트 상태가 호출별로 격리되는지, 모델 공급자 교체로 비용과 응답 품질을 측정할 수 있는지, 트랜잭션과 장시간 모델 실행의 경계가 적절한지 검증해야 한다. 취소, 재시도, 중복 실행 방지, 평가 로그처럼 운영에 필요한 기능은 런타임별 구현 범위도 비교할 필요가 있다.

특히 표준 명세와 실제 구현체 및 운영 사례는 다른 증거다. Spring Boot 등 다른 런타임과의 호환성을 지향한다고 해서 모든 Spring 프로젝트에서 바로 사용할 수 있다고 해석하면 안 된다. 이번 확인에서는 명세와 공개 저장소만 검토했고 실제 빌드나 부하 테스트는 수행하지 않았다.

## 출처

- [Jakarta Agentic AI 1.0 공식 릴리스 상태](https://jakarta.ee/specifications/agentic-ai/1.0/)
- [12월 22일 RC1 명세 초안](https://jakarta.ee/specifications/agentic-ai/1.0/jakarta-agentic-ai-1.0.0-RC1.html)
- [공식 프로젝트 저장소](https://github.com/jakartaee/agentic-ai)
- [추천 피드 발견 게시물](https://x.com/InfoQ/status/2137625721233383839)
