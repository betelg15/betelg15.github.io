---
title: "Live2D Parts Splitter: 캐릭터 그림을 PSD 파츠로 준비하는 도구"
date: 2026-12-10T21:40:02+09:00
draft: false
slug: "live2d-parts-splitter-nano-banana-psd"
tags: ["Live2D","Nano Banana 3","PSD"]
summary: "Gemini로 레이어 설계와 파츠 생성을 하고 PSD로 내보냅니다. Live2D 리깅 자체와는 별개입니다."
---

개발자 sayaka-aiart가 공개한 Live2D Parts Splitter는 캐릭터 일러스트를 Live2D 작업에 가져갈 레이어로 나누고 PSD를 내보내는 도구다. 이전에 살펴본 KomaRig의 자체 리그 포맷과 달리 이 도구의 결과는 **리깅하기 전의 PSD**다.

## 작업 순서

1. 레이어를 수동으로 추가하거나 59층 범용 프리셋을 불러오고, Gemini로 레이어 구성을 제안받을 수 있다.
2. Nano Banana 3로 눈, 입, 머리카락 같은 개별 파츠 이미지를 만든다. 기존 픽셀을 단순히 오려내는 방식이 아니어서 가려진 부분을 만들 수 있는 대신 선이나 색이 원본과 달라질 수 있다.
3. 파츠 위치와 불투명도, 순서, 블렌드 모드를 조정한 뒤 PSD로 내보낸다. Photoshop이나 Live2D Cubism에 가져가는 흐름을 문서로 제공하지만, 메시·디포머와 표정 동작을 자동으로 완성한다는 뜻은 아니다.

GUI는 로컬에서 띄우지만 AI 생성은 Gemini API를 호출한다. 따라서 원본을 보내도 되는지, 레이어별 API 비용이 얼마인지 확인해야 한다. 생성 해상도와 PSD 출력 해상도 역시 각각의 설정이다. 코드는 MIT지만 화면 예시에 쓰인 캐릭터 그림은 해당 라이선스에 포함되지 않는다.

- [Live2D Parts Splitter 공식 저장소와 제약](https://github.com/sayaka-aiart/Live2D-Parts-Splitter)
