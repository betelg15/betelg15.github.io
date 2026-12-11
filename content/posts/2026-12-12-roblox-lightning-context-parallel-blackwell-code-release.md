---
title: "Roblox Lightning Context Parallel 코드 공개: B200 여러 장의 어텐션 통신을 커널에 통합"
date: 2026-12-12T05:12:00+09:00
tags: ["GPU","Blackwell","FlashAttention"]
summary: "MIT 공개 구현은 2·4·8장 B200에서 비교군 대비 커널 기하평균 1.12·1.23·1.39배를 보고했다."
draft: false
---

Roblox 연구팀이 Lightning Context Parallel(LCP)의 코드를 MIT 라이선스로 공개했다. 긴 시퀀스를 여러 GPU로 나눠 추론할 때, 장치 간 통신과 FlashAttention‑4 기반 연산을 가능한 한 겹쳐 실행하는 구현이다. 논문 소개는 앞서 나왔고, 이번에는 재현에 사용할 저장소가 열렸다.

## 수치가 말하는 범위

연구팀은 2·4·8장의 NVIDIA B200에서, 테스트한 오픈소스 라이브러리 13개 중 가장 빠른 비교군에 비해 커널 속도 기하평균이 각각 **1.12배·1.23배·1.39배**였다고 보고했다. 커널 시험에는 1,350 MHz 고정 클럭을 썼다. 별도 엔드투엔드 시험도 있지만 이 배율 자체는 서비스 전체 처리량이나 대기 시간 개선율이 아니다.

## 통합할 때

코드는 Blackwell **SM100** 추론을 대상으로 하며, README에 공개된 인터페이스는 배치 크기 1과 BF16/FP16 등의 조건을 명시한다. 같은 Blackwell 브랜드라도 다른 GPU에 수치를 그대로 대입하면 안 된다. 긴 비디오·이미지·LLM 프리필을 운영한다면 토폴로지와 헤드 구성별로 통신량과 실제 요청 지연이 같이 개선되는지 보는 편이 좋다.

- [Roblox 공식 코드](https://github.com/Roblox/lightning-context-parallel)
- [연구팀 프로젝트 페이지](https://a-r-r-o-w.github.io/lightning-context-parallel/)
- [코드 공개 게시물](https://x.com/aryanvs_/status/2131228318771126614)
