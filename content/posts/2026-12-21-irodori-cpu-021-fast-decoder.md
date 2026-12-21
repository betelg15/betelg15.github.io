---
title: "irodori-cpu 0.2.1: 일본어 읽어주기에 24kHz 빠른 디코더가 기본 적용"
date: 2026-12-21 21:56:00 +0900
slug: "2026-12-21-irodori-cpu-021-fast-decoder"
tags: ["TTS", "일본어", "CPU"]
summary: "irodori-cpu 0.2.1은 MF 읽어주기에 Fast Decoder를 기본 적용했다. CLI·서버 기본값과 출력 샘플레이트는 구분해야 한다."
---

일본어 음성 합성을 GPU 없이 실행하는 irodori-cpu가 [0.2.1](https://github.com/nyosegawa/irodori-cpu/releases/tag/v0.2.1)을 공개했다. 새 일본어 음성 모델을 낸 것이 아니라, 합성 결과를 실제 파형으로 바꾸는 과정에 Aratako의 Fast Decoder를 추가하고 읽어주기 스크립트에서 MF 모델과 함께 기본으로 쓰도록 했다.

## 빠른 설정이 모든 호출에 적용된 것은 아니다

읽어주기 기능의 기본값만 바뀌었다. CLI·워커·서버의 기존 오디오 기본값은 유지된다. 빠른 설정을 명시하면 CLI는 24kHz 파일을 쓰고, 워커는 이를 48kHz로 변환한다. 샘플레이트 표기가 48kHz로 바뀌어도 원래 24kHz 출력이 담지 못한 고역이 되살아나는 것은 아니다. 원본 대역폭이 필요한 읽어주기에는 기존 디코더로 되돌리는 옵션이 있다. 빠른 디코더 가중치는 첫 사용 시 약 37MB를 받는다.

## 벤치마크는 같은 모델끼리 비교하는 편이 낫다

[저장소의 Muse 비교](https://github.com/nyosegawa/irodori-cpu)에는 같은 MF 모델로 20문장, 총 142.6초 분량을 합성한 결과가 있다. 초기 로딩을 뺀 3회 중앙값은 기존 디코더 38.1초, Fast Decoder 20.9초로 약 1.83배였다. EPYC 9D25 환경에서 나온 수치이며, 다른 CPU나 짧은 단일 요청에도 같은 배율이 나온다는 뜻은 아니다.

긴 글을 듣는 용도라면 두 설정으로 같은 문단을 만들어 실행 시간과 함께 자음의 선명도, 문장 연결부의 자연스러움을 비교해 볼 만하다. [이전 irodori-cpu 글](https://betelg15.github.io/posts/2026-12-14-irodori-cpu-japanese-tts-epyc-int8/index.html)에서 다룬 CPU 양자화와는 별개의 변경이다.
