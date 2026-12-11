---
title: "Trelis Streaming Transcription 1: 480ms 단위 음성 인식 가중치 공개"
date: 2026-12-12T01:50:00+09:00
tags: ["ASR","Streaming","Speech"]
summary: "한국어 등 20개 언어의 모델과 WebSocket 서비스의 조건을 구분한다."
draft: false
---

Trelis가 **Streaming Transcription 1** 가중치를 공개했다. 한국어를 포함한 20개 언어를 지원하고, 미래 오디오를 기다리지 않고 고정 480ms 청크마다 중간 전사를 생성한다. 480ms는 처리 단위로, 네트워크를 포함한 첫 응답이나 발화 종료까지의 지연을 뜻하지 않는다.

공식 서비스 페이지 기준 WebSocket 요금은 오디오 1시간당 $0.05이며, 호스팅 경로에서는 별도 모델로 추가 언어를 처리한다. 제공사 자체 비정제 음성 비교에서 여덟 구간 평균 오류는 Trelis 24.02%, Scribe v3 Live 20.30%, Gemini Transcribe Live 1 25.68%였다. 외부 재현 결과나 한국어 단독 수치로 볼 수 없다.

기본 모델은 단일 화자나 이미 분리된 채널에 맞춰져 있다. 가중치는 **PolyForm Small Business 1.0.0**이므로 상용 도입 전 자격 요건을 확인해야 한다.

- [모델 카드](https://huggingface.co/Trelis/streaming-transcription-1)
- [공식 스트리밍 API 및 평가](https://trelis.com/api/streaming-asr/)
