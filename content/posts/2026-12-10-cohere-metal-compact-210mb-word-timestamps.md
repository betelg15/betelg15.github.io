---
title: "Cohere-Metal 업데이트: 210MB 음성 인식 모델과 단어별 시간 정보"
date: 2026-12-10T02:40:00+09:00
slug: cohere-metal-compact-210mb-word-timestamps
tags: ["AI", "기술"]
draft: false
---

독립 개발 프로젝트 Cohere-Metal이 Cohere Transcribe 2 Nano를 Mac에서 실행할 때 쓸 수 있는 210MB 경량 가중치 옵션을 추가했다. Cohere가 새 공식 모델을 낸 것이 아니라, 커뮤니티 구현이 기존 모델을 더 작게 실행하도록 바꾼 것이다. 전체 모델은 여전히 기본값이다.

## 용량과 정확도

프로젝트의 LibriSpeech 비교표에서 원본 PyTorch 가중치는 912MB, 경량 파일은 210MB였다. 단어 오류율은 깨끗한 음성에서 1.83% 대 1.84%, 더 어려운 음성에서는 3.46% 대 3.56%였다. 이 표는 프로젝트가 낸 영어 데이터 결과다. 한국어 회의나 잡음이 심한 현장에서 같은 차이가 난다는 뜻은 아니다.

이번 구현은 원본 모델의 정렬 출력을 옮겨 단어별 시각도 제공한다. 비교에서 양쪽 전사에 공통으로 나온 단어의 대부분은 같은 10ms 프레임에 놓였다. 이는 시간 정보가 원본 구현과 얼마나 비슷한지를 본 것이지, 모든 단어의 실제 발화 시점을 독립적으로 측정한 결과는 아니다.

- [Cohere-Metal 공식 저장소와 평가표](https://github.com/BradleyFarquharson/cohere-metal)
- [유지보수자의 업데이트 발표](https://x.com/Neuralithic/status/2130713006669484537)
