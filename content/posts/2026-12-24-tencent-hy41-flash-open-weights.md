---
title: "Tencent Hy4.1 Flash: 멀티모달 모델과 INT4 가중치 공개"
summary: "텐센트가 Hy4.1 Flash의 공개 가중치와 INT4 체크포인트를 배포했다. 모델을 직접 운영할 때는 실제 자원 요구량과 라이선스를 확인해야 한다."
date: "2026-12-24 22:40:00 +0900"
slug: "2026-12-24-tencent-hy41-flash-open-weights"
tags: [LLM, Hunyuan, Model]
---

12월 24일 텐센트의 Hunyuan Hy4.1 Flash 가중치가 공개 모델 목록에 등록됐다. 이전에는 제품에서 사용하던 모델을 자체 환경에서 평가할 수 있는 선택지가 늘어났다.

## 공개된 모델

Hugging Face의 텐센트 계정에 Hy4.1-flash와 Hy4.1-flash-INT4가 각각 등록되어 있다. 둘 다 이미지와 텍스트 입력을 받아 텍스트를 생성하는 모델로 표시된다. ModelScope의 배포 자료 역시 일반 가중치와 INT4 가중치를 공개했다고 설명한다.

기본 모델은 약 2,200억 파라미터 규모로 표기된다. INT4는 가중치 표현 정밀도를 낮춘 배포 형식이며, 목록상의 양자화된 모델 크기 표기가 곧바로 다른 아키텍처를 뜻하지는 않는다.

## 실제 도입 시 확인할 것

공개 가중치가 있다는 것과 일반 소비자용 PC에서 바로 실행할 수 있다는 것은 별개다. 실제 메모리 요구량은 체크포인트 종류, 입력 길이, 동시 요청 수, 실행 환경에 따라 달라진다. 또한 공개 가중치의 라이선스와 기업 서비스에서의 이용 조건을 별도로 확인해야 한다.

공급자 측의 평가 결과와 일반적인 API 가격만으로 특정 업무의 품질과 총비용을 판단할 수는 없다. 사내 문서 처리나 이미지 기반 질의 등 실제 제품 작업을 기준으로 응답 품질, 지연 시간, 비용을 비교할 필요가 있다. 이번 글은 가중치 공개를 확인한 것이며 직접 실행 검증이나 독립 성능 평가는 아니다.

## 출처

- [Tencent Hy4.1 Flash](https://huggingface.co/tencent/Hy4.1-flash)
- [Tencent Hy4.1 Flash INT4](https://huggingface.co/tencent/Hy4.1-flash-INT4)
- [Tencent Hunyuan ModelScope 모델 카드](https://modelscope.cn/models/Tencent-Hunyuan/Hy4.1-flash)
- [Hugging Face 공개 모델 목록](https://huggingface.co/models?search=Hy4.1-flash)
