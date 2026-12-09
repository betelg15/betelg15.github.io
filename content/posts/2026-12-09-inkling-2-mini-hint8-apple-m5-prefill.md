---
title: "Inkling 2 Mini HINT8 공개: M5 Ultra에서 프롬프트 처리는 2.87배, 생성은 1.57배"
date: 2026-12-09T11:50:00+09:00
slug: inkling-2-mini-hint8-apple-m5-prefill
tags: ["로컬 LLM", "양자화", "Apple Silicon", "Inkling 2 Mini"]
draft: false
---

OpensourceWTF가 Thinking Machines Lab의 **Inkling 2 Mini를 Apple M5 계열 GPU용 HINT8v0로 재패키징**해 공개했습니다. 새 모델이 아니라 기존 가중치의 일부를 INT8로 변환한 커뮤니티 실험입니다. 24개 전문가 레이어 중 11개에 HINT8v0를 적용했고 일부 전문가 가중치는 원래 NVFP4 형식을 유지했습니다.

## 16K 입력에서 무엇이 빨라졌나

| M5 Ultra 512GB, 단일 요청, greedy | HINT8v0 | 기존 5.9bpw 배포판 |
| --- | ---: | ---: |
| 입력 처리(prefill), 서버 측 | 13,921 토큰/초 | 4,858 토큰/초 |
| 출력 생성(decode), 클라이언트 측 | 235.8 토큰/초 | 150.3 토큰/초 |

공개 모델 카드 기준으로 프롬프트 처리량은 **2.87배**, 답변 생성 속도는 **1.57배**입니다. 1만 3천 토큰/초는 프롬프트를 읽는 속도이지, 답변을 생성하는 속도가 아닙니다. 비교에 사용한 서버 빌드와 초안 생성 방식도 달라 커널 교체 효과만 분리한 수치는 아닙니다. 독립 재현이나 다른 M5 기종의 성능은 확인되지 않았습니다.

## 로컬에서 써볼 때 확인할 점

- 공개 가중치는 기본 브랜치가 아닌 `int8` 브랜치에 있습니다. 모델 카드 기준 21.44GB에 MTP 헤드 0.64GB가 추가되며, 실제 실행 메모리는 파일 크기보다 큽니다. 16K 테스트의 최대 사용량은 42GB였습니다.
- M5 계열 GPU와 mlx-serve용 플러그인이 필요합니다. [플러그인 PR](https://github.com/CommunityServe/plugins/pull/76)은 모델 카드 기준 검토 중이며, 이미지 입력에는 [별도 mlx-serve 변경](https://github.com/ddalcu/mlx-serve/pull/1602)이 필요합니다.
- 현재 플러그인의 HumanEval·MBPP 점수는 모델 카드에 없습니다. 속도 실험 결과를 품질 보존이나 Qwen4 지원으로 해석하면 안 됩니다.

출처: [HINT8v0 모델 카드](https://huggingface.co/OpensourceWTF/Inkling-2-Mini-HINT8), [int8 브랜치 실측표](https://huggingface.co/OpensourceWTF/Inkling-2-Mini-HINT8/blob/int8/README.md), [원본 Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini), [개발자 발표](https://x.com/TheDavidTai/status/2130489674208546960).
