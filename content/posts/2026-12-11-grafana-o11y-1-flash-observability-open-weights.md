---
title: "Grafana O11y-1 Flash 공개: 27B 관측성 모델을 자체 인프라에서 쓰려면"
slug: "grafana-o11y-1-flash-observability-open-weights"
date: 2026-12-11T04:00:00+09:00
draft: false
tags: ["Grafana","관측성","오픈 가중치"]
summary: "Qwen3.8-27B 기반 모델이 관측성 벤치마크 64개 중 52개를 통과했다. 점수는 BF16에 해당한다."
---

Grafana Labs가 대시보드 작성, 쿼리 생성, 장애 조사를 위한 O11y-1 Flash를 공개했다. Qwen3.8-27B를 관측성 작업에 맞춰 미세조정한 모델이다. BF16과 FP8 가중치를 Apache 2.0으로 제공하며, Loki·Grafana·Tempo·Mimir를 쓰는 팀은 모델과 Grafana MCP 서버를 자체 환경에 둘 수 있다.

## 81.3%가 뜻하는 것

Grafana의 o11y-bench 1.1에서 BF16 모델은 세 차례 모두 성공한 작업이 64개 중 52개였다. 비교 기준인 Qwen3.8-27B 결과는 41개였다. 이 차이를 실제 장애 해결률이나 FP8 성능으로 해석하면 안 된다. FP8 체크포인트는 별도 검증을 거쳤지만 같은 벤치마크 전체 결과는 아직 없다.

FP8 파일은 디스크에서 약 30.9GB를 차지한다. 이 숫자는 GPU 최소 메모리 사양이 아니다. 컨텍스트와 동시 요청, 서빙 엔진의 추가 메모리를 계산해야 한다. 운영 환경에서는 먼저 읽기 전용 서비스 계정으로 시작해 제시한 쿼리와 장애 원인 후보를 실제 로그·트레이스로 검증하고, 대시보드 변경 권한은 따로 주는 편이 낫다.

출처: [Grafana 공식 발표](https://grafana.com/blog/introducing-grafana-o11y-1-flash/), [BF16 모델 카드](https://huggingface.co/grafanalabs/o11y-1-flash), [FP8 모델 카드](https://huggingface.co/grafanalabs/o11y-1-flash-fp8).
