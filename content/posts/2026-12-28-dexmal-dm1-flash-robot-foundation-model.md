---
title: "Dexmal DM1-Flash 공개: 5B 로봇 모델의 추론과 정밀 조작 성능"
summary: "12월 28일 발표된 DM1-Flash의 실제 로봇 평가와 시뮬레이션 결과를 구분한다. vLLM-Omni 당일 지원 발표와 실제 하드웨어 검증 범위도 살펴본다."
date: "2026-12-28 18:30:00 +0900"
slug: "2026-12-28-dexmal-dm1-flash-robot-foundation-model"
tags: ["AI", "Robotics", "VLA", "Dexmal", "vLLM"]
---

## 무엇이 공개됐나

Dexmal은 12월 28일 [OpenDM 공식 저장소](https://github.com/dexmal/opendm)에 5B 파라미터 로봇 기반 모델 DM1-Flash를 출시했다고 기록했다. 물체를 조작하는 동작과 언어 기반 판단을 하나의 모델에서 다루며, 명시적 추론을 거치는 모드와 직접 동작을 산출하는 모드를 구분한다. [vLLM 프로젝트의 X 발표](https://x.com/vllm_project/status/2137474432440713387)는 vLLM-Omni 당일 지원 및 x86-64·Arm64 이미지 제공도 소개했다.

## 개발사가 공개한 평가

- RoboChallenge Zero: 실물 로봇 8개 과제에서 DM1-Flash 성공률 35.0%, 평균 시간 166.13초를 보고했다. 비교표의 GPT-6.3 Astra는 70.0%, 754.35초다. 속도와 성공률을 함께 봐야 한다.
- RoboDojo-Sim: 42개 시뮬레이션 과제의 제로샷 결과는 점수 44.41, 성공률 35.03%다. 점수와 성공률은 별도 지표다.
- LIBERO-PRO: 40개 과제와 5종 변형으로 구성된 총 10,000개 에피소드 평가에서 제로샷 성공률 75.14%를 보고했다. 비교 정책 중에는 해당 벤치마크에 맞춰 미세조정한 모델도 있다.

출처는 [개발사 공개 벤치마크](https://github.com/dexmal/opendm#benchmark-results)다. 서로 다른 평가 환경의 성공률을 합산하거나 조립·가정 작업 전체에 일반화해서는 안 된다. 영상 시연 역시 양산 환경의 반복 신뢰성을 입증하는 것은 아니다.

## 배포와 공개 범위

OpenDM 문서는 별도 추론 프레임워크 Dexinf를 소개하고 RTX 4090에서 예제를 시험했다고 설명한다. H100은 현 릴리스에서 GPU 인식만 확인했다. RTX 4080 16GB에서의 동작이나 메모리 사용량은 확인되지 않았다. vLLM-Omni의 별도 지원은 X의 공식 발표로 확인되며, 살펴본 [지원 모델 문서](https://docs.vllm.ai/projects/vllm-omni/en/latest/models/supported_models/)에서는 DM1-Flash 항목을 아직 찾지 못했다. 이미지 버전이나 해당 구성에서의 처리량은 별도 확인이 필요하다.

저장소에는 Apache 2.0 라이선스와 가중치 링크가 표시돼 있다. DM1-Flash 지도 미세조정 코드는 후속 공개 예정이라고 명시돼 있으며, 가중치·외부 구성 요소별 조건은 별도로 확인해야 한다.

## 의미

로봇 연구에서 성공한 동작만 확인하는 것보다 실패와 완료율, 재시도 비용을 함께 관찰하는 것이 중요하다. 비교 결과는 모델 크기와 성공률·시간 사이의 절충점을 보여 주는 연구 자료다. 실제 현장 자동화에는 별도의 안전 검증, 물리적 제한, 작업 환경별 적합성 평가가 필요하다.

- [OpenDM 공식 저장소](https://github.com/dexmal/opendm)
- [vLLM-Omni 공식 프로젝트](https://github.com/vllm-project/vllm-omni)

*2026년 12월 28일 공개 자료 기준. 독립 실기기 검증이나 설치를 수행한 것은 아니다.*
