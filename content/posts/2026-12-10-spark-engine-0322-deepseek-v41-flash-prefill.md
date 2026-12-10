---
title: "spark-engine 0.3.22: DGX Spark 2~3대에서 DeepSeek V4.1 Flash 프리필 개선"
date: 2026-12-10T16:32:52+09:00
slug: "spark-engine-0322-deepseek-v41-flash-prefill"
tags: ["DGX Spark", "DeepSeek", "LLM 추론"]
draft: false
---

커뮤니티 추론 엔진 spark-engine이 12월 10일 v0.3.22를 공개했다. DeepSeek V4.1 Flash의 새 모델이 나온 것이 아니라, NVIDIA DGX Spark(GB10, ARM64, CUDA 13.0) 2대 또는 3대에서 기존 모델을 실행할 때 긴 입력을 처리하는 경로가 빨라진 것이다. 이전에 소개한 spark-ds41f의 vLLM 본류 전환과는 별개 프로젝트다.

## 7,252 tok/s는 답변 생성 속도가 아니다

개발자 자체 측정에서 Spark 3대(TP3)의 32K 입력 프리필은 오프라인 기준 약 5,880에서 **7,250~7,252 tok/s**로 올라 약 23% 빨랐다. HTTP 서빙에서는 같은 길이의 입력이 콜드 6,034, 웜 6,507~6,604 tok/s였다. Spark 2대(TP2)는 32K 프리필이 오프라인에서 4,486~4,548 tok/s, HTTP에서 3,436~3,523 tok/s였다. 프리필은 답변을 만들기 전에 입력을 읽는 속도다. Spark 3대의 오프라인 단건 답변 생성 속도는 별도 측정에서 약 39~40 tok/s였다.

## 배포 전에 볼 것

릴리스는 어텐션에서 같은 데이터를 반복해서 읽는 과정을 줄이고, 일부 통신을 다음 계산과 겹치게 처리했다. 배포팀이라면 같은 입력으로 콜드·웜 캐시의 첫 토큰 지연과 이후 생성 속도를 따로 재는 편이 좋다. 기본 최적화와 이전 버전의 비트 단위 일치를 확인한 폴백은 다른 모드다. 위 수치는 유지관리자의 장비·테스트 조건에 해당하며, Spark 한 대나 다른 GPU의 성능을 보여주지 않는다.

[공식 릴리스 노트와 측정 조건](https://github.com/fly9i/spark-engine/releases/tag/v0.3.22)
