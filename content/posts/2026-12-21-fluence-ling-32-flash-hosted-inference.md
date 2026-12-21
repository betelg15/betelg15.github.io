---
title: "Fluence에 Ling 3.2 Flash 추가: 560B 모델을 관리형 API로 테스트"
date: 2026-12-21 23:45:00 +0900
slug: "2026-12-21-fluence-ling-32-flash-hosted-inference"
tags: ["Fluence","Ling","LLM API"]
summary: "제작사가 Fluence 제공을 알렸고 서비스 카탈로그에도 모델과 가격이 표시된다. 원본 모델의 기능과 호스팅 API의 지원 범위는 별개다."
---

inclusionAI가 Ling 3.2 Flash를 Fluence Inference에서 이용할 수 있다고 알렸다. Fluence의 공개 모델 표에도 `inclusionai/ling-3.2-flash`가 표시된다. 이번 변경은 이미 공개된 모델의 관리형 제공 경로 추가이며, 새 체크포인트 출시가 아니다.

## 로컬 배포와 다른 점

제작자 모델 카드에 따르면 총 560B 파라미터 중 토큰마다 약 25B가 활성화되는 혼합 전문가 모델이다. 활성 파라미터가 25B라는 말은 전체 체크포인트가 25B 크기라는 뜻이 아니다. 관리형 API는 전체 모델을 직접 올리기 전에 요청 품질과 비용을 시험할 수 있는 대안이다.

## 요금과 통합 확인

12월 21일 공개 표에는 100만 토큰당 입력 0.167달러, 출력 0.50달러로 표시됐다. 원본 모델의 입력 지원과 관리형 API의 입력 지원은 별개다. 사진이나 긴 입력, 구조화 출력이 필요한 서비스라면 실제 계정에서 지원되는 요청 형식과 응답 시간을 먼저 확인해야 한다. 공개 모델 표만으로 최대 문맥, 지연 시간 보장, 동일한 멀티모달 입력 지원을 확인할 수는 없다.

- [Fluence 공개 모델·가격 표](https://inference.fluence.cloud/models)
- [inclusionAI 원본 모델 카드](https://huggingface.co/inclusionAI/Ling-3.2-flash)
