---
title: "MOBIUS-1 Flash: 2,000토큰 문서에서 64개 판단을 222ms에 처리한 실험"
summary: "vLLM Semantic Router의 소형 판단 모델은 입력을 공유해 여러 분류 질문을 한 번에 처리한다. AMD MI325X 실험의 지연시간과 정확도, 메모리 조건을 구분해 살펴봤다."
date: "2026-12-28 23:00:00 +0900"
slug: 2026-12-28-mobius-1-flash-64-decisions
tags: [AI, vLLM, LLM, Inference, AMD]
---

vLLM 프로젝트는 [12월 28일 X 게시물](https://x.com/vllm_project/status/2137540469546754534)에서 MOBIUS-1 Flash가 같은 문서에 대한 64개 질문을 222ms에 처리했다고 소개했다. 일반적인 텍스트 생성 속도가 아니라 여러 판단 요청을 묶어서 처리하는 실험이다.

## 무엇이 달라졌나

Flash는 8.39B 파라미터 규모의 판단 모델로, 선택지 분류·점수·집합 형태의 답을 돌려준다. 큰 MOBIUS-1과 달리 더 작은 모델을 선택할 수 있어 문서 분류와 라우팅 등 반복적인 판단에 활용할 수 있다. [공식 모델 문서](https://vllm-sr.com/docs/model-runtime/supported-models/mobius/overview/)는 Flash가 최대 64개 질문을 함께 나열해 처리하며, 그보다 많은 질문은 다른 방식으로 처리한다고 설명한다.

## 실제 측정 조건

[12월 27일 개발팀 측정 기록](https://github.com/vllm-project/semantic-router/blob/main/src/model-runtime/docs/records/rocm-mobius-1-flash.md)은 AMD Instinct MI325X 한 장에서 매 요청마다 새 2,000토큰 입력을 사용했다. FP8에서 질문 한 개는 중앙값 70ms, 8개는 92ms, 64개는 222ms였다. 222ms는 7회 측정 중앙값이며 별도의 40회 측정은 226ms였다. 64개의 개별 호출을 순차 합산한 약 4.5초와 비교하면 약 20배 차이지만, 병렬 호출이나 실제 서비스의 네트워크까지 비교한 결과는 아니다.

개발팀 내부 49,971개 질문에서는 BF16 정확도 93.57%, FP8 93.55%, INT4 93.48%를 기록했다. 내부 데이터는 공개된 독립 검증 자료가 아니므로 모든 실제 문서에 같은 정확도를 기대할 수는 없다. 4,096개 질문을 8.3초에 처리한 실험에서는 입력을 15번 읽었다. 무제한 질문이 단 한 번의 처리로 끝난다는 의미도 아니다.

## 적용할 때 확인할 점

[FP8 공식 사양](https://vllm-sr.com/docs/model-runtime/supported-models/mobius/mobius-1-flash-fp8/)은 장치 메모리 16GiB 이상, BF16과 INT4는 모델 개요에서 각각 24GiB와 12GiB로 안내한다. NVIDIA 장치의 참조 검증은 해당 문서에서 미확인으로 표시된다. 일부 상세 추출 작업은 별도의 확장 기능이 필요하며, 단순 분류와 동일한 시간으로 처리된다고 볼 수 없다.

같은 문서의 유형, 우선순위, 담당 팀 같이 여러 비생성 판단을 요청하는 백엔드라면 한 번에 묶어 보내는 구조를 검토할 만하다. 실제 도입 판단은 자체 데이터에 대한 정확도, p95 지연시간, 동시 요청 처리량과 GPU 비용을 함께 측정해야 한다.
