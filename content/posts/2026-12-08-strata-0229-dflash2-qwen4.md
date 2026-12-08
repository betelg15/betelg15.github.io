---
title: "Strata 0.2.29: Qwen4 로컬 추론에 DFlash2 선택지 추가"
date: 2026-12-08T17:30:00+09:00
slug: "strata-0229-dflash2-qwen4"
tags: ["Strata", "Qwen", "로컬 AI", "추론"]
summary: "Strata가 Qwen4-35B-A3B의 새 MTP 파일을 반영하고, NVIDIA 환경에서 DFlash2를 선택할 수 있게 했습니다."
---

로컬 추론 도구 **Strata 0.2.29**가 Qwen4-35B-A3B의 12월 7일자 MTP 파일을 반영했다. 이번 소식은 Qwen의 새 모델 출시가 아니라, 기존 모델을 PC에서 실행하는 도구가 새 초안 파일과 별도 추론 방식을 지원한다는 것이다.

## 기본은 MTP, DFlash2는 선택

MTP와 DFlash2는 모델이 답의 다음 토큰을 한 번에 하나씩만 생성하는 대신, 여러 토큰을 미리 제안하고 본 모델에서 검증해 출력을 빠르게 하려는 방식이다. Strata에서는 MTP가 기본이고, DFlash2는 사용자가 직접 선택한다. 이번 릴리스의 DFlash2 지원은 Windows·Linux의 NVIDIA RTX 20 시리즈 이상이다. 선택 시 약 0.8 GB의 초안 모델을 내려받는다. 앱에서는 기존에 터미널에서 쓰던 GSQ-RCO 양자화도 선택할 수 있다. 공식 표에 표시된 파일 크기는 IQ2_S 13.4 GB, IQ3_XXS 15.5 GB, IQ3_S 16.6 GB다. **파일 크기는 실제 GPU 메모리 요구량과 같지 않다.**

## 초당 토큰 수는 비교 기준을 봐야 한다

개발팀 공개 표에서 RTX 5090 데스크톱과 GSQ-RCO IQ2_S의 답변 생성 속도는 **417 → 520 토큰/초**였다. 다만 이 비교의 기준은 업데이트 전 0.1.76 MTP다. 같은 릴리스 노트에 실린 새 MTP 대비 별도 시험에서는 RTX 5090 **노트북**이 **418 → 454 토큰/초**를 기록했다. GPU도 다르고 시험 구성도 달라 두 수치는 같은 실험으로 비교할 수 없다. 릴리스 노트는 일부 Compact·Balanced·Ultra 구성의 자유 대화에서는 오히려 DFlash2가 느릴 수 있다고 밝힌다.

실제로는 같은 모델 파일과 문맥 길이로 MTP를 먼저 측정한 뒤, DFlash2에서 답변 속도뿐 아니라 첫 토큰까지 걸리는 시간과 GPU 메모리도 함께 비교하는 편이 좋다. 위 수치는 개발팀 측정이며 이 글에서 재현한 결과는 아니다.

**출처:** [Strata 0.2.29 릴리스 노트](https://github.com/Niko1221/Strata/releases/tag/v0.2.29) · [Strata 공식 저장소](https://github.com/Niko1221/Strata)
