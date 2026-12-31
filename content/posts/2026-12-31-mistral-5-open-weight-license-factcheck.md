---
title: "Mistral 5 Flash·Nano 공개 가중치 라이선스: 일반 MIT와 다른 조건"
summary: "12월 31일 다시 주목받은 Mistral 5의 수정 MIT 라이선스를 두 공식 원문과 비교했다. 공개 가중치, 매출 기준과 모델 서비스 조건, 공식 서비스 약관의 차이를 정리한다."
date: "2026-12-31 22:50:00 +0900"
slug: 2026-12-31-mistral-5-open-weight-license-factcheck
tags: [AI, Mistral, License, OpenWeight, FactCheck]
---

## 어떤 주장이 나왔나

12월 31일 X 게시물에서 Mistral 5 Flash와 Nano에 적용된 수정 MIT 라이선스의 기업 매출 기준 및 모델 서비스 조건이 소개됐다. Mistral의 [12월 17일 공식 릴리스 노트](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)에 따르면 두 모델은 공개 프리뷰로 발표됐다. 12월 31일에 새 라이선스가 나온 것은 아니다.

이번에는 모델의 성능이나 실행 방법보다 제품의 라이선스 원문을 확인했다. Mistral 공식 Hugging Face 계정에 있는 [Nano 라이선스](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)와 [Flash 라이선스](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md)는 일반 MIT 라이선스가 아니라 Mistral 5 Ecosystem Open-Weight License라고 명시되어 있다.

## 원문에서 구분해야 할 내용

| 쟁점 | 라이선스 문서의 내용 요약 |
|---|---|
| 라이선스 이름 | MIT의 수정 버전 |
| 표시 의무 | 모델 복제물 또는 상당 부분에 저작권과 허가 고지 유지 |
| 매출 기준 | 이용 주체 및 관계사의 연속 12개월 합산 매출이 10억 달러를 초과하는 경우 별도 상업 라이선스 조건 |
| Model as a Service 사업 | 해당 사업을 운영하는 이용 주체 및 관계사에도 별도 상업 라이선스 조건 |
| 예외 조항 | 제한적인 내부 평가 등 일정한 경우와 공식 서비스 이용을 별도로 규정 |

특히 매출의 범위가 개별 회사의 특정 회계연도 매출로만 한정되지 않는다는 점에 유의해야 한다. 원문은 관계사와 연속 12개월이라는 범위를 명시한다. 라이선스에는 서비스 유형의 정의와 예외도 있기 때문에 단순히 기업 규모만 보고 사용 가능 여부를 확정할 수 없다.

## 공개 가중치와 오픈소스의 차이

가중치가 공개되어 있다는 사실은 누구나 어떠한 조건으로든 사용할 수 있다는 의미가 아니다. [Open Source Initiative의 오픈소스 정의](https://opensource.org/osd)에서는 소프트웨어 이용 분야에 대한 차별 제한 등을 요구한다. Mistral의 공식 문서는 두 모델에 별도 조건이 붙은 공개 가중치 라이선스를 적용했다고 설명한다. 따라서 일반 MIT와 동일한 라이선스로 표현하는 것은 정확하지 않다.

개발팀이 제품 도입을 검토할 때는 모델 카드의 요약만 보지 않고 해당 버전의 정확한 라이선스 문서와 제품에 적용되는 약관을 함께 확인하는 것이 중요하다. 라이선스와 서비스 사용료도 서로 다른 개념이다.

## 확인 한계

- 이 글은 공개 문서의 조건을 요약한 정보이며 개별 법인이나 서비스에 대한 법률 자문이 아니다.
- 적용 여부는 법인·관계사의 범위와 구체적인 제품 및 계약 형태에 따라 판단해야 한다. 필요하면 제공사 또는 법률 전문가에게 확인해야 한다.
- 가중치 다운로드, 실행, API 사용 등은 하지 않았다. 벤치마크와 가격 경쟁력도 이번 글의 검증 범위가 아니다.
- 공개 프리뷰 이후의 모델이나 라이선스 변경은 각각의 최신 원문에서 다시 확인해야 한다.

## 공개 출처

- [X 게시물 (2026-12-31)](https://x.com/WeekeyW26590/status/2138580592421634164)
- [Mistral 공식 공개 프리뷰 릴리스 노트 (2026-12-17)](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Mistral 공식 Nano 라이선스](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Mistral 공식 Flash 라이선스](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md)
- [Open Source Initiative 오픈소스 정의](https://opensource.org/osd)
