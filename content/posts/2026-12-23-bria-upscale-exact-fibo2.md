---
title: "Bria Upscale Exact: FIBO 2 기반 이미지 확대, 최대 8배와 70MP"
summary: "Bria는 생성형 재구성 방식의 이미지 확대 API를 소개했다. 최신 안내는 8배지만 일부 API 문서는 4배로 남아 있어 실제 제한 확인이 필요하다."
date: "2026-12-23 02:30:00 +0900"
slug: 2026-12-23-bria-upscale-exact-fibo2
tags: [AI Image, Upscaling, API]
---

Bria의 12월 신규 안내는 FIBO 2 기반 Upscale Exact를 소개한다. 원본 픽셀을 단순 보간하는 대신 확대할 때 선과 질감을 다시 그리는 방식이다.

## 확인된 사양과 제한

- 최신 출시 안내에서는 각 변 최대 8배, 출력 최대 7천만 픽셀을 명시한다. 입력은 JPEG·PNG·WebP로 한 변 최소 256px, 전체 최대 약 16.8MP다. 원하는 배율 또는 가로·세로 크기를 지정할 수 있다.
- 비동기 요청 결과는 상태 조회 또는 웹훅을 통해 받는다. 16MP 입력은 약 1분이라는 업체 설명이 있지만 실제 서비스 지연은 검증되지 않았다.
- 최신 안내에는 출력 24MP 단위로 요청 수가 과금된다고 적혀 있다. 70MP 출력이면 3개 과금 단위에 해당한다는 계산이며 계약별 단가는 확인해야 한다.
- 일부 API 레퍼런스는 여전히 4배 상한으로 표기한다. 최대 배율을 전제로 제품 기능을 약속하기보다는 실제 응답 조건을 확인해야 한다.

## 'Exact'는 복원 정확도를 보장하지 않는다

업체는 재구성 뒤 색상을 원본에 맞추며, 결과에 C2PA 출처 정보와 비가시 워터마크를 포함한다고 설명한다. 하지만 없는 세부 정보를 생성하므로 실제로 기록된 세부 정보의 증거가 되지는 않는다. 문서의 작은 글씨나 수치, 제품 라벨의 정확한 보존이 필요한 상황에서는 확대 전후 비교가 필요하다.

## 출처

- [Bria 최신 Upscale Exact 안내](https://docs.bria.ai/whats-new/upscale-exact)
- [Bria API 레퍼런스](https://docs.bria.ai/image-editing/editing/upscale-exact)
- [Bria 제품 카탈로그](https://platform.bria.ai/catalog)
