---
title: "Nanbeige4.3-3B 공개: 33B 모델에서 배운 소형 추론 모델"
date: 2026-12-09T19:30:00+09:00
slug: nanbeige-43-3b-looped-transformer
tags: ["Nanbeige","오픈 가중치","추론"]
draft: false
---

Nanbeige LLM Lab이 텍스트 추론 모델 **Nanbeige4.3-3B** 가중치를 Apache 2.0으로 공개했습니다. 이름의 3B는 임베딩을 제외한 파라미터 수입니다. Artificial Analysis는 전체 규모를 약 42억으로 집계합니다. 따라서 모델명만 보고 메모리 예산을 30억 파라미터 기준으로 잡으면 실제보다 작게 예상할 수 있습니다.

## 같은 구조에서 학습을 바꿨다

공식 모델 카드에 따르면 4.2-3B의 Looped Transformer를 기반으로, 지도 미세조정과 강화학습 사이에서 33B 모델의 응답을 이용해 작은 모델을 추가 학습했습니다. 작은 모델이 실제로 생성한 답을 큰 모델의 신호와 비교하는 온폴리시 증류입니다. 추론을 끄는 모드도 별도로 제공합니다.

## 점수와 실행 비용은 별개

Artificial Analysis의 Intelligence Index v5.0.2는 15점입니다. 같은 평가에서 과제당 가중 평균 출력이 약 12만 1천 토큰으로 집계됐고, 실제 API 과제 시간과 비용은 해당 페이지에 공개되지 않았습니다. 최대 문맥 길이 약 52만 토큰 역시 일반 PC에서 그 길이로 빠르게 실행된다는 뜻은 아닙니다. 로컬 도입 시에는 같은 입력과 출력 제한을 걸고 완주율·응답시간·메모리를 함께 비교하는 편이 유용합니다.

출처: [공식 모델 카드](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) · [Artificial Analysis 평가](https://artificialanalysis.ai/models/nanbeige4-3-3b)
