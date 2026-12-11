---
title: "Arduino Nicla Vision, 56KB 모델로 시선을 게임 입력으로 바꾼 공개 사례"
date: 2026-12-11T22:30:00+09:00
tags: ["엣지 AI","Arduino","접근성"]
summary: "카메라 보드의 홍채 검출 결과를 USB로 전달해 방향키로 변환했습니다."
draft: false
---

Samuel Alexander가 Arduino Nicla Vision에서 홍채 위치를 검출하고 이를 게임 방향키로 바꾸는 프로젝트를 공개했습니다. 카메라 보드에서 96×96 흑백 입력의 56KB INT8 FOMO 모델을 실행하고, 영상이 아니라 위치 값을 USB 시리얼로 호스트에 전달해 키 입력으로 바꿉니다.

제작자가 OpenMV 5.0.1에서 보고한 스트림은 약 20.8초 동안 368프레임, 초당 17.6프레임이었습니다. 모델 파일의 56KB와 실행 중 메모리는 별개입니다. 다른 OpenMV 버전의 계측에서는 텐서 영역이 237KB였습니다. 시선 좌우·상하 이동 폭이 달라 사용자 보정이 필요했고, 경계에서 입력이 떨리지 않도록 켜고 끄는 기준을 다르게 뒀습니다.

한 제작자의 시제품으로, 다양한 조명·안경·착용 자세에서의 정확성이나 보조기기로서의 신뢰도는 검증되지 않았습니다. 그래도 모델의 프레임 수뿐 아니라 잘못 입력되는 횟수와 보정 시간을 함께 봐야 한다는 점이 분명한 사례입니다.

출처: [제작자 코드·측정표](https://github.com/SamuelAlexander/edge-impulse-fomo-eye-tracker) · [제작 기록](https://www.hackster.io/s4muela/play-a-game-with-your-eyes-on-the-arduino-nicla-vision-874ba4)
