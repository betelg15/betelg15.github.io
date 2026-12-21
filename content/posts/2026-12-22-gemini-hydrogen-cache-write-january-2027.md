---
title: "Gemini 캐시 쓰기 과금: 25% 추가는 모든 입력에 붙는 요금이 아니다"
date: 2026-12-22 00:15:00 +0900
slug: "2026-12-22-gemini-hydrogen-cache-write-january-2027"
tags: ["Gemini","Google Cloud","Caching"]
summary: "Google Cloud가 2027년 1월 12일부터 적용할 캐시 쓰기와 TTL 변경을 문서화했다. 입력·읽기·쓰기를 구분했다."
---

Google Cloud 문서에 따르면 2027년 1월 12일부터 Gemini Hydrogen 및 이후 대상 모델에 캐시 제어와 TTL(캐시 유효 기간) 구성이 적용된다. 1.25배는 대상 모델의 캐시 쓰기에 적용되는 기본 배수다. 모든 Gemini 제품의 일반 입력이 일괄 25% 비싸지거나 기존 캐시 읽기 할인이 없어진다는 뜻은 아니다.

## 한 번 읽는 문서와 매일 재사용하는 문서

Hydrogen 공식 문서는 암묵적 캐시의 최소 공통 접두부를 4,096토큰으로 설명한다. 반복되는 긴 지침과 자주 바뀌는 요청을 구분하지 않으면, 저장은 됐지만 재사용되지 않는 부분이 생길 수 있다. 반대로 같은 긴 접두부가 여러 번 적중하면 쓰기 비용만으로 전체 비용을 판단하기 어렵다. 보존 시간을 길게 잡을 때는 단가도 달라진다.

## 적용 전 볼 지표

요청별 일반 입력, 캐시 적중 토큰, 반복 간격을 분리해 집계해 두면 영향을 가늠할 수 있다. Google 문서에는 캐시된 입력 토큰을 응답 메타데이터에서 확인하는 방법이 있다. 같은 템플릿을 반복하는 분류 작업과, 매번 다른 PDF를 넣는 작업은 따로 추정하는 게 낫다. 이 글은 Google Cloud 문서 기준이며 개인 Gemini 구독이나 다른 API 채널의 가격에 그대로 적용하지 않았다.

- [Google Cloud 캐시 개요 및 적용일](https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching)
- [Gemini Hydrogen 모델 조건](https://docs.cloud.google.com/gemini/platform/models/gemini/4-hydrogen)
