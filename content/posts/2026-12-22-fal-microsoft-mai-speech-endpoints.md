---
title: "fal, Microsoft MAI 음성 API 5종 추가: 합성 28개 로케일·전사 60개 언어"
date: 2026-12-22 00:30:00 +0900
slug: "2026-12-22-fal-microsoft-mai-speech-endpoints"
tags: ["Microsoft", "fal", "음성 AI", "API"]
summary: "fal이 Microsoft MAI Voice와 Transcribe의 다섯 가지 엔드포인트를 추가했다. 음성 합성과 전사의 범위, 파일 처리와 실시간 연결의 차이를 구분했다."
---

fal이 Microsoft MAI 음성 모델을 API로 제공하기 시작했다. 이번 소식은 fal을 통한 이용 경로가 늘어난 것이지, 다섯 종류의 새 모델이 동시에 처음 공개됐다는 뜻은 아니다. [fal의 발표](https://x.com/fal/status/2135028149838569868) · [fal 모델 목록](https://fal.ai/explore?deprecated=false)

| 필요한 작업 | 선택지 |
|---|---|
| 긴 내레이션·음성 콘텐츠 | MAI-Voice-2.1 |
| 대화형 서비스에서 짧은 응답 합성 | MAI-Voice-2.1-Flash |
| 녹음 파일 전사, 화자 구분, 고유명사 힌트 | MAI-Transcribe-2 |
| 스트리밍 계열 모델을 오디오 파일에 적용 | MAI-Transcribe-2-Streaming의 Speech-to-Text 엔드포인트 |
| 들어오는 오디오를 실시간으로 전사 | MAI-Transcribe-2-Streaming의 Realtime WebSocket 엔드포인트 |

## 모델 선택에서 헷갈리기 쉬운 점

28개는 음성 합성 로케일이고, 60개는 음성 전사 언어다. 일반 전사 엔드포인트에는 화자 구분과 최대 200개 키워드의 사용자 지정 어휘가 명시돼 있다. 이 기능이 실시간 엔드포인트에도 그대로 제공된다고 가정하지 말고 각각의 스키마를 확인해야 한다. [모델 목록](https://fal.ai/explore?deprecated=false)

[Flash 합성 페이지](https://fal.ai/models/microsoft/mai-voice-2.1/flash/text-to-speech)는 1,000자당 0.015달러로 표시한다. 이는 Flash 합성의 단가이며, 전사나 전체 음성 에이전트의 비용은 아니다. 상담 서비스라면 파일 전사 정확도와 별도로, **말을 끝낸 뒤 첫 응답 음성이 들릴 때까지의 시간**과 한국어 고유명사 정확도를 실제 환경에서 비교할 만하다. 공개 모델 목록은 전체 응답 지연이나 한국어 정확도를 보장하지 않는다.
