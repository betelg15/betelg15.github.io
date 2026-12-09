---
title: "nanoattention 0.3.77: Mac에서 Cohere 음성 인식을 가속한 Metal 구현"
date: 2026-12-10T01:40:00+09:00
slug: nanoattention-0377-cohere-transcribe-metal
tags: ["음성 인식", "Apple Silicon", "Metal"]
draft: false
---

nanoattention 0.3.77이 애플 실리콘에서 Cohere Transcribe 2.0 Nano를 실행하는 Metal 경로를 개선했다. Cohere가 새 음성 모델을 낸 것이 아니라, 별도 프로젝트가 같은 모델을 Mac에서 더 빠르게 실행하도록 손본 릴리스다. 음성 특징을 계산하는 단계와 인코더·디코더의 GPU 연산을 최적화했다.

## 660배의 기준은 오디오 길이다

개발자가 M3 Ultra에서 실행 준비가 끝난 상태로 측정한 결과, 25.68초짜리 영어 샘플의 처리가 0.3.76의 77.78ms에서 38.88ms로 줄었다. 약 660.5배는 오디오 길이를 처리 시간으로 나눈 값이고, 직전 버전 대비 단축은 약 두 배다. 5초 샘플에서는 422.8배였고, 14개 언어 56개 샘플을 합친 처리율은 497배였다.

같은 56개 샘플의 출력은 NeMo 구현과 모두 일치했다고 개발자가 보고했다. 정답 전사와 모두 일치했다는 뜻은 아니다. 실행 준비와 파일 입력·출력에 드는 시간을 포함한 앱 전체 지연도 이 수치와 다르다. Mac 배포판의 명시된 최소 버전은 macOS 15이며, 다른 칩이나 한국어 실사용 성능은 별도 측정이 필요하다.

- [nanoattention 0.3.77 릴리스와 측정 조건](https://github.com/justrach/nanoattention/releases/tag/v0.3.77)
