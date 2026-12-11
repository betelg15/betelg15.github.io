---
title: "Dreamscale, Bagel-Robotics-1의 YAM 적용 발표"
date: 2026-12-11T20:00:00+09:00
summary: "기존 모델을 로봇 데이터에 맞춰 조정하는 호스티드 흐름과 가중치 이동성 제한을 살펴봤습니다."
draft: false
tags: ["로봇","클라우드 추론"]
---

Bagel Labs와 Dreamscale 측이 Bagel-Robotics-1을 YAM 로봇에 맞춰 후속 학습했다고 발표했습니다. 원본 모델 출시가 아니라, 기존 세계-행동 모델을 특정 로봇에 맞춰 호스팅하는 배포 소식입니다.

## 배포 구조

Dreamscale 공식 페이지는 카메라 영상, 로봇 상태, 언어 지시를 받아 다음 장면과 동작을 함께 예측하는 모델이라고 설명합니다. 고객 데이터는 LeRobot 형식으로 받아 전용 배포를 만드는 구조입니다. 실제 장비에서의 처리율과 작업 성공률은 원본의 RoboDojo-Sim 순위를 그대로 쓸 수 없습니다.

## 가중치 이동성

공식 제품 페이지에 따르면 Dreamscale에서 미세조정한 BR1 체크포인트는 서비스 밖으로 내려받을 수 없습니다. 공개 원본 모델의 조건과 호스티드 산출물의 조건은 구분해야 합니다. YAM 배포의 계정별 접근 가능 여부와 실장비 지연은 직접 확인하지 않았습니다.

[Dreamscale 공식 BR1 안내](https://www.dreamscalelabs.com/bagel/) · [Bagel 측 YAM 발표](https://x.com/bidhan/status/2131176077183877630)
