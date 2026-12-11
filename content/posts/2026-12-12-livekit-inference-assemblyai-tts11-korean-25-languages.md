---
title: "LiveKit Inference에 AssemblyAI TTS 1.1 추가, 한국어 포함 25개 언어"
date: 2026-12-12T04:30:00+09:00
tags: ["LiveKit","AssemblyAI","음성 합성"]
summary: "LiveKit 관리형 경로에서는 별도 AssemblyAI 키 없이 TTS 1.1을 사용하고, 계정 전용 복제 음성은 플러그인에서 쓴다."
draft: false
---

LiveKit이 관리형 Inference에 AssemblyAI TTS 1.1을 추가했다. 기존 AssemblyAI 모델 자체의 출시와 달리, 이번 변화는 LiveKit 에이전트에서 이 모델을 관리형으로 고를 수 있다는 점이다. 모델 식별자는 assemblyai/assemblyai-tts-1-1이고 한국어·일본어·광둥어 등을 포함해 25개 언어를 지원한다.

## 관리형 호출과 플러그인의 차이

LiveKit Inference는 별도 AssemblyAI API 키를 요구하지 않고 사용량과 호출 한도를 LiveKit Cloud에서 관리한다. AssemblyAI 자체 계정에서 복제한 음성을 사용하거나 제공사에서 직접 과금과 한도를 관리할 팀에는 플러그인 경로가 있다. 두 연결에서 인증과 청구 주체를 같은 것으로 보면 안 된다.

공식 데모에서 첫 응답 시작이 약 50ms였다는 설명은 특정 예제의 수치다. 실제 음성 앱은 인식, 모델 추론, 네트워크, 재생 버퍼까지 합친 구간이 중요하다. 한국어 에이전트라면 같은 음성으로 고유명사와 숫자를 읽게 해 보고 첫 음성이 들릴 때까지의 시간을 직접 재는 편이 좋다.

- [LiveKit 공식 연동 문서](https://docs.livekit.io/agents/models/tts/assemblyai/)
- [LiveKit 공개 안내](https://x.com/livekit/status/2131465103631397182)
