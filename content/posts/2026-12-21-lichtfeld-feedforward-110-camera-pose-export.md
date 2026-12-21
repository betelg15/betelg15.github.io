---
title: "FeedForward 1.1: 영상에서 3DGS 학습용 카메라 위치를 추정한다"
date: 2026-12-21 20:53:00 +0900
slug: 2026-12-21-lichtfeld-feedforward-110-camera-pose-export
tags: ["3DGS","3D 재구성","LichtFeld Studio"]
summary: "LichtFeld Studio용 플러그인이 영상에서 카메라 위치와 점군을 얻어 COLMAP 형식으로 내보낸다. 29초는 최종 스플랫 학습 시간이 아니다."
---

LichtFeld Studio용 **FeedForward** 플러그인은 동영상이나 순서가 있는 사진에서 카메라 자세와 점군을 추정한다. LingBot-Map, VGGT-Omega 또는 LoopMap을 사용해 결과를 COLMAP 형식으로 내보낸다. 기존 COLMAP 재구성 단계의 대안이지, 하위 도구와 주고받는 파일 형식을 없애는 것은 아니다.

### 29초의 조건

개발자는 30초 거리 영상에서 120개 뷰를 골라 RTX 4070 Ti SUPER로 처리했다. 1.1.0과 커널 캐시가 준비된 재실행에서 프레임 준비·재구성·내보내기까지 29초였고 원래 공개된 재구성은 68초였다. **29초는 데이터셋 준비 시간이지 완성된 3D 장면의 제작 시간이 아니다.** 같은 표의 공원 영상 240개 뷰에서는 2분 31초가 걸렸다.

### 장면에 쓰기 전에 확인할 것

점군이 촘촘해도 카메라 위치가 틀리거나, 벽이 겹치거나, 떠 있는 점이 남을 수 있다. 다음에 스플랫을 학습하기 전에 카메라 경로가 실제 촬영 경로와 비슷한지, 학습에 쓰지 않은 시점에서도 형태가 맞는지를 확인할 만하다. 플러그인의 코드 라이선스와 사용하는 모델·샘플 장면의 조건은 별개이며, 개발 문서는 일부 Meta 모델 및 파생 결과를 비상업 연구용으로 안내한다.

- [FeedForward 공식 저장소와 비교 조건](https://github.com/Draftmode25/FeedForward-for-LichtFeld-Studio)
- [LichtFeld Studio 플러그인 목록](https://lichtfeld.io/plugins/)
