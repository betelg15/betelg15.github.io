---
title: "Roboflow의 Nano Banana 3 분할 실험: 모양이 맞아도 마스크가 어긋난다"
date: 2026-12-12T01:50:00+09:00
tags: ["Computer Vision","Segmentation","Roboflow"]
summary: "색상 마스크의 외견뿐 아니라 원본 픽셀과의 위치 일치를 검수해야 한다."
draft: false
---

Roboflow 연구진은 Nano Banana 3에 텍스트·박스·점을 주고 개체별 색상 마스크를 만든 뒤 SAM 3.1 및 GPT-6.2 Astra Low 사례와 비교했다. 가늘고 겹친 물체에서 경계가 선명한 것처럼 보이는 경우가 있었지만, 그 자체가 위치 정확성을 뜻하지 않았다.

배수구 실험에서 생성된 마스크는 구멍 모양을 그럴듯하게 반복했지만 원본의 빈칸이 아닌 격자 막대 쪽으로 밀렸다. 보드게임 사진에서는 한 조각을 누락하고 다른 마스크의 위치도 어긋났다. 이 자료는 공개 예시 중심의 실험이지 표준 데이터 전체의 정확도 순위가 아니다.

라벨링에 쓴다면 어려운 표본 일부에서 먼저 원본과 오버레이를 비교하고, 빠진 개체와 위치 이동을 별도로 검수하는 편이 안전하다.

- [Roboflow 실험과 비교 이미지](https://roboflow.com/blog/instance-segmentation-with-nano-banana-3)
