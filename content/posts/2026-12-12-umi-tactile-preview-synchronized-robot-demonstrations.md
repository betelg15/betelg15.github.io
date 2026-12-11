---
title: "UMI 촉각 조작 데이터, 영상·깊이·접촉을 동기화한 샘플 공개"
date: 2026-12-12T00:40:00+09:00
tags: ["Robotics","Datasets"]
summary: "공개 미리보기는 0.56시간 123개 에피소드입니다. 업체 전체 수집량 1천 시간 이상과 공개 분량은 다릅니다."
draft: false
---

## 무엇을 볼 수 있나

Intelligence Factory Labs는 12월 10일 사람의 핸드헬드 그리퍼 시연을 기록한 UMI 촉각 조작 데이터 모음을 알렸습니다. 공개 미리보기는 0.56시간에 123개 에피소드이며, 그중 115개가 촉각 패드를 포함합니다. 손목·위쪽 영상, 손목 깊이, 그리퍼 자세와 개폐, 촉각을 같은 기록에서 확인할 수 있습니다. 음성은 일부 에피소드만 포함됩니다.

데이터 카드는 손목 영상·깊이·그리퍼 자세를 30Hz, 촉각 패드를 포함한 에피소드의 촉각 입력을 86~91Hz로 안내합니다. 포맷은 MCAP입니다. 사용할 때는 같은 인덱스를 바로 묶기보다 타임스탬프로 채널을 맞추고, 없는 채널을 구분하는 편이 안전합니다.

## 접근과 이용 조건

수집처가 밝힌 1천 시간 이상은 전체 규모입니다. 케이블 삽입, 집어 옮기기 및 기본 동작별 세트는 접근 승인이 필요합니다. 미리보기도 연구·평가용이며 제품 모델 학습을 포함한 상업 사용은 서면 합의가 필요합니다.

- [Intelligence Factory Labs 공식 컬렉션](https://huggingface.co/collections/intelligencefactorylabs/umi-tactile-manipulation-data)
- [공개 미리보기 데이터 카드와 이용 조건](https://huggingface.co/datasets/intelligencefactorylabs/umi-tactile-preview)
