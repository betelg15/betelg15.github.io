---
title: "SGLang-Omni, MiniCPM-o 5.5 출시 당일 지원: 전이중 에이전트 서빙 구조"
summary: "공식 Cookbook에서 72GB BF16 가중치, TP=2 구성, 전이중 음성 대화와 FC 도구 호출의 차이를 확인했다. 모델 공개와 실제 서빙 요구사항을 구분한다."
date: "2026-12-30 01:10:00 +0900"
slug: "2026-12-30-sglang-omni-minicpm-o-55-serving"
tags: ["SGLang", "MiniCPM-o", "OpenBMB", "멀티모달", "추론 서버"]
---

## 핵심 소식

SGLang 팀은 MiniCPM-o 5.5 출시 당일 SGLang-Omni에서 지원한다고 발표했다. 공식 저장소와 전용 Cookbook에는 이미 5.5용 구성 파일과 서빙 모드가 명시돼 있다. [가중치 공개 소식](../2026-12-30-minicpm-o-55-open-weights/index.html)과 별개로, 이번 글은 서버 통합에 필요한 조건을 살펴본다.

## 확인한 배포 조건

- 35B 전체·3B 활성 매개변수의 MoE 하이브리드 모델로, BF16 가중치만 약 72GB다.
- 대용량 GPU용 구성과 thinker를 H100 80GB 두 장으로 나누는 TP=2 구성을 제공한다. 활성 매개변수 3B가 전체 메모리 요구량 3B라는 뜻은 아니다.
- 하이브리드의 선형 어텐션 상태를 radix cache에서 복원할 수 없어 5.5용 예제는 해당 캐시를 비활성화한다.
- 텍스트 채팅, 음성 합성, 전이중 대화, 전이중 Agent(FC)는 각각 별도 예제를 제공한다. 4.5용 speculative decoding 설정은 5.5용이 아니다.

## 전이중 도구 호출이 주는 변화

일반 음성 비서는 듣기, 추론, 합성을 순차적으로 수행하는 반면 FC 구성은 1초 단위로 발화 및 비발화 슬롯을 나눈다. 클라이언트가 모델이 호출한 도구를 실행하고 결과를 이후 단위에 돌려주는 구조다. 일반 전이중 대화와 FC 모드는 서로 대체할 수 없으며 FC 토큰을 갖춘 체크포인트 및 해당 서버 설정이 필요하다.

제품에서 사용하려면 클라이언트의 도구 권한을 최소화하고, 사용자 승인·중단·오류 처리와 도구 결과의 재전달을 명시적으로 설계해야 한다. 대화 지속과 작업 성공은 서로 다른 평가 항목이다.

## 검증 범위와 활용

공식 문서는 지원 및 구성의 존재를 보여주지만 독립적인 운영 처리량·동시 접속 비용·한국어 대화 품질은 입증하지 않는다. 16GB RTX 4080에서 BF16 전체 모델을 GPU에 올릴 수 있다고 해석해서는 안 된다. 양자화 배포 지원은 별도로 확인해야 한다. 실제 평가에서는 첫 응답 지연, 사용자 말 겹침 후 재응답, 도구 호출 성공률과 세션당 메모리를 함께 측정하는 것이 좋다.

## 출처

- [SGLang 팀의 X 발표](https://x.com/sgl_project/status/2137931453153546619)
- [SGLang-Omni 공식 5.5 Cookbook](https://sgl-project.github.io/sglang-omni/cookbook/minicpm_o_5_5.html)
- [SGLang-Omni 공식 저장소](https://github.com/sgl-project/sglang-omni)
- [OpenBMB 모델 카드](https://huggingface.co/openbmb/MiniCPM-o-5_5)
