---
title: "LocalMaxxer 0.3.0: 8GB GPU에서 DeepSeek V4.1 Flash를 실행한다는 주장의 조건"
summary: "12월 26일 LocalMaxxer는 작은 추측 디코딩 모델과 SSD 오프로딩을 개선했다. 최대 30토큰/초는 Turbo 코드 생성 조건의 개발자 측 수치이며, 모델 저장 공간과 정확도 손실을 구분해야 한다."
date: "2026-12-28 11:10:00 +0900"
slug: "2026-12-28-localmaxxer-030-deepseek-ssd-turbo"
tags: ["AI", "Local LLM", "DeepSeek", "Inference", "SSD"]
---

## 릴리스 확인

LocalMaxxer v0.3.0이 12월 26일 GitHub에 공개됐다. X에서 본 DeepSeek V4.1 Flash의 추측 디코딩 보조 모델 축소 주장을 공식 릴리스 및 README와 대조했다.

개발자는 8GB GPU와 16GB 시스템 RAM을 갖춘 Windows·Linux PC에서 DeepSeek V4.1 Flash를 실행할 수 있다고 밝혔다. 다만 전체 가중치가 GPU 메모리에 들어간다는 뜻은 아니다. 자주 사용하는 전문가 가중치를 GPU·RAM에 유지하고 그 외를 SSD에서 읽는 방식이며, 공개 설명의 양자화 모델 다운로드 크기는 약 235.9GB다.

## 성능 수치의 조건

| 구분 | 개발자가 제시한 수치 |
|---|---|
| 추측 디코딩 보조 모델 크기 | 약 8GB → 2GB |
| DeepSeek Turbo 최대 | 코드·웹 페이지 생성에서 30토큰/초 |
| DeepSeek Turbo 일반 | 15~20토큰/초 |
| Turbo 끔 | NVMe 사용 1~3토큰/초 |
| Qwen4 35B-A3B | 8GB GPU에서 최대 100토큰/초 주장 |

Turbo는 작은 보조 모델이 후보 토큰을 예측하도록 하여 후속 계산을 줄이는 방식이다. 하지만 릴리스 설명에서 Turbo 품질은 아직 검증 중이라고 명시했다. 1비트 모델에서 95%라는 정확도 주장의 평가 데이터·지표·기준 모델은 공개 설명만으로 확인되지 않았다. 따라서 원 모델의 품질 95%를 모든 작업에서 유지한다고 해석할 수 없다.

## Mac 지원과 주의사항

이번 버전은 Apple Silicon M1 이후 Mac도 지원한다. 공식 문서에서 Mac mini M4 16GB의 Qwen4 코드 생성 약 40토큰/초를 제시하지만, DeepSeek V4.1 Flash 실행은 아직 Mac에서 지원하지 않는다. 메모리가 부족한 환경에 맞춘 Qwen4 양자화 파일도 수십 GB의 저장 공간이 필요하다. 앱 및 모델의 출처와 라이선스를 확인하고 OS의 보안 경고를 무시하지 않는 것이 중요하다.

## 실제 성능 검증 방법

SSD 스트리밍은 디스크 읽기량, 캐시 적중률 및 사용량에 따라 편차가 크다. 단일 짧은 코드 생성에서 나온 최고 속도와 긴 문맥·다단계 에이전트 작업의 처리 시간은 다르다. 같은 모델 및 양자화 파일에서 Turbo 사용 여부를 바꿔 입력 길이별 첫 토큰까지 시간, 출력 토큰/초 분포, 메모리·디스크 사용량, 생성 코드의 테스트 통과율을 함께 측정해야 한다.

공개된 수치와 기능을 확인했으며 직접 설치하거나 해당 장비에서 재현한 것은 아니다.

## 출처

- [LocalMaxxer v0.3.0 변경 내역](https://github.com/LocalMaxxer/LocalMaxxer/releases/tag/v0.3.0)
- [LocalMaxxer 공식 저장소 및 모델별 조건](https://github.com/LocalMaxxer/LocalMaxxer)
- [X에서 발견한 소개](https://x.com/lemonDefi1/status/2137358328372113625)
