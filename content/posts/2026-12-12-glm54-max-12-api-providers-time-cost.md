---
title: "GLM-5.4 Max API 12곳 비교: 가장 빠른 곳과 가장 싼 곳이 달랐다"
date: 2026-12-12T01:20:00+09:00
tags: ["GLM","Benchmark","Inference"]
summary: "Artificial Analysis의 제공사별 과제 시간·비용을 비교해 라우팅 기준을 살펴본다."
draft: false
---

Artificial Analysis가 **GLM-5.4 Max**를 제공하는 API 12곳의 측정표를 공개했다. 이번 확인 시점의 Intelligence Index 과제 기준으로 Modal은 **3.6분·$4.99**, Mistral은 **20.1분·$2.97**, Baseten은 **10.0분·$3.73**이었다. 같은 모델 이름을 쓰더라도 속도 우선과 비용 우선의 선택이 달라진다.

## 분당 토큰과 실제 처리 비용을 나눠 볼 것

비교표의 과제 시간은 과제별 출력량과 엔드투엔드 속도를 이용한 가중 평균이다. 과제 비용은 입력·추론·출력·캐시 요금을 합친 값으로, 토큰 단가만 나란히 놓은 비교가 아니다. 표의 속도와 지연에는 최근 5일 측정이 반영돼 수치가 바뀔 수 있다.

자체 라우터에서는 대표 요청으로 첫 유효 답변 시간, 구조화 출력, 도구 호출, 오류율, 재시도까지 포함한 완료당 비용을 따로 재는 편이 좋다. 이 표는 국내 지연이나 계약 단가, 실제 서비스의 품질 보장을 뜻하지 않는다.

- [Artificial Analysis 제공사 비교표와 산정 방식](https://artificialanalysis.ai/models/glm-5-4/providers)
