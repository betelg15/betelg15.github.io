---
title: "ElevenAPI, 녹음의 연기를 보존하는 Voice Changer v2 추가"
date: 2026-12-11T20:10:00+09:00
summary: "녹음 기반 게임 대사와 후반 작업용 모델입니다. 이전 API 호출의 기본 동작도 확인해야 합니다."
draft: false
tags: ["음성 AI","API"]
---

ElevenLabs가 Voice Changer v2의 API 제공을 발표했습니다. 대본에서 새 음성을 합성하는 TTS와 달리, 입력 녹음의 말하는 속도와 감정, 호흡 같은 연기 요소를 활용해 다른 음색으로 바꾸는 방식입니다.

## 연동할 때 달라지는 점

현재 가이드는 모델 ID를 생략하면 v2를 사용한다고 안내합니다. v1 모델은 사용 중단 예정이지만 아직 동작합니다. 음정·억양·멜로디·말의 박자를 따로 제어할 수 있으며, 노래나 역동적인 연기와 일반 대화는 설정의 적용 범위가 다릅니다. 기존 파이프라인에서는 같은 녹음을 고정해 발음과 타이밍을 다시 비교하는 편이 좋습니다.

## 사용 범위

완성 음원이나 게임 대사의 후반 작업에 맞춘 기능입니다. 실시간 회의 환경의 지연을 보장한다는 뜻은 아닙니다. 권리를 확보한 음원과 목소리만 사용하고, 사용자가 녹음을 변환한다는 점을 알 수 있게 해야 합니다.

[ElevenAPI Voice Changer 가이드](https://elevenlabs.io/docs/eleven-api/guides/cookbooks/voice-changer) · [모델별 공식 안내](https://elevenlabs.io/docs/overview/capabilities/voice-changer)
