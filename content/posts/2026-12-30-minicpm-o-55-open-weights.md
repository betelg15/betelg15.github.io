---
title: "MiniCPM-o 5.5 모델 가중치 공개: 전이중 음성·영상 에이전트의 로컬 배포 선택지"
summary: "12월 29일 OpenBMB가 API 출시 후 BF16 및 양자화 가중치와 배포 가이드를 공개했다. 공식 파일 목록과 개발팀의 모바일 측정 결과를 구분해 확인했다."
date: "2026-12-30 00:50:00 +0900"
slug: "2026-12-30-minicpm-o-55-open-weights"
tags: ["AI", "MiniCPM", "멀티모달", "음성 에이전트", "로컬 LLM"]
---

OpenBMB는 2026년 12월 23일 MiniCPM-o 5.5 API를 발표한 뒤, 12월 29일에는 모델 가중치와 배포 문서를 공개했다. [공식 저장소의 뉴스](https://github.com/OpenBMB/MiniCPM-o#news) 및 [Hugging Face 모델 파일 목록](https://huggingface.co/openbmb/MiniCPM-o-5_5/tree/main)을 확인했다. 이번 소식은 앞서 발표한 API 자체와는 구분된다.

## 실제 공개 범위

- 35B-A3B MoE 모델의 BF16 가중치 공개. Hugging Face에는 Apache-2.0 라이선스 표시와 약 73.2GB 규모의 저장소, 16개 safetensors 모델 조각이 확인된다.
- 개발팀은 GGUF, AWQ, GPTQ 양자화 모델 링크와 Transformers, vLLM 계열, SGLang-Omni 및 llama.cpp-omni 배포 문서를 함께 제공한다.
- 35B는 전체 파라미터 규모이고 A3B는 활성 파라미터 규모 표기다. 후자가 저장 용량이나 실제 시스템 메모리 요구량과 같은 의미는 아니다.

## 전이중 상호작용의 특징

말이 끝나는 것을 기다린 뒤 답변하는 방식과 달리, 연속된 음성·영상 입력 및 응답에 외부 도구 호출을 함께 처리하는 구조를 개발팀이 설명한다. 이용자의 질문 진행 중에도 작업을 시작하고, 대화가 바뀌면 작업 진행 방향을 조정하는 상호작용이 목표다. 사용자 허가를 받은 음성·영상 입력에 한정해 지원 도구를 연결하는 사용자 인터페이스를 고려할 수 있다.

## 개발팀이 공개한 평가

| 평가 | MiniCPM-o 5.5 | 개발팀이 표기한 비교 대상 |
|---|---:|---|
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0: 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1: 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live: 59.0 |

공식 README의 자체 평가 수치를 옮겼다. 각 행은 서로 다른 시험이므로 숫자를 동일한 척도의 단일 순위로 합치면 안 된다. 개발팀은 M4 iPad에서 로컬 상호작용을 시연하고 최적화 후 메모리 사용량이 42.4GiB에서 7.58GiB로, 프레임 단위 판단의 P95 지연이 2.28초에서 0.88초로 줄었다고 보고한다. 이는 해당 최적화와 측정 조건에 대한 결과이며, BF16 전체 가중치가 8GB 메모리에 항상 올라간다는 뜻은 아니다.

## 개발자가 확인할 점

가중치 공개로 사용자 동의가 있는 로컬 음성 대화와 멀티모달 앱의 시험 선택지가 넓어졌다. 다만 기기마다 실제 호환되는 모델 형식, 메모리, 지속적인 실행 속도는 다를 수 있다. 제품화 전에는 응답 지연뿐 아니라 사용자 발화 중단에 대한 반응, 도구 실행 승인, 취소 및 실패 처리, 카메라·마이크 사용 상태 안내까지 확인하는 것이 중요하다. 공개 파일은 확인했지만 모델 다운로드나 로컬 실행, 독립 성능 재현은 수행하지 않았다.

## 출처

- [OpenBMB 공식 저장소 및 12월 29일 발표](https://github.com/OpenBMB/MiniCPM-o)
- [공식 Hugging Face 모델](https://huggingface.co/openbmb/MiniCPM-o-5_5)
- [가중치 파일 목록](https://huggingface.co/openbmb/MiniCPM-o-5_5/tree/main)
- [OpenBMB X 공지](https://x.com/OpenBMB/status/2137930266375340216)
