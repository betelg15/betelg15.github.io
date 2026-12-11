---
title: "Tencent TokenHub: 여러 공급자 모델을 묶는 해외 API 확대"
date: 2026-12-11T16:30:00+09:00
draft: false
tags: ["모델 API", "Tencent Cloud", "모델 게이트웨이"]
summary: "Tencent는 북미·유럽·싱가포르 제공을 안내했다. 기존 Hy4 flash 모델 출시와 게이트웨이의 지역 확대는 별개다."
---

Tencent AI는 북미·유럽·싱가포르 TokenHub 제공을 공개 안내했다. 이 게이트웨이는 Hunyuan, DeepSeek, GLM, Kimi, MiniMax 등 모델을 공통 접점으로 제공한다. 공식 제품 페이지는 OpenAI 형식의 채팅 요청과 SSE 스트리밍을 문서화한다. Hy4 flash 자체는 11월에 이미 발표됐으므로 새 모델 발표가 아니라 연결 경로의 확대다.

싱가포르 지역 표에는 Hy4 flash의 100만 토큰당 입력 0.07달러, 출력 0.281달러, 캐시 적중 0.003달러가 표시됐다. 지역과 계정별 가격을 보장하지는 않는다. 북미·유럽의 개별 리전 ID와 한국 계정의 이용 가능 여부, 다른 공급자에 준하는 데이터 보존 조건은 확인하지 않았다.

기존 앱을 옮길 때는 기본 주소만 바꾸기 전에 도구 호출 응답 형식, 스트리밍 종료 신호, 오류 처리와 사용량 계산을 모델별로 확인하는 편이 낫다. API가 비슷하다고 원래 제공자와 모든 기능이나 데이터 처리 정책이 같은 것은 아니다.

- [Tencent Cloud TokenHub 공식 페이지](https://www.tencentcloud.com/act/pro/tokenhub)
- [Tencent의 Hy4 flash 모델 발표](https://www.tencent.com/tencent-launches-hy4-flash-to-power-high-speed-cost-efficient-ai-deployment-for-everyday-workflows/)
