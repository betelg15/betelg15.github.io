---
title: "MedGemma 2 LiteRT-LM: 온디바이스 의료 AI 개발용 모델의 사양과 한계"
summary: "Google의 12월 17일 갱신 문서에서 E4B 양자화 모델의 약 4~5GB 활성 메모리, 지원 플랫폼과 의료 검증 제한을 확인합니다."
date: "2026-12-23 00:30:00 +0900"
slug: 2026-12-23-medgemma2-litert-edge-model
tags: [Edge AI, LiteRT, Healthcare AI]
---

Google은 12월 3일 MedGemma 2를 발표했고, 12월 17일 갱신된 LiteRT-LM 개발 문서에서 소형 E4B 모델의 로컬 실행 사양을 안내한다. 의료 소프트웨어 개발 및 검증을 위한 기반 모델이지, 개인의 질병을 진단하는 완성된 의료기기가 아니다.

## LiteRT-LM E4B의 공개 사양

| 항목 | 공식 문서 기준 |
| --- | --- |
| 모델 | Gemma 4 기반 E4B |
| 입력 | 텍스트, 이미지, 녹음된 오디오 |
| 압축 | INT4/INT8 혼합 정밀도 |
| 다운로드 | 4.69GB |
| 활성 메모리 | 약 4~5GB |
| 권장 장치 | 독립 GPU 8GB 이상 또는 통합 메모리 시스템 12GB 이상 |
| 문맥 길이 | 권장 8,192 토큰, LiteRT-LM 최대 설정 32,768 토큰 |

활성 메모리 수치와 시스템 전체 필요 메모리는 다르다. 문서상 모바일·데스크톱·웹을 지원하지만 브라우저 WebGPU는 초기 프리뷰이며, 26B MoE 모델의 워크스테이션 LiteRT-LM 지원은 검토 중이다. E4B의 아키텍처 최대 문맥 128K와 현재 런타임 설정 한도도 구분해야 한다.

## 개발 및 검증 관점

로컬 실행 자체는 민감한 문서가 외부 서버로 전송되는 범위를 줄이는 데 도움이 될 수 있다. 그러나 앱의 로그, 저장소, 외부 도구 연결까지 자동으로 안전해지는 것은 아니다. 양자화 후 결과는 원본 모델과 달라질 수 있고, 접근 권한 및 데이터 처리 경로도 별도로 검증해야 한다.

Google 모델 카드가 명시하듯 출력은 독립 검증이 필요하며, 진단이나 치료·환자 관리 판단에 직접 사용하지 않도록 되어 있다. 또한 모델에 상시 마이크 녹음 기능이 포함된 것은 아니다. 실제 기기 성능을 직접 시험하지 않았으며, 이 글은 개발 문서의 사양 분석이다.

## 출처

- [Google AI Edge LiteRT-LM 개발 문서 (12월 17일 갱신)](https://developers.google.com/edge/litert-lm/models/medgemma-2)
- [MedGemma 2 모델 카드: 사용 목적 및 제한](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)
