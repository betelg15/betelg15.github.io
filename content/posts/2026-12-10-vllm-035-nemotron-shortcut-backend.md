---
title: "vLLM 0.35.0에 Nemotron Shortcut 구현 추가, 모델 공개와는 별개"
date: 2026-12-10T00:50:00+09:00
slug: vllm-035-nemotron-shortcut-backend
tags: ["vLLM", "Nemotron", "모델 서빙"]
draft: false
---

vLLM 0.35.0 릴리스에 NVIDIA Nemotron Shortcut 계열을 읽고 실행하기 위한 구현이 들어갔다. 릴리스 노트와 병합된 변경 내역에서 텍스트, 이미지·영상 입력과 여러 다음 토큰을 미리 예측하는 MTP 지원을 확인할 수 있다. 이는 서빙 엔진에 실행 코드가 들어갔다는 소식이지, Nemotron 4 Super의 모델 가중치가 공개됐다는 소식은 아니다. NVIDIA는 12월 1일 발표에서 4 Super의 제공 시점을 2027년 초로 예고했다.

## Shortcut MoE가 줄이려는 대기

vLLM 변경 내역을 보면 라우팅되는 전문가가 블록 입력을 바로 읽어, 토큰 정보를 섞는 연산이 끝나기 전에도 전문가에게 보낼 데이터를 준비할 수 있다. 여러 장치 사이의 통신 일부와 계산을 겹치게 하려는 구조다. 이것만으로 모든 행렬 곱셈이 동시에 실행된다거나, 기존 다른 모델과 구조가 완전히 같다고 볼 수는 없다.

변경 내역의 검증 환경은 GB300 GPU 4장이다. 지원 목록에 올랐다는 사실과 실제 배포 환경에서 얻을 속도는 별개다. 사용할 체크포인트가 나온 뒤 정확한 하드웨어, 정밀도, 입력 길이와 동시 요청 수를 맞춰 처리량과 첫 토큰 대기 시간을 따로 확인해야 한다.

- [vLLM 0.35.0 릴리스](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
- [Nemotron Shortcut 구현 변경 내역](https://github.com/vllm-project/vllm/pull/68198)
- [NVIDIA의 Nemotron 4 Super 제공 일정 발표](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Open-Models-Advance-Frontier-for-Enterprises-and-Industries/)
