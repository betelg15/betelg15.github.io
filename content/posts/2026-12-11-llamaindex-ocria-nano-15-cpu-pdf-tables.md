---
title: "OCRia-nano-1.5: CPU에서 표 구조까지 읽는 로컬 문서 파서"
slug: "llamaindex-ocria-nano-15-cpu-pdf-tables"
date: 2026-12-11T02:40:00+09:00
draft: false
tags: ["OCR","LlamaIndex","문서 파싱"]
summary: "32M 파라미터의 CPU 파이프라인이 표와 읽기 순서를 복원한다. 26.4페이지/초의 측정 환경과 모델 라이선스는 별도로 봐야 한다."
---

LlamaIndex가 12월 10일 OCRia-nano-1.5를 공개했다. LiteParse에서 PDF의 텍스트 레이어와 OCR 결과를 합치고, 문단·표·제목·읽기 순서를 복원하는 CPU 기반 파이프라인이다. 2.23 이상에서 모델을 내려받아 사용한다. 단독 추론 스크립트가 아니라 LiteParse가 불러오는 모델 묶음이다.

## 무엇이 달라졌나

텍스트 줄 단위로 인식기를 고르며, 한중일용 인식기가 따로 있다. 새 LayoutNet은 페이지를 768×768 이미지로 읽고, 표로 분류된 영역에서는 행·열·병합 머리글을 예측한다. Markdown으로 내보내거나 좌표가 필요한 경우 JSON을 쓸 수 있다. 한국어 OCR 지원이 한국어 양식의 정확도를 보장하지는 않는다.

제작사 평가에서 ParseBench-2 표 점수는 61.42에서 67.74로, OmniParseBench 텍스트 점수는 57.23에서 65.41로 올랐다. 초당 26.40페이지는 16 vCPU·32GiB·32워커에서 스캔과 디지털 문서를 절반씩 섞은 500개 문서의 처리량이다. 노트북이나 단일 문서 지연시간으로 읽으면 안 된다. 스캔 수식은 PDF 내장 글꼴이 없어 해당 평가에서 0점이었다.

## 도입 전에 볼 것

텍스트 정확도뿐 아니라 표 좌표·병합 셀 품질을 사내 샘플로 따로 평가할 만하다. LiteParse 코드는 Apache 2.0이지만 가중치는 별도 라이선스다. 연매출과 누적 조달액 각각 200만 달러 미만의 상업 사용 조건이 있으며, LlamaParse나 LlamaCloud와 경쟁하는 문서 파싱·OCR 서비스는 조직 규모와 무관하게 상업 라이선스가 필요하다고 모델 카드가 명시한다.

출처: [LlamaIndex 발표](https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5) · [모델 카드와 라이선스](https://huggingface.co/llamaindex/OCRia-nano)
