---
title: "DigitalOcean, Inkling 2 Small을 서버리스 추론에 추가"
date: 2026-12-12T01:20:00+09:00
tags: ["DigitalOcean","Inkling","Inference"]
summary: "텍스트와 이미지를 입력받는 공개 가중치 모델을 자체 GPU 배치 없이 호출할 수 있다."
draft: false
---

DigitalOcean은 12월 10일(현지 발표일) Thinking Machines Lab의 **Inkling 2 Small**을 Serverless Inference 모델 목록에 추가했다. 594B 전체·17B 활성 파라미터의 MoE로, 텍스트와 이미지를 받아 텍스트를 반환한다. 모델 자체의 신규 공개가 아니라 호스팅 경로가 추가된 것이다.

## 통합 전에 볼 숫자

공식 표준 요금표의 100만 토큰당 가격은 입력 **$0.30**, 출력 **$1.00**, 캐시 읽기 **$0.03**이다. 기존 OpenAI 호환 클라이언트에서 엔드포인트와 모델을 바꿔 비교할 수 있다. 이미지 해석과 도구 호출이 함께 필요한 흐름이라면, 같은 입력으로 응답 형식·실패율·응답 지연을 재는 편이 토큰 가격만 비교하는 것보다 유용하다.

Apache 2.0은 공개 모델 가중치의 라이선스다. 관리형 서비스의 지역·사용량 제한과 데이터 처리 조건을 대신하지 않으며, 여기서는 한국에서의 가용성이나 실측 지연을 확인하지 않았다.

- [DigitalOcean 추론 변경 기록](https://docs.digitalocean.com/products/inference/)
- [지원 모델](https://docs.digitalocean.com/products/inference/details/models/) · [공식 요금](https://docs.digitalocean.com/products/inference/details/pricing/)
