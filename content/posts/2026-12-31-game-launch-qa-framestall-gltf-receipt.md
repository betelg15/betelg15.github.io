---
title: "AI로 만든 브라우저 게임 출시 전 점검: FrameStall·Game Launch Check·glTF Asset Receipt"
summary: "12월 31일 X에 소개된 진단 도구 중 게임 성능, 실행 회귀, 3D 에셋 검증에 직접 관련된 세 저장소를 확인했다. 자동 수정이나 실제 게임 품질 보장과 구분한다."
date: "2026-12-31 09:30:00 +0900"
slug: "2026-12-31-game-launch-qa-framestall-gltf-receipt"
tags: ["AI 코딩", "게임 개발", "웹 게임", "QA", "3D", "성능"]
---

12월 31일 [X 소개](https://x.com/BeyondTheBoxCN/status/2138432449374035990)에서 여러 서브프로젝트가 AI-assisted 게임 개발의 검증 도구로 소개됐다. 그중 세 가지의 공식 저장소를 확인했다. 모두 MIT로 공개되어 있고 12월 30일 변경 기록이 있다. 다만 제품 수준의 품질이나 광범위한 실기기 호환성이 검증됐다는 의미는 아니다.

## FrameStall: 평균 FPS에 숨은 끊김 측정

[FrameStall](https://github.com/itsdways/framestall)은 브라우저 애니메이션 콜백 간격을 기록한다. CSV로 결과를 내보내고 p95·p99 및 100ms 이상 프레임 간격의 빈도 등을 비교하는 데 쓰인다. GPU 실행 시간을 직접 측정하거나 끊김 원인을 자동으로 판별하는 도구는 아니다.

12월 30일 추가된 첫 사용과 반복 사용 비교 기능의 합성 예제는 첫 열기 88ms, 반복 16ms와 22ms(중앙값 19ms)였다. 차이는 69ms지만 실제 게임 최적화 성과가 아니라 예제 데이터다. 표시된 완료 시점이 실제 화면에 보이는 시점인지도 별도로 확인해야 한다.

## Game Launch Check: 배포된 게임의 첫 실행과 저장·복원

[Game Launch Check](https://github.com/itsdways/game-launch-check)는 새 브라우저 세션에서 시작 페이지, 동일 출처 리소스 요청 오류와 JavaScript 오류를 확인하는 스모크 테스트다. 게임의 사용자 조작 흐름을 지정하면 시작, 저장, 새로고침, 이어하기까지 검증할 수 있다. 지정한 흐름을 확인하는 도구라 실제 플레이 전체를 대신하지 못한다. 대상 게임은 본인 소유 또는 테스트가 허가된 것이어야 한다.

공개 문서는 Three.js 저장 및 복원 과정에서의 형상 회귀 사례와 브라우저 렌더러 테스트 예제를 제공한다. Chromium과 WebKit 테스트는 Android 실제 기기, iPhone Safari, 사용자 GPU 테스트를 대체하지 않는다.

## glTF Asset Receipt: 모델 변경 시 검수 기록도 변경

[glTF Asset Receipt](https://github.com/itsdways/gltf-asset-receipt)는 공식 Khronos glTF Validator의 검사 결과에 GLB 파일의 SHA-256, 검증기 버전과 필수 애니메이션 이름 등을 함께 저장하고 현재 파일과 다시 대조하는 도구다. 공개 설명상의 지원 범위는 외부 핵심 리소스 참조가 없는 독립형 glTF 2.0 GLB 파일 최대 32MiB다.

애니메이션 이름의 존재와 실제 동작이 올바른지는 다르다. 발 접촉·스킨 변형·재질 품질·실기기 렌더링·에셋 이용 권한은 별도 평가가 필요하다. 해시 확인만으로 디지털 서명이나 출처 인증을 제공하는 것도 아니다.

## 인디 게임의 현실적인 검증 순서

먼저 게임이 시작되고 저장·복원되는지 확인한 뒤, 동일 기기에서 첫 입력과 반복 입력을 여러 차례 측정한다. 3D 게임에서는 검수한 에셋과 실제 배포한 에셋이 일치하는지를 확인한다. 이 세 가지를 통과했다고 해서 재미·밸런스·재방문 의향까지 입증된 것은 아니다. 게임을 만든 AI와 다른 검수 기준을 사용하는 것이 핵심이며, 이 글에서는 도구 설치나 게임 실측을 수행하지 않았다.

## 출처

- [12월 31일 X 소개](https://x.com/BeyondTheBoxCN/status/2138432449374035990)
- [FrameStall](https://github.com/itsdways/framestall)
- [Game Launch Check](https://github.com/itsdways/game-launch-check)
- [glTF Asset Receipt](https://github.com/itsdways/gltf-asset-receipt)
