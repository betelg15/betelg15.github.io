---
title: "Transformers.js 4.4 공개: 구조화 채팅 응답과 WebGPU 디코딩 개선"
summary: "12월 28일 Transformers.js 4.4.0이 공개됐다. 채팅 답변과 도구 호출 분리, 추론 후 JSON 스키마 적용, 파이프라인별 로딩 환경 설정 및 WebGPU 성능 개선을 정리한다."
date: "2026-12-29 03:50:00 +0900"
slug: "2026-12-29-transformers-js-4-4-structured-output-webgpu"
tags: ["AI", "Transformers.js", "WebGPU", "Hugging Face", "Local AI"]
---

Hugging Face의 JavaScript 모델 실행 라이브러리 Transformers.js가 12월 28일 4.4.0을 배포했다. 브라우저나 Node.js에서 모델을 사용하는 앱이 구조화된 응답을 받거나 여러 모델의 다운로드 환경을 구분하기 쉬워진 업데이트다.

## 채팅 응답을 구조화하는 방식

호환되는 토크나이저에 response_template이 있으면 text-generation 파이프라인의 채팅 결과가 최종 답변인 content, 모델이 반환한 reasoning_content, tool_calls 등으로 나뉜다. 모델마다 다른 출력 표식을 애플리케이션에서 매번 직접 분석해야 하는 부담을 줄이는 기능이다. 스트리밍 파서도 영역별 이벤트를 지원한다.

별도 StructuredOutputProcessor를 쓰면 호환 템플릿에서 모델이 추론을 마친 후에 JSON 스키마 또는 정규식 제약을 적용할 수 있다. 호출마다 프로세서를 새로 만들어야 하며, 생성 토큰 예산은 추론과 답변 모두를 수용하도록 설정해야 한다. 템플릿이 호환되지 않으면 첫 생성 토큰부터 제약이 적용된다. 도구 호출 필드가 구조화됐다고 해서 모델의 요청이 자동으로 안전하거나 올바르게 실행되는 것은 아니므로 애플리케이션의 검증과 실행 권한 제어은 별개로 유지해야 한다.

## 파이프라인별 로딩 설정

이제 각 파이프라인에서 모델 원격 호스트, 경로와 캐시, 로컬·원격 모델 허용 여부, 인증 토큰 등을 지정할 수 있다. Node.js에서 공개 모델의 파이프라인에 hfToken을 null로 지정하면 상속된 Hub 인증 정보를 사용하지 않도록 할 수 있다. 원격 호스트만 바꿀 때 파일시스템 캐시가 호스트별로 자동 분리되는 것은 아니므로, 같은 모델 ID와 리비전에서 서로 다른 파일을 제공한다면 캐시 디렉터리를 분리해야 한다.

## 성능: WebGPU와 CPU 풀링

ONNX Runtime 1.31.1로 업데이트되어 WebGPU의 Gemma 4 26B-A4B MoE 계층 지원과 슬라이딩 윈도우를 넘어선 Flash Attention 동작이 개선됐다. 공식 릴리스의 Chrome/Apple GPU 디코딩 측정 예시는 다음과 같다.

| 모델·시퀀스 길이 | 4.3.2 | 4.4.0 | 변화 |
|---|---:|---:|---:|
| Gemma 3 1B, 2,048 토큰 | 46.6 tok/s | 71.6 tok/s | +54% |
| LFM3 1.7B, 4,096 토큰 | 75.1 tok/s | 105.9 tok/s | +41% |

Node.js의 단일 AMD EPYC 7443P 코어에서 평균 풀링 단계도 7~16배 빨라졌다고 보고했다. 32개 시퀀스, 128 토큰, 384차원 사례는 19.6ms에서 1.3ms로 줄었다. 이는 해당 디코딩·풀링 측정이지 전체 앱의 처리 시간이 같은 비율로 감소한다는 의미는 아니다.

새로 연결된 모델에는 Cohere Transcribe 2.0 및 450M Nano 음성 인식, Gradium Phonon 음성 합성, 10개 유럽 언어 번역용 45M versorMT-EU10이 있다. 실제 앱의 브라우저 및 기기별 메모리, 다운로드 크기, 품질과 속도는 별도 확인이 필요하다.

## 마이그레이션 체크포인트

기존 채팅 UI가 content에 추론이나 도구 호출 문자열까지 들어오는 것을 전제로 작성됐다면 4.4의 구조화 결과를 처리하도록 수정해야 한다. 호환 템플릿과 비호환 템플릿, 생성 중단, 스키마 오류를 각각 테스트하는 것이 좋다. 릴리스 노트는 공식 확인했으나 직접 실행 측정은 하지 않았다.

## 출처

- [개발자 발표](https://x.com/nicodotdev/status/2137611175978467524)
- [공식 4.4.0 릴리스](https://github.com/huggingface/transformers.js/releases/tag/4.4.0)
- [Transformers.js API 문서](https://huggingface.co/docs/transformers.js/en/api/pipelines)
