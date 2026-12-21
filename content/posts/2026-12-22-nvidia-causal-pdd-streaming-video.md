---
title: "NVIDIA Causal PDD: GB300 한 장에서 16 FPS로 영상을 이어 만든 조건"
date: "2026-12-22 04:40:00 +0900"
slug: "2026-12-22-nvidia-causal-pdd-streaming-video"
tags: ["AI", "NVIDIA", "영상 생성", "논문"]
summary: "두 교사 모델의 역할과 GB300 1장·청크당 4회라는 스트리밍 영상 데모 조건을 구분했다."
---

NVIDIA와 공동 연구진은 영상을 한꺼번에 만드는 대신 작은 구간(청크)을 차례로 생성하는 **Causal Parallel Decoding Distillation**을 공개했다. [연구 데모](https://research.nvidia.com/labs/genair/causal-pdd/)에서 카메라 제어 영상을 GB300 GPU 한 장으로 초당 16프레임 생성했다. 이 데모는 청크당 네 번의 노이즈 제거와 압축된 KV 캐시를 사용했다.

## 두 교사 모델이 하는 일

학생 모델은 이전 청크의 정보를 참고해 다음 청크를 만든다. 첫 번째 교사 모델은 전체 과거를 보고 청크가 이전 장면과 자연스럽게 이어지도록 지도한다. 두 번째 교사 모델은 약 5초짜리 구간 안을 양방향으로 보면서 그 구간의 모양과 움직임이 자연스럽도록 학습 신호를 준다. 두 교사는 학습 때 쓰며 생성 시 두 모델을 함께 돌리는 구성은 아니다. 학습도 긴 영상 전체를 한 번에 처리하지 않고, 연속된 구간 사이에 기록을 이어 붙이는 방식이다. [논문](https://arxiv.org/abs/2612.27215)에 두 학습 신호와 캐시 구조가 설명돼 있다.

## 수치를 어떻게 읽어야 하나

16 FPS는 특정 데모의 생성 처리량이지 첫 화면이 뜨는 시간은 아니다. 카메라 입력이 화면에 반영되기까지의 지연, 다른 GPU에서의 속도, 영상 길이가 늘어날 때의 일관성은 별도로 봐야 한다. 실시간 제작 도구에 도입한다면 평균 FPS 외에 첫 화면까지 걸린 시간과 카메라 입력 후 반응 시간을 같은 조건으로 비교하는 편이 낫다.

## 출처

- [NVIDIA 연구 프로젝트와 데모](https://research.nvidia.com/labs/genair/causal-pdd/)
- [Causal Parallel Decoding Distillation 논문](https://arxiv.org/abs/2612.27215)
