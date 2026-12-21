---
title: "Ultralytics YOLO iOS 8.9.25: iPhone에서 모델보다 후처리를 줄였다"
date: "2026-12-22 05:05:00 +0900"
slug: "2026-12-22-ultralytics-yolo-ios-8-9-25-core-ai-decode"
tags: ["AI","Ultralytics","iOS","온디바이스"]
summary: "iPhone 17 Pro의 YOLO26n 실험 수치와 Swift 후처리 개선 범위를 구분했다."
---

Ultralytics의 [YOLO iOS SDK 8.9.25](https://github.com/ultralytics/yolo-ios-app/releases/tag/v8.9.25)는 Apple Core AI로 실행한 모델의 출력을 해석하는 Swift 코드를 최적화했다. 모델이 추론을 끝내도 앱에서 쓸 마스크나 경계 상자를 확정하는 시간이 따로 든다. 이번 변경은 그 시간을 줄였다.

[공식 측정](https://x.com/ultralytics/status/2135099335113060794)에서 iPhone 17 Pro로 YOLO26n Core AI INT8을 실행했을 때 회전 경계 상자(OBB)의 SDK 처리 시간이 4.13ms에서 2.58ms로, 픽셀마다 클래스를 나누는 의미 분할은 6.35ms에서 4.26ms로 줄었다. OBB와 일부 다른 후처리에서는 작업을 수천 개로 나누고 잠금으로 결과를 모으던 구현을 더 단순한 순차 처리로 바꿨다. 의미 분할에서는 벡터 연산을 사용해 여러 픽셀을 한꺼번에 비교한다.

2.58ms는 카메라 앱 전체의 프레임 지연이 아니다. 공개 수치는 특정 기기와 모델에 한정된다. 이 릴리스에서도 Core ML은 여전히 기본값이고 Core AI는 호환 기기에서 선택해서 사용한다. 앱에 적용할 때는 SDK 수치와 별도로 카메라 입력에서 화면 표시까지 걸린 시간, 실제 영상에서의 정확도, 발열 상태에서의 지연을 확인하는 편이 낫다.
