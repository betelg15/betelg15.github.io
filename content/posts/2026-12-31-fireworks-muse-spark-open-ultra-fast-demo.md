---
title: "Fireworks Muse Spark Open Ultra-fast: 600~800tok/s 발표와 실제 지연의 차이"
summary: "12월 31일 Fireworks의 처리량 발표 및 기존 모델 카탈로그를 확인했다. 새 가중치 출시와 서빙 속도 개선을 구분하고 공개 시연에서 확인되지 않은 조건을 짚는다."
date: "2026-12-31 10:50:00 +0900"
slug: "2026-12-31-fireworks-muse-spark-open-ultra-fast-demo"
tags: ["Fireworks", "Muse Spark Open", "LLM Inference", "Latency", "Model Serving"]
---

## 무엇이 달라졌나

12월 31일 오전 Fireworks는 자체 서비스의 Meta Muse Spark Open 모델이 초당 600~800토큰을 처리한다고 X에서 발표했다. 이는 기존 모델의 새로운 서빙 성능 소개이며, Meta가 오늘 새로운 모델 가중치를 출시했다는 의미는 아니다. 공식 카탈로그에는 이미 Muse Spark Open의 서버리스 제공이 안내되어 있다.

Meta의 공개 모델 설명은 전체 816B 파라미터, 토큰당 활성 42B 파라미터, 약 100만 토큰의 문맥을 명시한다. 이 모델 규모와 제공사의 처리량은 별개의 지표다.

## 8.25초와 181.90초

Fireworks가 소개한 새해 카운트다운 시연의 완료 시간은 Muse Spark Open 8.25초, Claude Opus 5.6 181.90초다. 단순 시간 비율로 약 22배 차이가 난다. 다만 게시물에는 출력 토큰 수, 추론 설정, 동시 요청 수, 첫 토큰까지의 시간, 반복 횟수 및 품질 평가 결과가 명시되어 있지 않다. 이 비교를 모델의 일반적인 22배 성능 우위로 해석할 수는 없다.

## 공개 가격과 실제 운영 비용

Fireworks의 표준 모델 목록은 Muse Spark Open의 입력 100만 토큰당 1.25달러, 출력 100만 토큰당 4.25달러를 표시한다. Spot 등 별도 서비스 옵션도 존재하지만 이번 Ultra-fast 발표의 적용 조건과 동일 가격 여부는 확인되지 않았다. 신규 속도 옵션의 별도 가격이나 확정 SLA는 공식 X 게시물에서 확인할 수 없었다.

예를 들어 표준 공개 단가만 적용해 입력 10,000토큰, 출력 2,000토큰을 처리하는 비용은 약 0.021달러다. 캐시 할인, 재시도, 다른 서비스 비용과 실제 Ultra-fast 옵션 가격은 반영하지 않은 단순 산식이다.

## 실무에서의 비교 기준

빠른 생성 속도는 장문 응답이나 코드 작성 중 대기 시간을 줄이는 데 도움이 될 수 있다. 그러나 실제 제품에는 전체 응답 시간, 정확도, 도구 실행 비용, 오류율, 동시 처리 능력까지 영향을 미친다. 같은 검증용 과제와 동일한 품질 기준으로 여러 번 비교하고 비용을 성공한 작업 단위로 계산해야 더 유용하다. 공개 발표 수치만 검토했으며 독립 실측이나 유료 API 호출은 수행하지 않았다.

## 출처

- [Fireworks X 공식 발표](https://x.com/FireworksAI_HQ/status/2138444219870232804)
- [Fireworks 모델 카탈로그](https://fireworks.ai/models/fireworks/muse-spark-open)
- [Fireworks 가격표](https://fireworks.ai/pricing)
- [Meta 공식 모델 소개](https://ai.meta.com/llama/)
