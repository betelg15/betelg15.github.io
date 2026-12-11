---
title: "LichtFeld Studio의 LiDAR→3DGS 현장 데모: 성벽 촬영 16분, 처리 파이프라인 21분"
date: 2026-12-12T05:15:00+09:00
tags: ["3DGS","LiDAR","LichtFeld Studio"]
summary: "Tersus MVP S1로 촬영한 성벽 사례다. 단일 데모의 제작자 시간이며, 공개 안정판 성능 수치는 아니다."
draft: false
---

LichtFeld Studio의 Janusch Patas가 Tersus MVP S1 핸드헬드 LiDAR로 중세 성벽과 방어벽을 기록한 3D Gaussian Splatting 테스트를 공개했다. 앞서 소개한 LiDAR 통합의 새 현장 사례이며, 새 안정판 발표는 아니다.

## 제작자가 공개한 범위

현장 캡처는 **16분**, LichtFeld Studio에서의 **SLAM과 3DGS 처리 파이프라인은 총 21분**이었다고 제작자가 밝혔다. 두 숫자는 서로 다른 구간이며, 영상만으로 두 단계가 얼마나 겹쳤는지나 작업 전체의 소요 시간을 단정할 수 없다. 제작자 설명에는 이 실행의 GPU 모델, 원시 데이터 크기, 정합 오차가 공개돼 있지 않다.

3D 기록 작업이라면 촬영·정합·학습 시간을 나눠 측정하고, 가려진 부분의 누락과 장거리 구간의 정합 오차를 같이 보는 게 유용하다. 프로젝트의 공개 코드와 센서 사양은 확인할 수 있지만, 해당 통합이 일반 사용자용 안정판에서 같은 속도로 동작하는지는 별도 검증이 필요하다.

- [제작자 현장 실험 발표](https://x.com/janusch_patas/status/2131467806772220201)
- [LichtFeld Studio 공식 프로젝트](https://lichtfeld.io/)
- [공식 장비 협력 안내](https://portal.lichtfeld.io/newsletter/v054-is-close-kristof-joins-the-team-and-what-you-asked-for/)
