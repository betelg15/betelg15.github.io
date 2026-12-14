---
title: "NVIDIA SoloSpec: Nemotron Lightning이 초안을 쓰고 스스로 검증한다"
date: 2026-12-14 14:30:00 +0900
tags: ["추론 가속", "NVIDIA", "LLM 서빙"]
summary: "NVIDIA가 Nemotron 3.5 Lightning용 SoloSpec LoRA와 LiteTree 점수 모델을 공개했다. 초안 채택률과 실제 생성 속도는 다른 지표다."
---

NVIDIA가 12월 12일 Nemotron 3.5 Lightning 30B-A3B용 SoloSpec 어댑터를 공개했다. 새 챗 모델이 아니라, 이미 배포된 NVFP4 모델이 생성 속도를 높일 수 있도록 붙이는 구성이다. 공개물에는 초안용 LoRA, 후보를 정렬하는 LiteTree, 두 파일에 맞춘 서빙 설정이 들어 있다. 본체와 토크나이저는 별도다.

## 작은 모델을 하나 더 띄우지 않는 방식

초안 단계에서는 같은 모델에 LoRA를 붙여 다음 토큰 후보를 여러 개 만든다. LiteTree가 검증할 후보를 고르면, 본체는 LoRA를 끈 상태에서 원래 계산으로 후보를 확인한다. 잘못 예측한 지점은 본체가 다시 결정한다. NVIDIA는 동일한 디코딩 설정에서 이 검증 규칙이 본체의 샘플링 분포를 보존한다고 설명한다. 모든 설정에서 매번 똑같은 문장이 나온다는 뜻은 아니다.

## 배포 전에 확인할 지표

공식 예제의 서빙 환경은 Linux arm64 GB200과 vLLM이다. 짧은 입력에서 여러 초안 토큰을 채택한 사례는 작동 확인에 가깝다. 같은 결과가 다른 GPU, 긴 문맥, 여러 사용자가 동시에 호출하는 서비스에서도 나온다고 볼 수 없다. 채택률이 높아도 초안을 만들고 검증하는 비용을 포함한 요청 지연은 별도로 재야 한다.

서비스에 도입한다면 같은 본체와 프롬프트로 SoloSpec을 끈 경우와 켠 경우를 비교해 첫 토큰까지의 시간, 이후 생성 속도, 동시 요청에서 느린 쪽의 지연을 나눠 보는 편이 낫다. 본체와 어댑터는 OpenMDW 1.1 조건이 적용되며, 이 릴리스는 다른 Nemotron 체크포인트나 임의의 LoRA 조합에 대한 호환을 보장하지 않는다.

출처: [NVIDIA 공식 SoloSpec 모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-SoloSpec)
