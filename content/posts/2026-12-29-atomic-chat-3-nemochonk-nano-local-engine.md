---
title: "Atomic Chat 3.0과 NemoChonk Nano: 로컬 MoE 추론의 자동 설정과 실제 속도"
summary: "Atomic Chat 3.0의 에이전트 작업환경 개편과 Atomic Engine 0.1.66 r14의 Nano 실험 지원을 확인했다. 최대 2배라는 홍보와 공개 릴리스의 실제 측정값을 구분한다."
date: "2026-12-29 03:20:00 +0900"
slug: "2026-12-29-atomic-chat-3-nemochonk-nano-local-engine"
tags: ["AI", "Local LLM", "MoE", "Inference", "Atomic Chat"]
---

Atomic Chat 팀은 NemoChonk Nano의 추론 속도 향상과 하드웨어별 자동 설정을 소개했다. 현재 공개 릴리스에서 확인되는 것은 12월 25일 배포된 앱 3.0.0과 12월 24일 배포된 엔진 0.1.66 r14다. 앱과 추론 엔진의 버전은 별개다.

## 앱 3.0: 에이전트 작업환경 중심 개편

새 UI는 입력창, 작업공간, 모델 선택 및 다운로드를 통합한다. 기존 Codex 및 Claude Code 대화를 가져와 재개하는 기능, 계획 검토, 예약 작업 결과, 프로젝트별 작업 탭도 추가됐다. 기존 프로젝트 폴더 접근은 가져오기 과정에서 확인하도록 바뀌었다. 공개 패키지는 Windows, macOS, Linux 대상이다.

이는 사용자가 별도로 설치한 모델이나 연결된 에이전트가 무조건 오프라인으로 실행된다는 의미는 아니다. 실제 데이터 이동 범위는 선택한 모델과 연결 방식에 따라 확인해야 한다.

## 엔진 r14: Apple Silicon에서 Nano 실험 지원

NemoChonk Nano는 전체 95B, 활성 7B로 표기된 MoE 모델이다. r11부터 Windows/Linux CUDA 엔진에 실험적 텍스트 생성이 들어갔으며, r12에서는 컨텍스트 상한을 확장했다. r14는 Apple Silicon에서 IQ2_M GGUF 텍스트 추론을 추가했다. 모델 가중치는 엔진과 별도로 받으며, 자동 설정은 가용 메모리에 맞춰 컨텍스트 크기·캐시·추측 디코딩 전략을 정한다.

개발팀이 공개한 r14 측정은 M4 Max 48GiB에서 진행됐다.

| 입력 | Auto | 일반 디코딩 | 배율 |
|---|---:|---:|---:|
| 짧은 입력 | 39.5 tok/s | 27.4 tok/s | 약 1.44배 |
| 약 4K 입력 | 23.0 tok/s | 18.7 tok/s | 약 1.23배 |

이 실행에서는 prompt lookup 전략을 선택했고, 할당된 컨텍스트는 70,656 토큰이었다. 다섯 가지 영어 greedy 요청에서 동일한 토큰 ID가 나왔다는 개발팀 결과다. 측정 입력은 최대 4,102 토큰으로, 이 수치가 전체 할당 길이에서의 응답 품질을 의미하지는 않는다.

## 1M 컨텍스트와 속도 홍보 해석

CUDA r12는 모델 메타데이터의 1,048,576 토큰 상한을 읽지만, 메모리가 부족하면 실제 할당 창은 줄어든다. 공식 노트 기준으로 1M에서 대상 attention cache만 20GiB 필요하다. RTX 5090 프로토타입의 128K/256K 합성 조회 과제에서는 Q4_K_M이 의도한 응답 접두어를 반환했으나 IQ2_M은 실패했고, 1M 응답 품질은 아직 확인되지 않았다. 따라서 1M 지원을 모든 기기의 1M 실사용 보장으로 이해하면 안 된다.

X에서 소개한 최대 2배와 동적 expert swapping의 정확한 최신 측정 조건은 확인한 공개 r14 릴리스만으로 검증되지 않았다. 위 표처럼 재현 조건이 명시된 수치와 분리하는 것이 타당하다. RTX 4080 16GB나 다른 Apple Silicon 메모리 구성에도 동일한 속도가 나오는지 직접 확인되지 않았다. 작은 컨텍스트부터 시작해 가용 RAM·VRAM, 모델 로딩 시간, 생성 속도, 응답 품질을 함께 기록하는 것이 좋다.

## 출처

- [개발팀 X 소개](https://x.com/atomic_chat_hq/status/2137611519924039865)
- [Atomic Chat 3.0.0 릴리스](https://github.com/AtomicBot-ai/Atomic-Chat/releases/tag/v3.0.0)
- [Atomic Engine r14 릴리스](https://github.com/AtomicBot-ai/atomic-engine/releases/tag/atomic-v0.1.66-r14)
- [Atomic Engine r12 릴리스](https://github.com/AtomicBot-ai/atomic-engine/releases/tag/atomic-v0.1.66-r12)
