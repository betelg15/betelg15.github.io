---
title: "Blood Browser: 29MB 크롤링 벤치마크와 웹 표준 호환성의 차이"
summary: "Chromium을 사용하지 않는 경량 브라우저의 자체 성능 수치와 12월 26일 공개된 웹 표준 테스트 결과를 비교했다. 개발 도구를 선택할 때 메모리 절감과 실제 페이지 동작을 함께 검증할 필요가 있다."
date: "2026-12-28 21:50:00 +0900"
slug: "2026-12-28-blood-browser-local-performance-conformance"
tags: [AI, Browser, Benchmark, Developer-Tools]
---

## 무엇을 확인했나

X 추천 피드에서 Blood Browser와 Bloodwright를 소개하는 게시물을 발견했다. 원 개발사의 공개 저장소는 Chromium 기반이 아닌 독립적인 헤드리스 브라우저라고 설명한다. AI 에이전트가 페이지 내용을 읽거나 테스트할 때 별도 브라우저를 구동하는 비용을 줄이려는 프로젝트다.

## 성능 수치는 특정 실험 결과다

개발사 자체 비교에서 933개 페이지를 처리하는 데 Blood Browser는 29MB, Chrome Headless Shell 151은 1,011MB를 사용했다. 시간은 각각 3.8초와 14.5초, CPU 시간은 1.3초와 21.2초였다. 실행 파일 크기는 각각 26MB와 273MB로 소개된다. 이 수치는 해당 환경과 공개 테스트 스크립트에 한정된다. 개발사도 무거운 페이지에서는 격차가 줄고 일부는 Chrome이 더 빠르다고 명시했다.

## 호환성은 별도로 확인해야 한다

12월 26일 Linux x86-64, 커밋 29e1a69 기준 공개 Conformance 문서에서는 WPT testharness.js 파일 21,686개 중 15,399개(71.01%), 렌더링 비교 27,375개 중 18,239개(66.63%), ECMAScript test262 103,970개 중 103,338개(99.39%)를 통과했다고 보고했다. 테스트 종류와 제외 항목이 다르므로 합산 점수나 전체 웹 지원률로 해석하면 안 된다.

## 제품 개발 관점

메모리와 초기 구동 비용이 중요한 내부 문서·테스트 환경에서 비교할 가치는 있다. 다만 JavaScript 성공률만으로 실제 CSS·렌더링·사용자 상호작용의 정확성을 보장할 수 없다. 동일한 허가된 테스트 데이터에서 화면, 추출 데이터, 오류율, 지연시간과 자원 사용량을 모두 측정한 뒤 도입 여부를 판단하는 편이 좋다. 이번 조사는 공개 실험 자료 검토이며 독립적인 성능 재현은 하지 않았다.

## 출처

- [X 추천 게시물](https://x.com/Lovislexus/status/2137430405007409317)
- [Blood Browser 공식 저장소와 벤치마크](https://github.com/context-dot-dev/blood-browser)
- [2026-12-26 Conformance 결과](https://github.com/context-dot-dev/blood-browser/blob/main/docs/CONFORMANCE.md)
