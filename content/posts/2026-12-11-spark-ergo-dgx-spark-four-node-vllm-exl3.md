---
title: "spark-ergo: DGX Spark 4대로 Amazon Ergo 1.1T를 서빙하는 공개 스택"
slug: spark-ergo-dgx-spark-four-node-vllm-exl3
date: 2026-12-11T08:00:00+09:00
draft: false
tags: ["vLLM","DGX Spark","Inference"]
summary: "EXL3 가중치와 4노드 RoCE를 조합한 실측 사례. 입력 처리, 단일 응답 생성, 동시 처리량을 구분했다."
---

[spark-ergo](https://github.com/mjjjjaazing/spark-ergo)는 Amazon Ergo 1.1T MoE를 DGX Spark 4대에서 서비스하는 커뮤니티 스택이다. 새 모델이나 학습 공개가 아니라, EXL3 양자화 가중치를 네 노드에 나누고 vLLM의 OpenAI 호환 API로 제공하는 구현이다. 모델은 전체 1.1T 파라미터, 토큰당 활성 55B로 문서화돼 있다.

## 벤치마크 읽는 법

저장소는 2.50 bpw EXL3, TP4, DSpark 추측 디코딩을 묶은 구성에서 100K 입력의 **캐시 없는 처리**를 약 54~55초로 보고했다. **단일 요청 출력 생성**은 샘플별 44.9~48.5토큰/초, **동시 요청 8개 합산**은 116.6~126.4토큰/초다. 합산 수치를 한 채팅의 체감 속도로 읽으면 안 된다. 긴 입력을 재사용하는 워크로드는 캐시 적중 여부와 첫 토큰까지의 시간을 별도로 기록하는 것이 유용하다.

## 재현 조건

공식 저장소의 재현 범위는 노드당 128GB 통합 메모리인 GB10 4대와 스위치 없는 200GbE RoCE 링이다. 단일 노드나 비-SM121 GPU는 지원 대상이 아니다. 문서의 EXL3 체크포인트는 약 363GiB이며 노드별 조각은 약 90.8GiB다. 저장소 코드는 Apache 2.0이지만 모델과 양자화 파일은 각각의 배포 조건을 별도로 확인해야 한다. 수치는 프로젝트 작성자의 구성별 실측이며 일반 장비의 성능 보장은 아니다.
