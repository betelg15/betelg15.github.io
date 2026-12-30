---
title: "HPE DL394 Gen12: 에이전트 실행을 위한 NVIDIA Vera CPU와 GPU 추론의 분리"
summary: "12월 31일 HPE가 소개한 DL394 Gen12 서버의 12월 QuickSpecs와 공식 제공 일정을 확인했다. CPU 실행 계층과 GPU 추론, 하드웨어와 통합 소프트웨어 제공 시점을 구분한다."
date: "2026-12-31 03:10:00 +0900"
slug: "2026-12-31-hpe-dl394-gen12-vera-cpu-agent-execution"
tags: ["AI", "HPE", "NVIDIA", "Vera", "Infrastructure", "Agent"]
---

12월 31일 01:34(KST), [HPE AI 공식 X](https://x.com/HPE_AI/status/2138312657631330607)는 ProLiant Compute DL394 Gen12 서버의 내부 구성과 관리 기능을 소개했다. 새 발표 영상은 5월에 처음 공개된 서버의 연말 소개이며, 새로운 CPU 발표와는 구분해야 한다. [12월 7일 갱신된 QuickSpecs](https://www.hpe.com/us/en/collaterals/collateral.a50014670enw.html)와 [12월 공식 보도자료](https://www.hpe.com/us/en/newsroom/press-release/2026/12/hpe-advances-agentic-ai-with-nvidia-to-give-enterprises-control-over-ai-agents-data-and-token-costs.html)를 대조했다.

## CPU 중심의 AI 실행 계층

DL394 Gen12는 NVIDIA Vera CPU를 중심으로 한 2U 서버다. 공식 사양에는 CPU당 88개 Arm 기반 Olympus 코어, 2개 CPU 구성, 최대 3TB 메모리와 시스템 메모리 대역폭 1.2TB/s가 제시돼 있다. 모델 추론 가속뿐 아니라 에이전트가 요청한 데이터 조회, 문서 처리, 일반 업무 도구와 코드 실행을 맡는 CPU 작업층을 고려한 설계다.

CPU는 시스템 메모리와 일반 소프트웨어 실행에 적합하고, GPU는 대규모 모델의 행렬 연산과 토큰 생성에 특화된 경우가 많다. CPU 작업을 별도 계층에서 처리하면 GPU가 모델 추론에 집중할 수 있다는 것이 HPE의 제안이다. 모든 에이전트 시스템에서 두 계층을 반드시 다른 장비에 둬야 한다는 뜻은 아니다.

## 서버 제공과 제품 통합의 차이

12월 보도자료에 따르면 DL394 Gen12 하드웨어는 2026년 4분기 제공 예정이며 CPU 전용 구성과 Vera CPU 및 RTX PRO 6000 Blackwell Server Edition GPU를 결합한 구성을 안내한다. 실제 고객 출하 건수나 한국 판매 가격을 이번 확인에서 검증하지는 못했다. DL394를 HPE Private Cloud AI의 전용 CPU 실행 계층으로 통합하는 업데이트는 2027년 2분기 제공 예정으로 별도 명시돼 있다.

[NVIDIA의 Vera RTX PRO Server 공식 발표](https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer/)가 제시한 최대 200배라는 수치는 특정 CUDA-X 가속 애플리케이션을 x86 CPU 전용 시스템과 비교한 공급자 주장이다. DL394의 CPU 성능이 200배라는 의미가 아니며 일반적인 챗봇, 문서 검색 또는 전사 에이전트의 종합 응답 시간에 적용해서는 안 된다.

## 기업 도입 시 측정할 것

이미 GPU 기반 모델 추론을 운영한다면 우선 CPU 도구 실행 대기 시간, GPU 사용률, 메모리 대역폭, 분석 작업의 완료 시간과 승인된 업무당 비용을 측정할 필요가 있다. 예를 들어 문서 검색·정리·검증과 같은 일반 업무 흐름에서 모델 추론 시간과 비모델 작업 시간이 어느 쪽에 더 많이 쓰이는지 관찰한 뒤 분리 구성을 판단할 수 있다. 권한 통제, 기록, 데이터 접근 경계를 유지하는 것도 필수다.

이번 분석은 공개 사양과 공급 일정 확인이며, 실제 서버 성능·전력·가격 비교 실험은 수행하지 않았다.
