---
title: "Inori의 Live2D 제작 키트: 한 장의 그림에서 PSD 분리와 Cubism 작업을 돕는 알파"
date: 2026-12-09T21:50:00+09:00
slug: inori-live2d-vtuber-kit-desktop-alpha
tags: ["Live2D", "AI 에이전트", "VTuber"]
draft: false
---

개인 개발자 Inori가 12월 5일 VTuber 제작 키트 **v1.0.0 알파**를 데스크톱 앱으로 공개했습니다. 12월 9일 소개에선 한 장의 캐릭터 그림을 Live2D 모델로 만드는 목표를 다시 설명하면서 Nano Banana 3 지원 계획을 밝혔습니다. 데스크톱 알파에서 공개한 기능과 앞으로의 계획은 다릅니다.

### 그림을 자르는 것과 모델을 만드는 것은 다르다

개발자는 알파에서 PSD 생성 속도를 개선했고, AI 에이전트가 백그라운드에서 Live2D 모델링 작업을 할 수 있다고 설명했습니다. 앞서 공개한 PSD 작업 흐름은 캐릭터 파츠 생성, 배경 투명 처리, 레이어 조립을 포함합니다. 이후 모델링은 Live2D Cubism Editor를 에이전트가 조작하는 별도 단계입니다.

Live2D 공식 문서에서도 일러스트를 파츠별로 나눈 PSD를 가져오면 레이어별로 ArtMesh가 만들어지지만, 모양을 자연스럽게 변형하기 위한 편집은 따로 설명합니다. 그래서 레이어가 나뉜 PSD와 표정·고개 회전 등에 맞춰 움직이는 리깅 결과는 같은 산출물이 아닙니다.

### 지금 이용할 수 있는 범위

- 개발 공지상 12월 5일 데스크톱 알파는 구독자 한정입니다. 공개 소스 저장소나 라이선스가 확인된 상태는 아닙니다.
- 12월 9일의 Nano Banana 3 지원은 계획입니다. 현재 배포판에 포함됐다는 확인은 없습니다.
- 그림 스타일별 분리 정확도나 지원 OS·Cubism 버전, 모델을 완성하기까지 필요한 수동 수정량은 별도로 검증하지 않았습니다. 첫 테스트에서는 가려진 부분의 보완, 눈·입 경계, 움직일 때의 겹침을 먼저 보는 편이 좋습니다.

출처: [개발자 알파 공개](https://x.com/lnkiai/status/2129163643992580528) · [12월 9일 개발자 소개](https://x.com/lnkiai/status/2130640280269570498) · [Live2D 공식 파츠 분리 안내](https://docs.live2d.com/en/cubism-editor-manual/divide-the-material/) · [Live2D ArtMesh 안내](https://docs.live2d.com/en/cubism-editor-manual/concept-of-artmesh/)
