---
title: "NVIDIA Nemotron 3.5 Decision 8B: 문서 분류와 확률형 응답을 위한 모델"
summary: "12월 15일 공개된 8.49B 모델은 자유문 대신 정해진 선택지와 확률을 반환한다. 평가 점수는 실제 업무 정확도나 확률 보정을 보장하지 않는다."
date: "2026-12-23 10:20:00 +0900"
slug: "2026-12-23-nvidia-nemotron-decision-8b-classification"
tags: [NVIDIA, LLM, Classification]
---

NVIDIA가 지난 12월 15일 Hugging Face와 자체 API 카탈로그에 Nemotron 3.5 Decision 8B를 공개했다. 일반 대화형 모델과 달리 주어진 자료를 읽고 미리 정의된 답변 후보에 대한 점수나 확률을 반환하도록 설계했다. 12월 23일 관련 소개가 다시 등장했지만 실제 출시 날짜는 15일이다.

## 무엇이 다른가

- 총 파라미터는 8.49B이며 Ministral 3 기반 양방향 Transformer다.
- 텍스트 또는 JSON을 입력받고 범주, 참·거짓 확률 또는 순서형 평가 점수를 JSON으로 반환한다. 예를 들어 문서 주제를 분류하거나 고객 문의를 담당 부서에 전달할 후보를 제시하는 식이다.
- 모델 카드의 입력 상한은 읽기 단위당 131,072 토큰으로, 질문·후보·템플릿을 포함한다. 단순 문서 길이와 같지 않다.
- BF16 가중치 자체만 약 17GB로, 추론 메모리는 별도다. 따라서 16GB VRAM GPU의 단독 실행을 가정할 수 없다. 별도의 NVFP4 체크포인트는 Blackwell 대상이다.

## 평가 수치의 의미

모델 카드에서 인용한 NVFP4 평가의 Artificial Analysis Decision Index v2.1 점수는 66, Hugging Face Decision Index 0.4.1 전체 점수는 56.53이다. 서로 다른 평가 방식과 검증 환경으로 측정된 지수이므로 직접 비교하거나 BF16의 정확도로 해석하면 안 된다. HF 평가에서는 학습 데이터 중복 가능성이 발견된 비공개 테스트 하나를 제외했다.

## 제품에 적용할 때 주의할 점

선택지별 확률은 모델의 추정치다. 실제 정답 가능성과 일치하는지는 별도로 검증해야 한다. 범주 정의에 따라 결과가 달라질 수 있고 한국어 업무 문서에 대한 성능도 공개 수치만으로 확정할 수 없다. 잘못 분류된 문서를 재검토할 수 있어야 하며, 중요한 결정은 사람이 확인해야 한다. 모델이 기존 승인이나 보안 검사를 대신하는 것은 아니다.

모델 카드가 표시한 배포 라이선스는 OpenMDW 1.1이며, 기반 체크포인트의 라이선스도 별도로 명시한다. 상업적 배포 전에는 적용 조건을 확인해야 한다.

## 원문

- [NVIDIA BF16 모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)
- [NVIDIA NVFP4 모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)
- [NVIDIA 공식 모델 카탈로그](https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b/modelcard)
