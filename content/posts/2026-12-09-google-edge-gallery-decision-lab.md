---
title: "Google Decision Lab, 답변을 생성하지 않고 기기에서 선택지 평가"
date: 2026-12-09T07:42:06+09:00
slug: google-edge-gallery-decision-lab
tags: ["Google", "온디바이스 AI", "MediaPipe"]
draft: false
---

Google이 12월 8일 AI Edge Gallery에 Decision Lab을 추가했습니다. 답변 문장을 한 토큰씩 만드는 대신, 주어진 입력을 보고 미리 정한 선택지나 점수를 한 번의 모델 계산으로 평가합니다. 결과가 예·아니오, 몇 가지 행동 중 하나 또는 기준별 점수로 정해져 있는 기능에 알맞습니다.

## 실제로 무엇을 판단하나

AI Dino Run은 점프·숙이기·달리기·대기 중 무엇을 할지 고릅니다. 게임 화면은 60 FPS로 동작하지만, 모든 기기에서 모델이 초당 60번 평가한다는 발표는 아닙니다. Photo Check는 여러 촬영 조건을 기기 안에서 평가하고, 흔들림과 선명도 검사도 함께 통과했을 때 촬영합니다. 이미지를 서버에 보내지 않고 조건을 확인할 수 있다는 점이 핵심입니다.

## Android와 크로스플랫폼 경로는 다르다

- **Android ML Kit GenAI Decisions API:** 지원 기기에서 AICore가 관리하는 Gemini Nano를 사용합니다. APK에 모델 가중치를 넣지 않아도 되지만, API는 알파이고 지원 기기를 확인해야 합니다.
- **MediaPipe Decision Maker:** iOS, 데스크톱, 웹 등에서 쓸 수 있는 경로입니다. EmbeddingGemma 2와 Gemma 4 등 호환 모델 가운데 요구하는 입력 형식과 지연 시간에 맞게 고릅니다.

Google은 Android에서 모델이 이미 로드된 단일 텍스트 질문을 평가할 때 기존 텍스트 생성 대비 3.8~5.5배 빠르고 에너지를 50% 넘게 덜 썼다고 보고했습니다. 이는 특정 비교 조건의 결과이며 카메라 입력이나 첫 실행에 그대로 적용할 수 없습니다. 규칙이 분명한 기능이라도 실제 기기에서 지연 시간과 함께 잘못 통과시키는 비율을 별도로 확인하는 것이 좋습니다.

[Google Developers 공식 발표와 개발 문서](https://developers.googleblog.com/en/on-device-structured-decisions-in-google-ai-edge-gallery/)
