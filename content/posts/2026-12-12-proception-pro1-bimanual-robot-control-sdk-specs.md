---
title: "Proception 1 상세 사양, 1kHz 실시간 제어와 외부 정책 추론을 분리"
date: 2026-12-12T03:50:00+09:00
tags: ["로보틱스","양팔 조작","Proception"]
summary: "고정형 양팔 연구 로봇의 도달거리·제어 주기와 Probot SDK 지원 환경이 공개됐다."
draft: false
---

Proception이 고정형 양팔 연구 로봇 Proception 1의 상세 제원을 공개했다. 제품표 기준 전체 자유도는 59개, 팔 하나의 도달거리는 804mm이며, 완전히 뻗은 상태의 정격 하중은 팔당 5kg이다. 손 전체의 촉각 피부, 양쪽 손목 카메라, 머리의 RealSense D555 깊이 카메라를 조합한다.

## 외부 컴퓨터가 맡는 일

팔·허리·목의 1kHz EtherCAT 루프는 내장 Jetson Orin이 담당한다. 손 내부 관절 제어와 사용자 명령 인터페이스는 각각 100Hz로 표기돼 있으며 학습 정책의 추론은 외부 컴퓨터에서 실행된다. 즉 정책을 1kHz로 외부에서 보내는 구조가 아니다. 현장에서는 카메라와 촉각의 타임스탬프, 네트워크 지연, 연결이 끊겼을 때의 동작을 별도로 확인해야 한다.

Probot SDK 2.1.1은 Linux·macOS의 Python, C++, Rust를, GUI 2.0.5는 Apple Silicon Mac과 Linux x86-64를 지원한다고 명시한다. 데모 수집 경로로 ProGlove, 원격 조작, 시뮬레이션을 제시한다. 현재 제원은 변경될 수 있는 제조사 사양이며 제품 페이지에는 대기 등록이 남아 있다. 가격과 한국 납기는 확인되지 않았다.

- [Proception 1 공식 상세 사양](https://www.proception.ai/product/pro/gen1)
- [개발팀 상세 사양 공개 안내](https://x.com/JayLiStanford/status/2131434228995023025)
