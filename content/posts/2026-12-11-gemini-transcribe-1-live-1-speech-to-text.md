---
title: "Gemini Transcribe 1과 Live 1: 긴 녹음과 실시간 받아쓰기의 차이"
slug: "gemini-transcribe-1-live-1-speech-to-text"
date: 2026-12-11T02:30:00+09:00
draft: false
tags: ["Gemini","음성 인식","Google"]
summary: "긴 녹음용 모델과 실시간 스트리밍 전사용 모델의 입력·화자 분리 조건을 구분했습니다."
---

Google은 12월 10일 음성을 텍스트로 바꾸는 **Gemini Transcribe 1**과 **Gemini Transcribe Live 1**을 발표했습니다. 전자는 회의나 팟캐스트처럼 이미 녹음된 파일, 후자는 통화나 실시간 자막처럼 입력이 계속 들어오는 상황에 초점을 둡니다. 발표문은 Gemini API, Google AI Studio와 기업용 환경에서 제공을 시작한다고 안내합니다.

## 8시간 입력과 최대 8명 화자 구분은 다른 조건입니다

Transcribe 1은 길게는 8시간 연속 오디오를 받고 단어별 시각 정보를 돌려줍니다. 다만 **최대 8명의 화자를 구분하는 기능은 15분 미만 녹음**에 관한 조건입니다. 8시간짜리 회의 전체에서 8명의 발언을 같은 방식으로 나눈다고 해석하면 안 됩니다. 두 모델은 요청당 최대 1,000개의 용어를 넣어 도메인 어휘 인식에 반영하는 기능도 안내합니다.

실시간 통화 시스템이라면 자막이 처음 나타나는 시간과 최종 문장이 확정되는 시간을 따로 측정하는 편이 좋습니다. 긴 녹음이라면 처음부터 끝까지 용어, 숫자, 화자 표시가 얼마나 안정적인지 확인해야 합니다. Google이 소개한 초기 고객 사례는 각각의 환경에서 나온 결과로 모든 언어나 잡음 조건의 정확도를 보장하지 않습니다.

- [Google 공식 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [Google Cloud 모델 문서](https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1)
