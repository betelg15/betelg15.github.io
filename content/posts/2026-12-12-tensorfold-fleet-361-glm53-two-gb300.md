---
title: "TensorFold Fleet 3.6.1: GB300 두 장에서 GLM-5.3 추론 측정"
date: 2026-12-12T02:10:00+09:00
tags: ["TensorFold","NVIDIA","Inference"]
summary: "MTP 사용 여부와 요청 종류에 따라 다른 처리량을 비교한 개발팀 자체 벤치마크."
draft: false
---

RonanLabs가 **TensorFold Fleet 3.6.1**의 GLM-5.3-NVFP4 평가 기록을 공개했다. 전체 모델을 GB300 두 장에 텐서 병렬로 배치했으며, 가중치 용량은 GPU당 약 215.1GiB였다. 이는 KV 캐시와 런타임 여유를 빼고 적은 수치다.

개발팀 표에서 단일 요청의 MTP 디코딩은 수학 143.9, 채팅 108.1, 코드 105.6토큰/초였다. 초안 없이 실행하면 해당 세 항목은 약 56토큰/초였다. MTP와 초안 없는 출력은 평가 프롬프트 5건의 해시가 일치했다. 전체 입력에서 동일성을 보장하는 결과는 아니다.

이 결과는 공식 모델 일반 성능이 아니라 특정 하드웨어·양자화·런타임 설정에 대한 자체 측정이다. 운영 판단에는 배치 처리량과 단일 요청 지연을 따로 확인해야 한다.

- [TensorFold 측정표와 구성](https://github.com/RonanLabsAI/TensorFold/blob/ronanlabs/gb300-fleet-v3/docs/receipts/gb300-models/glm-5.3-and-flashnext.md)
