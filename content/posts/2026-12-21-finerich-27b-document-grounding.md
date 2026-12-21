---
title: "FineRich-27B: 문서의 답뿐 아니라 근거 위치도 평가한다"
date: 2026-12-21 22:30:00 +0900
slug: "2026-12-21-finerich-27b-document-grounding"
tags: ["문서 AI", "OCR", "벤치마크"]
summary: "inclusionAI가 공개한 FineRich-27B의 문서 근거 위치 평가와 합성 데이터의 한계를 살펴본다."
---

inclusionAI의 [FineRich-27B 가중치](https://www.modelscope.ai/models/inclusionAI/finerich_27B)가 ModelScope에 공개됐다. [12월 7일 논문](https://arxiv.org/abs/2612.11339)의 Qwen3.6-27B 기반 모델로, 문서·슬라이드·차트 이미지를 보고 답하거나 답을 뒷받침하는 영역의 위치를 찾는 문제를 다룬다. 공개 모델과 별도로 [FRBench 평가 데이터](https://huggingface.co/datasets/inclusionAI/finerich)도 제공된다.

## 답과 근거 위치를 서로 다른 지표로 본다

FRBench는 이미지 유형 6개, 읽는 범위 3단계, 과제 유형 5개를 조합해 90개 범주를 구성했다. 논문 표에서 FineRich-27B의 종합 점수는 78.07, 기반 모델은 61.42다. 근거 영역 위치의 겹침 정도를 재는 Grounding IoU는 16.92에서 60.25로 올랐다. 60.25는 문서 전체의 정답률이 아니다. 다른 모델과의 비교도 이 연구진이 정한 입력과 평가 조건 안에서 해석해야 한다.

## 어디에 쓸 만한가

PDF나 스캔 이미지를 검토하는 제품에서는 답변과 함께 근거가 된 줄을 강조하면 사람이 원문을 다시 찾는 수고를 줄일 수 있다. FineRich는 HTML에서 이미지와 정답 영역을 함께 생성한 자료를 사용했다. 따라서 흐릿한 실물 영수증, 손글씨, 복잡한 한국어 서식에서 같은 성능을 기대하기보다는, 먼저 자체 표본으로 답의 정확도와 강조 위치가 맞는 비율을 따로 재는 편이 좋다. 위치가 틀린 답은 사람이 바로 검증하기 어렵기 때문이다.

출처: [모델 카드](https://www.modelscope.ai/models/inclusionAI/finerich_27B) · [논문과 평가 표](https://arxiv.org/html/2612.11339)
