---
title: "한국어 낭독 382개로 비교한 Cohere Transcribe 2와 Whisper"
date: 2026-12-09T13:03:41+09:00
slug: cohere-transcribe-2-whisper-korean-fleurs-benchmark
tags: ["Cohere","Whisper","ASR","한국어"]
draft: false
---

[June Oh의 독립 벤치마크](https://june-oh.github.io/transcribe2-korean-benchmark/)가 FLEURS 한국어 테스트셋 382개 발화(약 80분)에서 Cohere Transcribe 2 두 종과 Whisper 두 종을 비교했습니다. 가장 눈에 띄는 결과는 Nano와 Whisper large-v3의 차이가 숫자 표기 채점 규칙에 따라 사실상 사라졌다는 점입니다.

| 글자 오류율(낮을수록 좋음) | Transcribe 2 2B | Nano | Whisper large-v3 | Whisper turbo |
| --- | ---: | ---: | ---: | ---: |
| 기본 채점 | 1.63% | 2.30% | 2.50% | 2.93% |
| 숫자 읽기 인정 | 1.47% | 2.06% | 2.05% | 2.32% |

기본 채점도 문장부호와 띄어쓰기, 괄호 속 영문을 제외합니다. 두 번째 채점은 여기에 ‘30’과 ‘삼십’처럼 읽는 말이 같은 경우도 인정합니다. 2B가 두 조건에서 가장 낮았지만, Nano와 large-v3의 0.01%p 차이는 확실한 우위로 읽을 수 없습니다. 표의 수치는 [Cohere 공식 발표](https://cohere.com/blog/transcribe-2)가 아니라 독립 실험 결과입니다.

속도는 따로 봐야 합니다. 실험에 사용한 i7-14700K에서 8스레드 FP32로 3분 녹음을 처리하는 데 Nano 약 6초, 2B 19초, turbo 38초, large-v3 67초가 걸렸습니다. 반면 짧은 발화를 하나씩 처리할 때는 turbo가 더 빨랐습니다. 낭독 데이터라 회의, 통화, 방언, 소음 환경에 그대로 적용할 수 없습니다. 실제 도입을 검토한다면 CER 외에도 금액·시간·고유명사가 업무에 필요한 표기대로 나오는지 별도로 확인하는 것이 좋겠습니다.
