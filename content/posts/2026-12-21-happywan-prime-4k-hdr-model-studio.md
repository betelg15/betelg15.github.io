---
title: "HappyWan-Prime의 4K HDR: 10비트 HEVC 출력과 API 사용 조건"
date: 2026-12-21 13:40:00 +0900
slug: 2026-12-21-happywan-prime-4k-hdr-model-studio
tags: ["AI", "영상 생성", "Alibaba Cloud", "HDR", "API"]
summary: "HappyWan-Prime의 4K HDR은 표준 모델과 출력 조건이 다르다. 10비트 HEVC, MP4 제약과 싱가포르 리전 비용을 확인했다."
---

Alibaba Cloud가 **HappyWan-Prime의 4K HDR 출력**을 소개했다. 새 모델이 하나 더 나온 것이 아니라, 앞서 공개된 [HappyWan 계열](/posts/alibaba-happywan-video-api/index.html) 중 Prime의 고해상도 출력 조건을 확인할 수 있는 소식이다. [Model Studio 가이드](https://www.alibabacloud.com/help/en/model-studio/happywan-guide)와 [API 레퍼런스](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference)는 12월 17일 갱신됐다.

## 4K와 HDR에 필요한 조건

표준 모델에 4K를 요청하면 오류가 나며, Prime에서만 선택할 수 있다. 4K 출력은 **10비트 H.265/HEVC**이고, 형식은 **MP4**로 제한된다. 4K를 선택해도 동적 범위의 기본값은 SDR이므로, HDR을 원하면 별도로 HDR을 선택해야 한다. 공식 레퍼런스는 이미지→영상 작업에서 UHD 4K·DCI 4K 출력을 지원하지 않는다고 명시한다. 따라서 모든 입력 방식에서 같은 해상도 선택지가 열린다고 보면 안 된다.

알리바바의 공개 시연 게시물은 4:4:4 색 샘플링도 언급한다. 다만 확인한 엔드포인트 명세에서는 10비트와 HEVC를 확인했으며, 모든 결과의 색 샘플링을 별도로 보증하는 조건은 확인하지 못했다. 편집 워크플로가 4:4:4를 요구한다면 샘플 파일의 속성을 직접 확인하는 편이 낫다.

## 같은 10초여도 SDR과 HDR의 요금은 다르다

[공식 모델 요금표](https://www.alibabacloud.com/help/en/model-studio/happywan-prime)의 싱가포르 리전 기준 4K SDR은 출력 초당 **0.51달러**, 4K HDR은 **0.59달러**다. 영상 입력 없이 10초를 생성하면 각각 5.10달러와 5.90달러다. 과금 대상 참조 영상을 넣으면 4K 조건에서는 입력 초당 0.31달러가 별도로 더해진다. 리전에 따라 단가가 다르며, 결과는 HDR 표시가 가능한 기기와 최종 배포 플랫폼에서 각각 확인해야 한다.
