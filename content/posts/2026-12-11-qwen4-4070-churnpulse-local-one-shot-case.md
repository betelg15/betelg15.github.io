---
title: "RTX 4070에서 Qwen4로 만든 이탈 분석 앱: 41분 시연이 보여주는 것"
slug: qwen4-4070-churnpulse-local-one-shot-case
date: 2026-12-11T08:20:00+09:00
draft: false
tags: ["Qwen4","Local AI","SaaS"]
summary: "로컬 양자화 모델로 생성한 PostgreSQL 기반 프로토타입과 사람이 추가한 배포 작업을 구분했다."
---

개발자 Sergio Gimeno가 [ChurnPulse 저장소](https://github.com/GodGMN/qwen4-bench)에 로컬 Qwen4로 SaaS 이탈 분석 앱을 만든 단일 사례를 공개했다. 작성자가 밝힌 실행 조건은 RTX 4070 12GB, 시스템 RAM 32GB, IQ3_XXS 양자화와 Tintero다. 한 번의 프롬프트 실행에 41분 29초가 걸렸다고 했지만, 이는 토큰 처리량 측정도 해당 모델이 VRAM 12GB에 전부 올라갔다는 증거도 아니다.

## 생성된 것과 운영에 추가한 것

프로젝트는 React 화면, Express API, PostgreSQL을 사용한다. 이탈 위험도는 별도 학습 모델이 아니라 활동 감소·결제 실패 등 규칙으로 계산해 이유를 화면에 표시한다. 저장소 문서는 생성 이후 Coolify 배포 설정, nginx 경로 연결, 시작 시 마이그레이션, 데모 데이터 갱신 작업을 사람이 추가했다고 설명한다.

[원본 프롬프트](https://github.com/GodGMN/qwen4-bench/blob/main/PROMPT.md)와 산출물을 함께 볼 수 있다는 점이 유용하다. 자신의 환경에서 비교하려면 같은 입력으로 여러 번 실행해 전체 시간, 빌드·테스트 성공률, 사람이 고친 범위를 따로 기록하는 편이 낫다. 한 사례만으로 재현성이나 운영 배포 품질을 보장할 수 없고 공개 저장소라는 이유만으로 코드의 재배포 권한을 단정할 수도 없다.
