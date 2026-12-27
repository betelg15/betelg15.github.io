---
title: "MiaAI NemoChonk Engine: 422B Mistral 5 Flash를 DGX Spark 2대·4대로 나누어 추론한다"
summary: "커뮤니티 추론 엔진의 공개 README는 3.5비트 파생 모델과 원본 계열의 다중 Spark 실행을 구분해 보고한다. 12월 26일 변경 기록에는 Anthropic 호환 API도 추가됐다."
date: "2026-12-28 08:30:00 +0900"
slug: "2026-12-28-miaai-nemochonk-engine-multi-spark"
tags: ["AI", "Mistral", "NVIDIA", "Inference", "Open Source"]
---

MiaAI-Lab이 공개한 NemoChonk Engine은 Mistral의 5 Nano(95B-A7B)와 5 Flash(422B-A24B) 계열을 대상으로 하는 C/C++ 및 CUDA 기반의 모델 특화 추론 엔진이다. Apache 2.0 엔진 소스와 별개로 모델·토크나이저는 각각의 라이선스를 확인해야 한다. 지금 공개된 README는 Nano의 단일 GPU 실행뿐 아니라 DGX Spark 여러 대에 Flash의 연산을 분배하는 실행 모드까지 설명한다.

## 두 대와 네 대는 같은 설정이 아니다

| 구성 | 가중치 | 최대 동시 슬롯 | 공유 캐시 토큰 | 단일 생성 속도 |
|---|---|---:|---:|---:|
| Spark 2대 | FITQ-2 3.5bpw | 4 | 164만 | 50.2 tok/s |
| Spark 4대 | FITQ-2 3.5bpw | 16 | 596만 | 78.0 tok/s |
| Spark 4대 | 원본 계열 MXFP8/MXFP4 | 16 | 360만 | 62.3 tok/s |

표는 개발자 공개 측정이며 듀얼 레일 ConnectX-7 RoCE v2로 연결된 DGX Spark(GB10) 조건이다. 2대 3.5비트 구성의 가중치는 약 170GiB, 4대 원본 계열은 약 241GiB라고 문서가 설명한다. 네 대에서 원본 계열 모델을 구동한 경우 한 장치당 최대 약 101.53GiB의 상주 메모리가 보고됐다. 일반적인 데스크톱 GPU 한 장에서 이 수치가 재현된다는 뜻은 아니다.

Flash의 세션별 최대 문맥은 1,048,576토큰이지만 여러 요청이 하나의 캐시 풀을 공유한다. 예를 들어 2대 구성에서 네 요청 모두가 동시에 100만 토큰을 유지할 수 있다는 의미는 아니다.

## 12월 26일 v1.04 변경 기록

프로젝트의 변경 기록에는 Anthropic 호환 메시지 API, 스트리밍·도구 호출, OpenAI 방식 중단 문자열, 추론 토큰 예산 등이 들어 있다. 직접 답변 모드에서도 대화 앞부분을 재사용하도록 캐시 처리 방법을 바꾸었으며 CPU에서 실행할 수 있는 호스트 테스트도 추가했다. GitHub Releases 페이지에는 별도 패키지 릴리스가 표시되지 않아, 이 버전은 저장소 변경 기록 기준이다.

## 개발자 관점에서 확인할 것

네 대의 3.5비트 구성은 16개 동시 생성에서 합계 317.7 tok/s로 보고됐지만 개별 요청은 약 20.7 tok/s다. 단일 생성과 합산 처리량은 별개다. 32K 입력 처리 역시 같은 문서에서 네 대 원본 계열 약 3,097 tok/s, 3.5비트 약 6,205 tok/s로 차이가 있다. 모델 압축 및 연산 경로 변경이 실제 코드 정확도, 도구 호출 성공률, 장시간 서비스 및 지연에 미치는 영향을 별도로 확인해야 한다. 일부 사례에서 3D 코딩 결과가 더 좋았다는 소셜 후기는 공식 모델 정확도 순위나 독립 비교 평가가 아니다.

## 확인 자료

- [MiaAI-Lab NemoChonk Engine README](https://github.com/MiaAI-Lab/NemoChonk-Engine)
- [프로젝트 변경 기록](https://github.com/MiaAI-Lab/NemoChonk-Engine/blob/main/CHANGELOG.md)
- [Mistral의 공식 NemoChonk Preview vLLM 포크](https://github.com/mistral/Mistral5-NemoChonk-Preview)
