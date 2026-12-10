---
title: "TorchTitan의 Muse Spark 학습 실험: Vera Rubin에서 나온 4배의 기준"
slug: "torchtitan-vera-rubin-muse-spark-training-throughput"
date: 2026-12-11T03:20:00+09:00
draft: false
tags: ["PyTorch","TorchTitan","GPU","MoE"]
summary: "초기 GB300 대비 최대 4배다. 같은 랙에서 소프트웨어를 최적화한 효과와 새 랙에서 추가로 얻은 효과를 나눠야 한다."
---

Meta와 NVIDIA가 12월 10일 PyTorch 블로그에 TorchTitan을 이용한 Muse Spark Open 사전학습 모사 실험을 공개했다. Vera Rubin NVL72에서 초기 GB300 NVL72 대비 GPU당 처리량 최대 4배를 보고했다. 실제 모델 학습 전체를 4배 빨리 끝냈다는 공개 결과는 아니다.

## 하드웨어 교체만으로 4배가 아니다

초기 GB300의 MXFP8 실행에서 시작해 TorchTitan을 최적화하자 같은 GB300에서 처리량이 약 2배 늘었다. Vera Rubin에 맞춘 후속 최적화로 약 2배를 추가했다. 실험은 랙 한 대에서 GPU 64개, 32K 시퀀스, 스텝당 약 210만 토큰으로 짧게 안정 구간을 측정했다. BF16의 개선 폭은 약 3배였다. 초기 비교군은 학습된 전문가 라우팅을, 최적화 실행은 강제로 균형을 맞춘 라우팅을 사용했기 때문에 완전히 같은 조건은 아니다.

MoE에서는 계산 속도 외에 토큰을 여러 GPU의 전문가로 보내고 돌려받는 비용이 크다. 이번 조합은 전문가 병렬화, 시퀀스 분산, 통신·연산을 겹치는 커널을 함께 썼다. 장비 비교에서 초기 소프트웨어의 수치를 그대로 기준으로 쓰기보다, 동일한 라우팅 조건과 정밀도에서 품질·처리량·장시간 안정성을 별도로 확인하는 것이 좋다.

출처: [PyTorch 공동 실험 원문](https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan/)
