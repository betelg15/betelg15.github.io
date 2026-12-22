---
title: "Together GPU Clusters에 SkyPilot 네이티브 지원: 여러 클러스터 작업을 한 곳에서 관리"
summary: "12월 21일 공식 발표에서 Kubernetes 기반 연결, 작업 대기열, 표준과 회수 가능한 GPU의 차이를 확인했다."
date: "2026-12-22 19:00:00 +0900"
slug: "2026-12-22-together-skypilot-gpu-clusters-native"
tags: ["AI", "GPU", "Kubernetes", "Infrastructure"]
---

Together AI와 SkyPilot 팀은 12월 21일 Together GPU Clusters의 네이티브 SkyPilot 지원을 발표했다. 새로운 모델이 아니라 여러 GPU 클러스터에서 작업을 관리하는 인프라 연동 소식이다.

## 확인된 사실

- Together CLI가 클러스터의 Kubernetes 접속 컨텍스트를 구성하면 SkyPilot은 해당 클러스터에서 작업을 예약할 수 있다고 설명한다.
- Together 공식 발표는 H100부터 B300까지의 GPU, 관리형 Kubernetes 또는 Slurm 옵션, 클러스터 간 공통 작업 관리 흐름을 소개한다.
- SkyPilot의 큐 및 우선순위 기능으로 여러 팀의 작업을 관리하고, 이미 준비된 워커를 활용하는 배치 처리 기능도 제공한다고 밝혔다.
- 회수될 수 있는 GPU 용량은 표준 용량 대비 50% 할인이라고 안내한다. 중단 가능성을 받아들이는 대신 비용을 낮추는 옵션이지, 모든 작업의 비용이 절반이라는 의미는 아니다.

## 개발자 관점

여러 클러스터에서 서로 다른 배포 설정을 유지하는 비용을 줄일 수 있다는 점이 의미 있다. 다만 Kubernetes 접속 권한과 데이터 위치, 작업의 우선순위 및 중단 시 결과 보존 기준은 별도로 관리해야 한다. 예를 들어 시간 제약이 있는 사용자 대상 서비스와 재시도 가능한 배치 작업을 동일하게 취급해서는 안 된다.

## 한계

회사 발표의 연결 편의성과 실제 작업 시작 지연은 별개다. 클러스터 확보 가능 여부, 총 비용, 서비스 지연 시간 및 장애 복구는 지역·GPU·서비스 구성에 따라 달라진다. 직접 클러스터를 만들거나 과금되는 작업을 수행하지 않았다.

## 출처

- [Together AI 공식 발표 (2026-12-21)](https://www.together.ai/blog/skypilot-gpu-clusters)
- [Together GPU Clusters 공식 문서](https://docs.together.ai/docs/gpu-clusters-overview)
