---
title: "Epochal World: 웹 검색 응답에 시점이 붙은 구조화 데이터"
date: 2026-12-11T17:30:00+09:00
summary: "Live Search와 Time Portal에서 스니펫과 JSON을 함께 받는 방식, 잠정치와 확정치의 차이를 정리합니다."
draft: false
tags:
  - "Search API"
  - "AI Agents"
  - "Data"
---

Epochal이 12월 10일 [Epochal World 상세 발표](https://epochal.com/blog/introducing-epochal-world)를 냈다. 12월 3일 Live Search 발표에서 이미 소개한 구조화 데이터의 응답 스키마와 평가 조건을 이번 글에 구체화했다. 앞서 소개한 과거 웹 탐색 환경 자체를 다시 출시한 것은 아니다.

## 무엇을 돌려주나

지원되는 날씨·스포츠·주식·가상자산 질의에서는 일반 웹 결과 옆에 타임스탬프가 포함된 설명과 코드에서 읽을 수 있는 JSON 레코드가 나온다. Live Search는 최신 상태를, Time Portal은 요청 시각의 상태를 돌려준다. 주식 데이터는 장중 잠정값과 장 마감 후 확정값을 구분한다.

## 개발자 관점

과거 상태를 검증하려면 답변에 쓰인 레코드의 관측 시각과 조회 기준 시각을 따로 남기고, 레코드가 없을 때는 웹 스니펫과 구조화값을 혼동하지 않는 편이 좋다. 공급자가 금융 벤치마크 126문항에서 보고한 99.6%는 정해진 날짜에 동일 모델로 비교한 자체 결과이며, 전체 검색 정확도나 다른 지역·종목의 데이터 커버리지를 뜻하지 않는다. API가 미래 데이터를 제외해도 모델이 학습 중에 본 사실까지 제거하지는 못한다.

출처: [Epochal 공식 발표](https://epochal.com/blog/introducing-epochal-world) · [시점 선택 문서](https://docs.epochal.com/docs/time-portal/how-the-instant-works) · [공개 X 게시물](https://x.com/zhang_yunzhi/status/2131196254495584475)
