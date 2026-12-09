---
title: "Segmind에 HappyWan 추가: 45초 영상과 참조 영상 과금 기준"
date: 2026-12-09T17:50:00+09:00
slug: segmind-happywan-video-reference-billing
draft: false
tags: ["HappyWan", "Segmind", "영상 생성", "API"]
---

알리바바의 영상 모델 HappyWan을 [Segmind](https://www.segmind.com/wan-4)에서도 사용할 수 있습니다. 모델 최초 공개와는 별개인 호스팅 소식입니다. Segmind는 표준형과 Prime 모두 한 번에 2~45초, 480p·720p·1080p, 오디오 동시 생성을 제공한다고 안내합니다. [알리바바 모델 문서](https://www.alibabacloud.com/help/en/model-studio/happywan)

## 45초는 완성 영상의 길이

텍스트나 시작·끝 프레임으로 영상을 만들거나, 이미지·동영상·오디오를 참고 자료로 사용할 수 있습니다. Segmind가 안내하는 참조 개수 상한은 이미지 50개, 동영상 10개, 오디오 10개입니다. 45초는 **출력되는 영상 길이**이지 작업 대기 시간이 아닙니다. Segmind가 같은 480p·10초 예제로 측정한 시간은 표준형 약 4분, Prime 약 2분이며, 개별 테스트 결과입니다.

## 편집 비용은 출력 길이만 보면 부족하다

Segmind의 공개 종량제 표에서 1080p는 표준형 초당 **$0.1684**, Prime **$0.2653**입니다. 표준형 1080p로 출력 10초만 계산하면 약 $1.68이지만, [모델 안내](https://www.segmind.com/models/happywan)에 따르면 참조 동영상 길이도 과금에 포함됩니다. 기존 클립에서 한 부분만 고칠 때는 원본 전체를 매번 넘기기보다 필요한 구간을 잘라 비교하는 편이 비용을 예측하기 쉽습니다. 표기 단가는 Segmind 기준이며 다른 제공업체의 가격이나 동일한 처리 시간을 의미하지 않습니다.
