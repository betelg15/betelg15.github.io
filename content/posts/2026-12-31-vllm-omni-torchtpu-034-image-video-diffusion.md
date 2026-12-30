---
title: "vLLM-Omni TorchTPU 0.34.0: 이미지·영상 확산 모델의 Ironwood 지원"
summary: "Google과 Inferact가 vLLM-Omni용 Cloud TPU 백엔드를 공개했다. 공식 릴리스와 지원 모델 표에서 검증 범위, 단일 호스트 한계, 최초 요청 컴파일 비용을 구분한다."
date: "2026-12-31 05:40:00 +0900"
slug: "2026-12-31-vllm-omni-torchtpu-034-image-video-diffusion"
tags: ["AI", "vLLM", "TPU", "Diffusion", "Inference"]
---

## 무엇이 공개됐나

[vLLM의 X 발표](https://x.com/vllm_project/status/2138366965593088481)는 한국 시간 12월 31일 05:09에 Cloud TPU용 vLLM-Omni 백엔드를 소개했다. [Google·Inferact 공동 공식 발표](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu)는 12월 30일자로 패키지 버전 0.34.0을 명시한다.

기존 확산 모델의 파이프라인과 스케줄러를 유지하고 가속기에 맞는 계층을 별도 플러그인으로 제공한다. 이번 발표에서는 Cloud TPU v7x(Ironwood)의 이미지 생성 및 영상 생성 모델 지원이 주요 내용이다. 본 글은 시각 생성 서빙 범위에 초점을 맞춘다.

## 지원 범위와 검증 수준

[공식 모델 지원표](https://github.com/vllm-project/vllm-omni-torchtpu/blob/main/docs/supported_models.md)에서는 코드 변경 단위의 자동 테스트, 정기 테스트 및 다중 장치 검증을 따로 표시한다.

| 모델 예시 | 검증 범위 |
| --- | --- |
| FLUX.1 schnell | PR 및 nightly |
| FLUX.1 dev | nightly, 다중 장치 |
| Qwen-Image-Edit | PR 및 nightly |
| Qwen-Image-Edit-2511 | nightly |
| Wan 2.1 T2V 1.3B | PR, 다중 장치 |
| Wan 2.2 TI2V 5B | nightly |

전체 모델이 동일한 테스트 조건을 통과했다는 뜻은 아니다. 예제 설정이 문서에 존재하는 경우에도 테스트 과정에서 해당 예제 명령 자체를 실행하는 것과는 다르다고 지원표에 명시되어 있다.

## 서버 운영에 영향을 주는 조건

첫 릴리스는 Python 3.12와 같은 버전의 TorchTPU 런타임을 요구한다. 단일 v7x 호스트에서 최대 8개 장치로 처리 규모를 확장할 수 있다고 발표했지만 여러 호스트를 연결한 서빙은 아직 지원하지 않는다. 이전 TPU v6e용 확산 서빙과 FP8은 향후 작업에 해당한다.

새로운 영상 크기, 프레임 수 또는 추론 단계 수에 따라 첫 요청에서 컴파일이 일어날 수 있다. 그러므로 처리 지연 시간은 첫 요청과 이후 요청을 구분해야 한다. 자동 테스트 결과를 곧바로 실서비스의 일정한 응답 시간으로 간주해서도 안 된다.

## AI 제품의 인프라 선택에 주는 의미

기존 이미지 생성 서비스와 동일한 애플리케이션 계층을 활용할 수 있다면 장치별 모델 코드 관리 부담을 줄일 여지가 있다. 하지만 하드웨어마다 동일한 가격, 품질 또는 실행 시간이 보장되는 것은 아니다. 서빙 환경의 선택지를 평가하려면 같은 모델 체크포인트와 동일 해상도·생성 조건으로 다음 지표를 비교할 필요가 있다.

- 최초 요청 응답 시간과 준비 후 응답 시간
- 결과 이미지의 품질 및 실패율
- 동시에 처리할 수 있는 작업 수와 결과당 비용

이번 발표 자료에는 모든 GPU 대비 동일 조건의 가격·성능 비교 결과가 공개되어 있지 않다. 별도 실측 없이 TPU가 반드시 더 저렴하거나 빠르다고 결론 내릴 수 없다.

## 출처

- [vLLM 공식 X 발표](https://x.com/vllm_project/status/2138366965593088481)
- [Google·Inferact 공식 릴리스 소개](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu)
- [vLLM-Omni TorchTPU 공개 저장소](https://github.com/vllm-project/vllm-omni-torchtpu)
- [공식 지원 모델 및 테스트 범위](https://github.com/vllm-project/vllm-omni-torchtpu/blob/main/docs/supported_models.md)
