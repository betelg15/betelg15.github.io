---
title: "Mercator, Stripe Link 잔액으로 에이전트 도구 호출 비용 결제 지원"
date: 2026-12-09T06:42:31+09:00
slug: mercator-stripe-link-agent-tool-payments
tags: ["Mercator","Stripe Link","AI 도구"]
draft: false
---

Mercator가 [Stripe Link 잔액으로 도구 호출 비용을 결제하는 경로](https://mercator.link/)를 공개했다. 검색·데이터 조회 같은 유료 도구를 하나의 연결에서 찾고, 지원되는 호출에 비용을 지불하는 방식이다. 기존 Link 에이전트 지갑 자체의 출시가 아니라, 에이전트가 작업 도중 쓰는 외부 도구에 연결한 사례다.

[Mercator 문서](https://mercator.sh/docs)는 실행 전에 도구와 호출 비용을 견적으로 고정하는 방식을 설명한다. 지원되는 Stripe 결제 토큰은 센트 단위로 최소 0.01달러부터 처리할 수 있다. 결제수단과 권한 범위는 연결 방식에 따라 다르고, 사전에 허용한 한도가 적용되는 경로와 건별 확인이 필요한 경로를 구분해야 한다. 에이전트에 목표만 주면 임의로 결제할 수 있다는 뜻은 아니다.

제품에 넣는다면 과제별 예산을 짧게 잡고, 도구가 실패하거나 같은 요청이 다시 실행되는 경우에 청구가 중복되지 않는지도 살펴볼 필요가 있다. 국내 계정의 이용 가능 여부와 실제 수수료는 이 발표만으로 확인되지 않았다.

출처: [Mercator Link 안내](https://mercator.link/) · [Mercator 결제 문서](https://mercator.sh/docs)
