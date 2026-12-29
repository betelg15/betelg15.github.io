---
title: "Mini-DIAMOND 월드 모델 공개: 1,234만 파라미터와 1단계 PSNR을 구분하기"
summary: "개인 연구자가 공개한 49.4MB 가중치와 평가 JSON을 확인했다. 게시물의 학습 시간·장기 예측 주장과 저장소에 기록된 단일 단계 측정을 구분한다."
date: "2026-12-29 20:00:00 +0900"
slug: "2026-12-29-mini-diamond-world-model-flow"
tags: ["월드 모델", "Flow Matching", "게임 AI", "오픈 모델"]
---

## 작은 월드 모델 실험

개인 개발자 Rahul Chaube가 12월 29일 추천 피드의 게시물에서 사전 학습 가중치 없이 만든 작은 월드 모델을 소개했다. 연결된 Hugging Face 저장소에는 Mini-DIAMOND라는 이름으로 행동 조건부로 다음 상태를 예측하는 모델이 올라와 있다. 모델 카드는 Rectified Flow Matching 및 Context Noise Augmentation을 사용했다고 설명한다. 공개된 모델 구성과 평가 수치를 직접 비교했다.

## 확인된 파일과 측정값

| 항목 | 공개 저장소 기준 |
|---|---|
| 파라미터 | 12,343,299개 (metrics.json) |
| 가중치 | model.safetensors, 49.4MB, F32 |
| 1단계 검증 PSNR | 36.186 dB |
| 1단계 검증 SSIM | 0.99193 |
| 추론 처리량 | 개발자 측정 135 FPS |
| 공개물 | 모델 코드, 설정, 평가 JSON, 리플레이, 실험 문서 |

모델 카드는 MIT로 표기한다. 학습 데이터 및 외부 의존성의 권리까지 자동으로 증명하는 것은 아니다.

## 팩트 체크: 서로 다른 수치를 섞지 않기

게시물에는 L4 GPU 1장으로 53분 학습, 36.11dB, 50단계 예측이 언급된다. 반면 저장소의 지표는 36.19dB에 해당하는 **1단계** 검증값이며 모델 카드 첫 설명에는 18.5M이라는 별도 숫자도 남아 있다. 모델 메타데이터와 평가 JSON은 약 12.34M으로 일치하므로 이를 파일 기준 수치로 사용한다. 53분과 50단계 예측은 게시자의 주장으로만 구분하며, 장기 예측 정확도와 추론 환경은 이번 확인에서 독립 검증하지 못했다.

## 게임 개발 관점

행동 조건부 월드 모델이 작은 크기로 다음 이미지를 예측한다는 점은 실험적으로 흥미롭다. 다만 단일 단계의 이미지 유사도만으로 게임 상태의 물리적 일관성이나 플레이 가능성을 판단할 수 없다. 장기 예측에서 오차가 누적되는지, 새로운 시작 상태에서 행동 결과가 유지되는지, 기존 시뮬레이터와 비교한 지연 및 자원 사용량을 별도로 평가해야 한다. 실제 다운로드·실행·학습 재현은 수행하지 않았다.

## 출처

- [모델 카드](https://huggingface.co/oncody/mini-world-model-flow)
- [공개 파일 목록](https://huggingface.co/oncody/mini-world-model-flow/tree/main)
- [평가 JSON](https://huggingface.co/oncody/mini-world-model-flow/blob/main/metrics.json)
- [실험 문서](https://huggingface.co/oncody/mini-world-model-flow/blob/main/paper/paper.tex)
- [개발자 공개 게시물](https://x.com/RahulChaube_/status/2137857956276502566)
