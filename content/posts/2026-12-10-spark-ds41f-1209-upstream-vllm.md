---
title: "spark-ds41f 1209, DeepSeek V4.1 Flash 배포를 vLLM 본류로 옮겼다"
date: 2026-12-10T11:00:16+09:00
slug: spark-ds41f-1209-upstream-vllm
tags: ["DeepSeek","DGX Spark","vLLM"]
draft: false
---

DGX Spark에서 DeepSeek V4.1 Flash 원본 가중치를 실행하는 커뮤니티 프로젝트 spark-ds41f가 12월 9일에 1209 버전을 공개했다. 새 DeepSeek 모델이 나온 것이 아니라, 같은 체크포인트를 구동하는 추론 소프트웨어와 배포 구성이 바뀐 것이다.

## 별도 vLLM 포크 대신 본류에 패치 19개

[개발자의 릴리스 노트](https://github.com/christopherowen/spark-ds41f/blob/main/experiments/2026-10-26-spark-ds41f-candidate/release-notes.md#spark-ds41f-1209-release-notes)에 따르면 기존 742개 패치가 쌓인 통합 브랜치 대신 vLLM 본류에 연결용 패치 19개를 적용하고, Spark 전용 런타임은 별도 패키지로 분리했다. 19개는 vLLM 본류에 적용하는 패치 수다. TileLang 등 다른 구성 요소에도 별도 패치가 있다.

## 장비 구성에 따라 효과가 다르다

[피드에 올라온 개발자 발표 인용](https://x.com/ivanfioravanti/status/2130831853347037640)에서는 이전 버전 대비 한 대에서 초당 11.3→18.4토큰, 두 대에서 31.4→41.1토큰을 보고했다. 릴리스 노트의 네 대 링 구성에서는 단일 스트림 디코드가 약 0.7% 좋아졌고, 동시 요청 8개에서는 차이가 거의 없었다. 같은 네 대 구성의 결정성 시험에서는 이전 버전과 출력 토큰 차이가 없었다. 모두 프로젝트 팀의 측정이며 모델 점수 개선이나 다른 DGX Spark 구성에서의 속도 보장은 아니다.
