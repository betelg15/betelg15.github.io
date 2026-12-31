---
title: "Qwen-Audio-4-ASR 공개: 음성 전사 1시간 0.108달러와 실시간 과금 차이"
summary: "12월 31일 알리바바의 발표와 Model Studio 가격표를 확인했다. 음성 인식(ASR) 모델의 일괄 전사와 실시간 전사 비용 및 결과 검증 범위를 구분한다."
date: "2026-12-31 13:30:00 +0900"
slug: "2026-12-31-qwen-audio-4-asr-transcription-pricing"
tags: ["AI", "ASR", "Qwen", "Cloud", "Pricing"]
---

12월 31일 [Alibaba Cloud 공식 X](https://x.com/alibaba_cloud/status/2138480689821421815)가 Qwen-Audio-4 제품군 공개를 발표했다. 이번 글에서는 사람이 말한 내용을 텍스트로 바꾸는 ASR(Automatic Speech Recognition)에 한정해 살펴본다. [Model Studio 출시 기록](https://www.alibabacloud.com/help/en/model-studio/newly-released-models)에는 ASR과 ASR-Streaming이 12월 30일자로 등록되어 있다.

## 인식 모델의 두 가지 용도

- Qwen-Audio-4-ASR: 허가받은 녹음의 텍스트 전사에 적합하다. 발화 구간의 시간 정보와 화자별 구분 표기를 제공한다. 업체는 153개 언어의 인식을 발표했다.
- Qwen-Audio-4-ASR-Streaming: 음성 입력이나 자막처럼 처리 중인 텍스트를 즉시 보여주는 용도다. 화자 구분이 필요하지 않을 때는 기본적인 전사 결과만 사용할 수 있다.

화자 구분은 발언 구간에 A, B 등의 표식을 붙이는 기능이다. 그 사람의 실제 신원을 인증하는 기능이 아니다. 잡음, 중첩 발언, 전문 용어 지원은 제공사의 기능 설명이며 언어별 정확도나 실제 사용자 환경에서의 성능을 보증하지 않는다.

## 가격표로 확인한 시간당 비용

2026년 12월 31일 조회한 [Model Studio 요금표](https://www.alibabacloud.com/help/en/model-studio/model-pricing)의 싱가포르 국제 서비스 기준이다. 두 ASR 모델 모두 출력 텍스트는 별도 과금하지 않는 것으로 표시됐다.

| 모델 | 입력 1초 | 1시간 환산 | 100시간 환산 |
| --- | ---: | ---: | ---: |
| qwen-audio-4-asr | $0.00003 | $0.108 | $10.80 |
| qwen-audio-4-asr-streaming | $0.00005 | $0.180 | $18.00 |

1시간은 3,600초로 계산했다. 일반 ASR은 입력 전체 길이에 대해 과금되므로 무음 구간도 포함된다. 실제 비용에는 무료 할당량, 지역, 가격 변경, 저장·네트워크·후속 시스템 등 별도 조건이 작용할 수 있다. 가격표의 싱가포르 무료 할당량 36,000초는 적용 조건이 있는 항목이지 지속적인 월 10시간 무료를 보장하는 방식이 아니다.

## 제품에서 확인할 내용

회의록, 교육 자막이나 고객이 직접 제공한 녹음에 적용한다면, 같은 샘플을 사람이 작성한 정답 전사와 비교해 문자 오류율, 발언 구분 오류, 자막 지연시간, 수정에 필요한 시간을 측정하는 것이 좋다. 153개 언어를 지원한다는 발표와 한국어 및 각 언어의 실제 정확도는 다르다. 독립적인 한국어 평가 결과와 현장 품질은 이 자료만으로 확인되지 않았다.

클라우드 방식이므로 녹음 당사자의 동의 및 조직의 데이터 처리·보관 조건을 먼저 확인해야 한다. 사용량 기반 전사 단가가 낮더라도 사후 검수와 데이터 관리 비용은 별도로 고려해야 한다. 이번 분석은 공개 가격과 기능의 문서 검증이며 실제 음성 파일 전송이나 API 실행은 하지 않았다.

출처: [Alibaba Cloud 출시 기록](https://www.alibabacloud.com/help/en/model-studio/newly-released-models) · [Model Studio 가격표](https://www.alibabacloud.com/help/en/model-studio/model-pricing) · [공식 X 발표](https://x.com/alibaba_cloud/status/2138480689821421815)
