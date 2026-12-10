---
title: "Synthesia Express-Live: 160ms 대화 판단과 121ms 음성 출력의 차이"
date: 2026-12-10T23:41:00+09:00
slug: "synthesia-express-live-160ms-vs-tts"
description: "영상 대화 연구 프리뷰의 판단 주기와 음성 합성 벤치마크를 분리해 읽습니다."
tags: ["음성 AI","영상 에이전트","벤치마크"]
---

Synthesia가 공개한 **Express-Live는 제품 정식 출시가 아닌 연구 프리뷰**입니다. 사용자가 말을 마칠 때까지 무조건 기다리는 대신, 듣는 중에 고개를 끄덕이거나 짧게 맞장구치고, 실제로 끼어들면 말을 멈추는 식으로 대화 흐름을 처리합니다.

## 160ms와 121ms는 다른 숫자다

- **160ms**는 음성과 선택적인 카메라 영상을 받는 Live-Duplex가 듣기·맞장구·말하기·멈추기 등을 판단하는 주기입니다. 응답이 이 시간 안에 사용자에게 들린다는 뜻은 아닙니다.
- **121ms**는 Cekura의 스트리밍 TTS 시험에서 Live-Voice가 첫 단어를 받은 뒤 첫 소리를 출력한 시간의 중앙값입니다. 다음으로 빠른 Gradium은 276ms였습니다. 음성을 듣고 답을 결정하는 시간, 영상 생성, 통화 네트워크 지연은 이 지표에 들어가지 않습니다.

Cekura가 발표한 별도의 발화 교대 평가에서도 Express-Live가 높은 점수를 받았습니다. 이쪽은 말이 끝나는 시점을 알아채거나 실제로 끼어들었을 때 멈추는지를 봅니다. 전화 상담 도입을 비교할 때는 TTS 속도 하나보다 **사용자 발화 종료에서 첫 응답까지의 시간**, 끼어들었을 때 멈추는 비율, 짧은 맞장구에 잘못 중단하는 비율을 같은 통화 조건에서 나눠 측정하는 편이 좋습니다.

현재 공식 페이지는 제품에 아직 적용되지 않았으며 2027년 1분기 첫 공개를 목표로 관심 등록을 받는다고 안내합니다.

출처: [Synthesia 연구 프리뷰](https://synthesiaresearch.github.io/express-live/) · [Cekura TTS 평가](https://benchmarks.cekura.ai/text-to-speech) · [발화 교대 평가](https://benchmarks.cekura.ai/speech-to-speech/turn-bench) · [Cekura X 게시물](https://x.com/cekuraAi/status/2131028873307656545)
