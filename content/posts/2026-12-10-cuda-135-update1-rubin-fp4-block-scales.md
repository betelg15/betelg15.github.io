---
title: "CUDA 13.5 Update 1: Rubin용 cuBLASLt에 FP4 블록 스케일 지원 추가"
date: 2026-12-10T04:20:21+09:00
slug: cuda-135-update1-rubin-fp4-block-scales
tags: [NVIDIA, CUDA, Rubin, FP4]
draft: false
---

NVIDIA의 [CUDA 13.5 Update 1 릴리스 노트](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/#cublas-release-13-5-update-1)에 따르면, cuBLASLt가 Rubin GPU에서 FP4 행렬 곱셈에 쓸 수 있는 블록 스케일 형식 두 가지를 추가했다. 12월의 CUDA 13.5 소개는 11월에 발표한 [Vera Rubin 정식 지원](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)도 다루지만, 그 정식 지원 자체가 이번 패치에서 처음 추가된 것은 아니다. [공식 아카이브](https://developer.nvidia.com/cuda-toolkit-archive)는 13.5.0을 11월, 13.5.1을 12월로 구분한다.

## FP4 값 묶음마다 스케일을 지정

FP4는 개별 숫자에 쓸 수 있는 비트가 적기 때문에, 여러 값을 한 묶음으로 보고 스케일을 적용해 표현 범위를 조정할 수 있다. 릴리스 노트는 32개 단위에 UE8M0 스케일을 쓰는 MXFP4 모드와, 16개 단위에 UE5M3 스케일을 쓰는 모드를 명시한다. 둘은 숫자 묶음의 크기와 스케일 데이터 형식이 다르다.

이 지원은 Rubin의 cuBLASLt 연산 경로에 관한 것이다. Toolkit만 교체하면 모든 FP4 모델이 자동으로 새 경로를 쓰거나 다른 GPU에서도 같은 이득을 얻는다는 뜻은 아니다. 추론 엔진이 체크포인트의 스케일 형식에 맞는 모드를 사용하는지 확인한 뒤, 실제 모델과 배치에서 속도와 출력 정확도를 따로 비교해야 한다.
