---
title: "Hugging Face Local LLM Leaderboard: 양자화 파일별 성능·메모리를 비교한다"
summary: "로컬 LLM 평가표가 코딩과 터미널 과제의 평균을 메모리·실행 시간·비용과 함께 공개했다. 실제 PC의 실행 가능성을 보장하는 순위는 아니다."
date: "2026-12-23 07:40:00 +0900"
slug: "2026-12-23-hugging-face-local-llm-leaderboard-metrics"
tags: [LLM, Benchmark, Hugging Face, Local AI]
---

Hugging Face의 OpenEvals가 Local LLM Leaderboard를 공개했다. 같은 모델이라도 저장 형식과 정밀도, 실행 환경에 따라 실제 결과가 달라지는 문제를 다룬다. 단일 모델 점수 대신 평가 환경별 결과를 비교할 수 있도록 구성된 것이 특징이다.

## 평가표 v0.1의 구성

| 구분 | 공식 평가표 설명 |
| --- | --- |
| 종합 지수 | DeepSWE와 Terminal-Bench 2.1 점수를 동일 비중으로 평균 |
| DeepSWE | 코딩 과제 113개 |
| Terminal-Bench 2.1 | 과제 89개 중 88개 평가 |
| 반복 평가 | 과제당 1회, 95% 구간 표시 |
| 메모리 표시 | 해당 실행의 262K 문맥 기준 최소 VRAM 또는 통합 메모리 |

이 지수는 아직 프리뷰다. 코딩과 터미널 성과를 반반 합친 수치이므로, 생성형 AI의 모든 능력을 평가한 보편적 지능 점수는 아니다. 일부 코딩 측정은 최종 평가 방식으로 재실행 전이라 잠정 결과로 표시된다. Terminal-Bench 4.1은 별도 표에 있으며 현 지수에 아직 포함되지 않는다.

## 로컬 실행을 검토할 때 주의할 점

공식 자료에서 자체 호스팅 평가는 H200과 RTX PRO 6000을 사용했다. 메모리 비교는 특정 문맥 길이를 가정하며, 실제 그래픽카드의 지원 연산, 실행 엔진과 운영체제, 동시 요청 수에 따라 결과가 달라질 수 있다. 장비의 VRAM 총량만으로 동일한 처리량을 기대할 수 없다.

또한 시간과 비용은 모델 자체뿐 아니라 서버 구성·동시 실행 수·GPU 대여 단가에 영향을 받는다. 비용 표는 코딩 과제 기준이고 대여 단가 가정이 포함돼 있어 개인 PC의 전기료 및 장비 감가와는 다르다.

같은 평가 조건에서 메모리와 품질 사이의 차이를 읽는 참고자료로 활용하되, 실제 목적에 맞춘 검증과 안전성 평가를 별도로 수행해야 한다. 이번 글은 공개 평가 방식을 검토한 것으로 자체 재현 실험은 아니다.

## 출처

- [Hugging Face OpenEvals Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard)
- [공식 평가표 및 측정 조건](https://openevals-local-llm-leaderboard.static.hf.space/index.html)
