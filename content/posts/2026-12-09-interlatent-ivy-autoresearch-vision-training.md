---
title: "Interlatent Ivy Autoresearch 공개, 에이전트로 비전 모델 학습 실험"
date: 2026-12-09T05:52:02+09:00
slug: interlatent-ivy-autoresearch-vision-training
tags: ["Interlatent","Ivy","비전 모델"]
draft: false
---

Interlatent가 [Ivy Autoresearch](https://x.com/interlatent/status/2130398107649368282)를 발표했다. 영상과 이미지 자료를 다루는 Ivy에서 에이전트로 비전 모델을 학습하고, 같은 평가 기준으로 여러 실험을 비교할 수 있는 기능이다. 학습은 사용자의 기기가 아니라 Interlatent가 제공하는 연산 환경에서 실행된다.

### 자료 준비와 실제 학습은 별개

[Ivy 문서](https://interlatent.com/docs/ivy/vision-model-training)에 따르면 녹화물을 가져와 라벨을 붙이고, 학습용 데이터셋 버전을 고정할 수 있다. 에이전트는 학습 전에 가설, 평가 방법, 예상 연산 비용을 담은 계획을 저장한다. 실행 뒤에는 지표와 결과물을 대조할 수 있다. 예를 들어 작업 영상에서 불량 여부를 분류한다면 데이터 분할과 평가 지표를 먼저 고정한 뒤, 기준 모델과 새 실험을 같은 조건으로 비교할 수 있다.

### 전 요금제 대상이지만 무료 학습은 아니다

서비스 문서는 로그인한 모든 요금제에서 별도 신청 없이 쓸 수 있다고 안내한다. 다만 연산은 크레딧에서 차감되고, 잔액과 실행별 연산비 상한이 예상 비용을 충족해야 시작된다. 발표에서 말한 멀티모달 범위와 실제로 선택 가능한 모델·학습 방식은 구분해야 한다. 구체적인 지원 목록과 GPU 가격은 연결된 도구에서 확인하도록 안내하고 있다.

출처: [Interlatent 학습 문서](https://interlatent.com/docs/ivy/vision-model-training) · [공식 X 발표](https://x.com/interlatent/status/2130398107649368282)
