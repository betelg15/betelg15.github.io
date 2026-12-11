---
title: "MobiInfer Android 0.4.9, Qwen4 35B 디코딩 34.1 tok/s의 조건"
date: 2026-12-11T23:50:00+09:00
tags: ["MobiInfer","Android","온디바이스 AI"]
summary: "Snapdragon 8 Elite Gen 5에서 Q2_K로 잰 개발팀 수치다. 모델 패키지는 약 24.8GB이며 상용 조건이 따로 있다."
draft: false
---

[MobiInfer-Android 0.4.9](https://github.com/IPADS-SAI/Mobiinfer-Android/releases/tag/v0.4.9)는 Qwen4-35B-A3B Q2_K를 기본 모델로 바꿨다. Snapdragon 8 Elite Gen 5의 Hexagon NPU에서 개발팀이 잰 디코딩은 초당 34.1토큰, 77토큰 차가운 입력의 프리필은 초당 60.1토큰이다. 1.2K 프리필의 253.1 tok/s는 답변 생성 속도가 아니다.

모델 패키지가 약 24.8GB라서 전부 RAM에 올리는 대신 필요한 전문가 블록을 플래시 저장소에서 읽어 쓴다. 새 버전은 안드로이드의 메모리 압력에 맞춰 전문가 캐시를 줄였다가 복원하고, 전송량을 조절해 화면 끊김을 줄이는 옵션을 더했다. 수치는 특정 SoC·양자화·실험의 결과이며, 발열과 장시간 성능은 개별 기기에서 봐야 한다.

[프로젝트 릴리스 기록](https://github.com/IPADS-SAI/Mobiinfer-Android/releases)에는 앱 코드의 상용 사용에 별도 협약 조건이 적혀 있다. 모델 이용 허가와 앱 이용 조건도 구분해야 한다.
