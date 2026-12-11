---
title: "NVIDIA Halos SAFE, 같은 도로 장면에 위험 상황을 더해 자율주행 정책 비교"
date: 2026-12-11T13:30:00+09:00
draft: false
tags: ["robotics", "simulation", "NVIDIA"]
summary: "AlpaSim에서 원본과 위험 변형을 비교하고, 위험 행동 분류와 통계 추정을 별도로 검증하는 워크플로입니다."
---

NVIDIA는 12월 10일 Halos SAFE의 세 가지 안전 평가 구성요소를 연결하는 공개 튜토리얼을 게시했습니다. 프레임워크 자체의 첫 발표가 아니라, 실제 블랙박스 영상에서 가져온 위험 상호작용을 시뮬레이션에 옮겨 정책을 비교하는 절차가 구체화된 것이 이번 소식입니다.

## 같은 정책, 두 장면

Scenario Transfer는 실제 영상의 위험 상호작용을 NuRec으로 재구성한 평상시 도로 장면에 옮깁니다. 튜토리얼은 미리 생성된 변형을 제공하고, AlpaSim은 정책이 낸 행동을 다음 관측에 반영합니다. 기록 영상을 그대로 재생하는 평가와 달리 정책마다 다른 결과가 나올 수 있습니다. 예시 정책은 Alpamayo 2 Edge이며, 같은 조건에서 Qwen-Drive를 비교 정책으로 사용할 수 있습니다.

Safety Reasoner는 충돌 수치만으로 놓칠 수 있는 행동을 찾아 사람이 검토할 사례를 추립니다. Data Science 구성요소는 신규 정책의 제한된 측정값과 기존 정책·지역·시뮬레이션 데이터를 조합해 불확실성을 추정합니다. 개발팀이라면 원본과 변형에 동일한 지표를 적용하고, 시뮬레이션 로그와 사람 검토 결과를 따로 남기는 편이 좋습니다.

## 적용 한계

예제는 NVIDIA GPU 환경과 일부 Hugging Face 자산 접근을 전제로 합니다. 합성 장면의 결과가 실제 사고율이나 인증을 의미하지 않으며, 공개 코드·데이터·가중치의 이용 조건도 각각 확인해야 합니다. CrashTransfer 논문은 12월 2일 제출됐고, 12월 10일에 새로 나온 것은 NVIDIA의 통합 튜토리얼입니다.

- [NVIDIA 기술 블로그](https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/)
- [Halos SAFE 코드](https://github.com/NVIDIA/halos-safe)
- [CrashTransfer 논문](https://arxiv.org/abs/2612.03058)
