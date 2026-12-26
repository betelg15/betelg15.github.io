---
title: "HPE AMD Helios AI Rack: GPU 72개와 랙 단위 성능의 의미"
date: "2026-12-27 06:40:00 +0900"
slug: 2026-12-27-hpe-amd-helios-ai-rack-specs
summary: "HPE의 연말 소개를 12월 2일 발표와 7일 사양서로 확인했다. 31TB HBM4·2.9 EFLOPS는 랙 단위 이론 사양이며 네트워크 AIOps는 2027년 1분기 예정이다."
tags: [AI, HPE, AMD, GPU, Infrastructure]
---

## 무엇을 확인했나

HPE AI 공식 X 계정이 연말에 AMD Helios AI Rack의 내부 구성과 사양을 다시 소개했다. 실제 신규 발표일은 12월 2일이며, HPE QuickSpecs 첫 버전은 12월 7일이다. 따라서 12월 26일 게시물을 새 GPU 출시로 보기는 어렵다. 이번 글은 랙 단위 시스템에서 확인할 수 있는 사양을 정리한다.

## 랙과 개별 GPU의 차이

| 항목 | HPE 공개 사양 |
| --- | --- |
| 가속기 | AMD Instinct MI455X 72개 |
| 호스트 CPU | AMD EPYC Venice SP7 18개 |
| 메모리 | GPU당 최대 432GB HBM4, 랙 전체 약 31TB |
| 이론 대역폭 | GPU당 최대 23TB/s, 랙 합계 약 1.7PB/s |
| FP4 연산 | 랙 기준 최대 2.9 EFLOPS |
| 전력·냉각 | DC 버스바 245kW, AC 입력 256kW 사양, 직접 액체 냉각 |

18개의 컴퓨트 트레이에 각 CPU 하나와 GPU 네 개를 배치한다. HPE의 스케일업 이더넷 스위치는 랙 내부 가속기 사이 통신을 맡고, 별도의 스케일아웃 네트워크는 외부 랙과 저장장치를 연결한다. 위 수치는 제조사가 제시한 최고 사양으로, 특정 LLM의 실측 출력 토큰 속도나 전력당 처리량은 아니다.

## 제공 시점도 구분해야 한다

12월 2일 발표에서 검증된 Helios 네트워크 설계는 이미 제공된다고 밝혔지만, 네트워크 상태를 감시하고 문제를 분석하는 AIOps는 2027년 1분기 예정이다. 에이전트 실행과 토큰 라우팅 등을 별도로 처리하는 CPU 기반 Helion Rack은 2027년 2분기 예정으로, Helios와 다른 제품이다. 첫 고객 설치 규모나 한국 공급 가격은 이번 자료만으로 확인할 수 없다.

## 개발·운영 관점

대규모 모델을 운영할 때는 가속기의 연산량 외에 모델 배치 방식, 네트워크 병목, GPU 메모리 활용률과 시설의 전력·냉각 능력을 함께 검토해야 한다. 실제 서비스 용량 비교는 동일한 모델과 정밀도, 컨텍스트 길이, 동시 요청 수에서 출력 토큰 처리량, 지연 시간, 전력 사용량을 측정해야 의미가 있다. 랙 사양표만으로 단일 GPU 성능이나 다른 제조사의 시스템 대비 서비스 가격을 추정하지 않는 것이 좋다.

## 출처

- [HPE AI 공식 X 소개](https://x.com/HPE_AI/status/2136922499140980899)
- [HPE·AMD 공식 발표, 2026-12-02](https://www.hpe.com/us/en/newsroom/press-release/2026/12/hpe-and-amd-accelerate-open-at-scale-ai-infrastructure-solutions.html)
- [AMD Helios AI Rack by HPE QuickSpecs](https://www.hpe.com/us/en/collaterals/collateral.a50014674enw.html)
