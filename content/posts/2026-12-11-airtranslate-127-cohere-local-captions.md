---
title: "AirTranslate 1.27, 맥에서 Cohere 로컬 전사와 Gemini 자막을 선택"
date: 2026-12-11T13:40:00+09:00
draft: false
tags: ["macOS", "STT", "captions"]
summary: "Cohere 모드는 모델을 미리 받아 API 키 없이 실행하며, Gemini 원문 전사는 별도 클라우드 경로입니다."
---

맥용 실시간 자막 앱 AirTranslate가 1.27.0을 공개했습니다. 12월 3일 이후의 업데이트에는 Cohere Transcribe 2.0 온디바이스 전사, Gemini 원문 전사 엔진 전환, 시작 전 준비 상태 표시가 포함됩니다. 기존 Cohere 모델 출시와 달리 이번 소식은 실제 macOS 앱이 두 실행 경로를 제공한다는 것입니다.

## 같은 자막 화면, 서로 다른 처리 경로

Cohere 로컬 모드는 모델을 내려받은 뒤 API 키 없이 14개 언어의 실시간 오디오와 로컬 파일을 전사합니다. Gemini 원문 전사는 gemini-transcribe-live-1을 쓰고 사용자 Gemini API 키가 필요합니다. 클라우드로 보내면 안 되는 오디오를 다룬다면 캡처를 시작하기 전에 활성 엔진을 확인해야 합니다.

앱은 오디오 권한, 엔진, 플로팅 자막 상태를 시작 화면에 표시하고 네 가지 프리셋을 제공합니다. 1.27.0에서는 아이콘 중심 화면으로 바꾸되 설명을 툴팁과 VoiceOver에 유지했습니다. macOS 26 이상이 필요하고, 안내된 DMG·ZIP은 임시 서명되어 있으며 Apple 공증을 받지 않았습니다. 앱 소스는 Apache 2.0이고 각 전사 엔진의 조건은 별도로 확인해야 합니다.

- [AirTranslate 1.27.0 릴리스](https://github.com/himomohi/AirTranslate/releases/tag/v1.27.0)
- [실행 모드·라이선스](https://github.com/himomohi/AirTranslate)
