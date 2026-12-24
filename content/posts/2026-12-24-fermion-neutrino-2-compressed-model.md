---
title: "Fermion Neutrino-2: 26.4B 추론 모델의 4.8GB 압축 공개"
summary: "12월 23일 공개된 Inkling-2-Mini 파생 모델이다. 4.8GB 가중치와 M5 Air 처리량, 정확도 유지율은 제공사 측 측정이며 라이선스는 별도다."
date: "2026-12-24 14:10:00 +0900"
slug: "2026-12-24-fermion-neutrino-2-compressed-model"
tags: [LLM, Local AI, Quantization, Benchmark]
---

Fermion Research가 12월 23일 Neutrino-2를 발표했다. Thinking Machines Lab의 Inkling-2-Mini에서 파생된 264억 매개변수 추론 모델의 가중치 크기를 줄인 것이다. 새로 학습한 26B 모델이라는 뜻은 아니다.

## 용량과 성능의 기준

모델 카드에 기재된 파일은 Mac용 약 4.84GB, NVIDIA 서버용 약 4.80GB다. 10.87배 압축이라는 수치는 16비트 가중치 52.14GB와 비교한 값이며 기존 공식 배포본 19.53GB와 비교하면 약 4.07배다. 실제 실행 메모리는 모델 파일 용량과 다르다.

제공사 자체 평가에서는 9개 벤치마크 평균이 공식 배포본 88.01%, Neutrino-2 86.97%로 나타났다. 98.8% 유지율은 두 평균의 비율이다. 모든 지표가 동일한 것은 아니며 GPQA-Diamond는 85.61%에서 78.79%로 낮아졌다. 외부 독립 재현 결과는 확인하지 않았다.

## 로컬 처리량과 메모리

제공사 모델 카드의 16GB M5 MacBook Air 결과는 보조 디코딩 모델을 사용한 지속 생성 속도 102.1토큰/초를 보고한다. 전체 작업 소요 시간이나 모든 입력 유형의 성능을 의미하지 않는다. 131,072토큰 문맥의 6.3GB 메모리 역시 별도 캐시 압축 조건에서 보고된 값이다. 따라서 다른 Mac, GPU, 문맥 크기에서 동일한 결과를 기대하는 것은 이르다.

## 사용 조건

공개 가중치의 라이선스는 Fermion Community License 1.1이다. 연구·교육·개인 용도와 일정 매출 및 투자 한도 미만 조직은 조건이 다르며, 더 큰 조직은 상용 라이선스가 필요하다고 명시한다. 원본 모델 및 CLI의 Apache-2.0 라이선스와 파생 가중치 조건을 구분해야 한다. 이 글은 공식 자료를 검토한 것으로 설치 또는 실행 검증은 하지 않았다.

## 출처

- [Fermion Research 12월 23일 발표 목록](https://www.fermionresearch.com/research/)
- [Neutrino-2 공식 모델 카드](https://huggingface.co/FermionResearch/Neutrino-2)
- [기반 모델 Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
