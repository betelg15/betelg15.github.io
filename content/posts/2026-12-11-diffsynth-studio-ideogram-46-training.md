---
title: "DiffSynth-Studio, Ideogram 4.6 Dev 이미지 편집·LoRA 학습 지원"
date: 2026-12-11T19:50:00+09:00
summary: "BF16·FP8·NF4 경로와 학습 예제가 추가됐지만 원본 Dev 가중치는 비상업 조건입니다."
draft: false
tags: ["이미지 AI","미세조정"]
---

ModelScope가 DiffSynth-Studio에서 Ideogram 4.6 Dev의 추론과 학습을 지원한다고 밝혔습니다. 기존 모델 출시와 별개로, 이 통합은 여러 참조 이미지를 활용한 편집과 LoRA 학습을 Python 파이프라인에서 다루는 경로를 제공합니다.

## 문서에서 확인한 구현 범위

BF16, FP8, NF4 체크포인트와 저VRAM 추론, 전체 학습, LoRA 예제가 문서에 있습니다. FP8 로딩 옵션은 역전파로 갱신하지 않는 모듈에만 지원된다고 명시합니다. 각 샘플의 텍스트·편집 입력·결과 이미지를 하나의 시퀀스로 묶으므로 배치 크기는 1입니다. 더 큰 유효 배치가 필요하면 문서가 안내하는 방식은 그래디언트 누적이나 여러 GPU입니다.

## 같은 모델이라도 결과는 달라질 수 있습니다

이 파이프라인에는 원본 구현의 Snapback 후처리와 매직 프롬프트 확장이 없습니다. 같은 입력의 출력이 공식 UI와 같다고 가정하지 않는 편이 좋습니다. 체크포인트 정밀도만으로 최소 VRAM을 단정할 수도 없습니다. Ideogram 4.6 Dev 가중치에는 별도 비상업 라이선스가 적용됩니다.

[DiffSynth-Studio 통합 문서](https://diffsynth-studio-doc.readthedocs.io/en/latest/Model_Details/Ideogram-4.6.html) · [원본 모델 카드](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
