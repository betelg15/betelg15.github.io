---
title: "Smallest AI Controller v1: 음성 에이전트의 말 끊기와 응답 대기 시간 비교"
summary: "발화 종료 판단 모델 Controller의 발표와 LiveKit 공개 벤치마크를 대조했다. 5% 오판 예산에서 영어 대기 시간은 736ms이며 독립 서비스 공개와 한국어 결과는 확인되지 않았다."
date: "2026-12-29 15:00:00 +0900"
slug: "2026-12-29-smallest-controller-v1-end-of-turn"
tags: ["AI", "Voice Agent", "Speech", "Benchmark"]
---

Smallest AI가 음성 대화 중 사용자가 말을 마쳤는지를 판별하는 Controller를 소개했다. 잠깐 생각하는 침묵과 말을 끝낸 뒤의 침묵을 구분하는 것이 목적이다. 단순한 음성 인식 속도가 아니라 대화의 흐름을 다루는 모델이다.

## 공개 평가에서 확인한 수치

LiveKit의 EoT Benchmark 공개 결과는 Controller v1을 별도 항목으로 기록한다. 영어 검증 데이터 2,288턴과 힌디어 400턴에 대한 결과 파일이 공개되어 있다. 영어 표의 일부 비교는 다음과 같다.

| 모델 | 오판율 300ms 기준 | 오판율 600ms 기준 | 오판율 5% 기준 대기 | 오판율 10% 기준 대기 |
|---|---:|---:|---:|---:|
| Controller v1 | 19.0% | 7.3% | 736ms | 473ms |
| LiveKit v1.1 | 13.4% | 7.5% | 810ms | 414ms |
| ISSEN-EOT v1.3 | 17.6% | 7.1% | 875ms | 488ms |

오판율은 아직 말을 마치지 않은 시점에 대화를 끊는 경우를 의미한다. 5%로 제한하면 Controller의 대기 시간이 비교 모델보다 짧지만, 300ms 안에 판단하도록 제한하면 LiveKit v1.1의 오판율이 낮다. 따라서 어느 모델이 언제나 더 낫다는 결론은 아니다. 736ms는 추론 연산 속도나 사용자의 전체 응답 시간도 아니다.

## 제품 개발 관점

- 음성 인식, 발화 종료 판단, 답변 생성, 음성 합성의 지연을 각각 측정할 필요가 있다.
- 언어 학습 앱처럼 말하는 도중의 긴 침묵이 자연스러운 제품은 짧은 대기 시간보다 사용자의 문장을 끝까지 듣는 비율이 중요할 수 있다.
- 공개 시험에 포함된 Controller의 언어는 영어와 힌디어다. 전체 데이터셋이 14개 언어라는 사실을 Controller의 한국어 지원으로 해석하면 안 된다.

## 공개 범위와 한계

LiveKit 문서에 따르면 Controller는 Smallest AI의 Hydra와 Atoms 음성 에이전트에 포함되는 모델이며 일반 개발자에게 독립 서비스로 제공된다는 근거는 없다. 평가용 접속 정보가 존재한다고 해서 공개 API나 다운로드 가능한 가중치라는 의미도 아니다. 기존 Pulse 2.0의 내장 발화 종료 모델 수치와 섞지 않았다. 한국어 평가, 이용 단가, 실제 통화 품질은 별도 검증하지 않았다.

## 출처

- [Smallest AI 발표](https://x.com/smallest_AI/status/2137766668944421259)
- [LiveKit EoT Benchmark 및 공개 결과](https://github.com/livekit/eot-bench)
- [ISSEN-EOT 비교 자료](https://www.issen.com/isseneot/)
- [Smallest AI Pulse 2.0 모델 카드](https://docs.smallest.ai/model-cards/speech-to-text/pulse-2-0)
