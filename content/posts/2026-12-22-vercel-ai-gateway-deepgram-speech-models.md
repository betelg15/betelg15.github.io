---
title: "Vercel AI Gateway에 Deepgram 추가: 녹음 전사부터 실시간 음성 응답까지"
date: "2026-12-22 05:54:00 +0900"
slug: "2026-12-22-vercel-ai-gateway-deepgram-speech-models"
tags: ["AI","Vercel","Deepgram","음성 에이전트"]
summary: "게이트웨이에 추가된 모델 6개의 역할과 데이터 조건을 정리했다."
---

[Vercel 공식 변경 기록](https://vercel.com/changelog/deepgram-now-available-on-ai-gateway)에 따르면 AI Gateway에 Deepgram 음성 모델 6개가 추가됐다. 새 음성 모델 출시가 아니라 이미 있는 모델을 Vercel의 공통 API 키, 사용량·지출 화면과 연결할 수 있게 한 변경이다.

| 작업 | Vercel에 등록된 모델 |
| --- | --- |
| 녹음 파일 전사 | Nova-3, Nova-3 Medical |
| 실시간 음성 전사·발화 종료 감지 | Flux General 영어·다국어 |
| 생성할 문장이 이미 있을 때 음성 합성 | Aura-2 |
| 답변이 생성되는 동안 이어서 음성 출력 | Flux TTS |

음성 에이전트에서 발화 종료 감지와 음성 합성은 다른 단계다. Flux로 이용자가 말을 끝냈는지 판단하고, 별도 언어 모델로 답변을 만든 뒤, 답변을 끝까지 기다리지 않고 Flux TTS로 읽기 시작하는 구성이다. Vercel의 연동 예제에서 스트리밍 합성 함수에는 아직 실험적 API 표기가 붙어 있다.

Vercel은 Deepgram 요금에 별도 마크업이 없으며, **Vercel이 제공하는 공급자 키**로 처리한 요청은 Deepgram의 모델 개선 프로그램에 자동으로 참여하지 않는다고 설명했다. 모델 개선 프로그램에 참여하지 않는다는 것과 모든 데이터가 저장되지 않는다는 것은 별개다. 고객 통화처럼 민감한 오디오가 있다면 자체 키를 쓰는 경우와 로그·데이터 보관 범위까지 따로 확인하는 편이 낫다.
