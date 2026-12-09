---
title: "Project Maya 1.2.8: Qwen4 양자화 추론의 출력 경로 개선"
date: 2026-12-09T14:02:56+09:00
slug: project-maya-128-qwen4-wide-quant-decode
tags: ["Project Maya","Qwen4","로컬 LLM"]
draft: false
---

로컬 추론 엔진 [Project Maya 1.2.8](https://github.com/mw00/project-maya/releases/tag/v1.2.8)이 Qwen4-35B-A3B의 일부 양자화 형식에서 출력 토큰 생성 경로를 개선했습니다. NVIDIA CUDA와 AMD HIP에서 적용되는 변경이며, Qwen4 자체가 새로 나온 것은 아닙니다.

## 공식 비교는 직전 Maya 버전 기준

개발팀은 UD-IQ4_XS, 32K 문맥, 8비트 KV 캐시로 같은 장비에서 1.2.7과 비교했습니다. Tesla V100 32GB의 출력 생성 속도는 추측 생성 없이 25.5%, MTP 사용 시 35.3% 빨랐습니다. Radeon 8065S에서는 각각 4.7%, 6.8%였습니다. 수치는 입력 프롬프트를 읽는 속도나 다른 양자화 설정의 성능을 나타내지 않습니다. 소셜 게시물의 RTX 3090 Q4_K_M 사용감 역시 이 실측 표와는 별개입니다.

Volta와 Turing에서는 긴 답변에서 MTP 사용 여부에 따라 최우선 토큰 선택 결과가 달라지던 문제도 수정했습니다. 개발팀은 수정 후 두 경로의 최우선 토큰 출력이 같았다고 보고했습니다. 업그레이드 효과를 판단하려면 자신의 GPU에서 동일한 모델 파일, 문맥 크기, KV 캐시 설정으로 출력 속도와 메모리를 함께 비교하는 편이 좋습니다.
