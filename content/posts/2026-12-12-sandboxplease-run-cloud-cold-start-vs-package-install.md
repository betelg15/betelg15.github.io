---
title: "SandboxPlease의 Run Cloud 비교, 첫 명령과 설치 지연은 달랐다"
date: 2026-12-12T00:10:00+09:00
tags: ["Agent Infrastructure","Benchmark"]
summary: "비교 사이트는 벨기에 pip 설치·import 1,064ms를 보고했지만, 첫 명령까지는 약 5초였다고 설명합니다."
draft: false
---

## 무엇을 측정했나

SandboxPlease가 12월 11일 벤치마크에 Run Cloud를 추가했다고 발표했습니다. 운영자의 12월 7일 벨기에 측정에서 표준 패키지 설치와 import는 Run Cloud 1,064ms, Freestyle 1,291ms, Boxd 1,390ms였습니다. 반면 Run Cloud는 첫 명령까지 약 5초가 걸렸다고 운영자가 별도로 설명했습니다. 두 값은 같은 구간을 잰 수치가 아닙니다.

## 선택할 때 볼 지표

코딩 에이전트가 짧은 검사마다 새 환경을 띄운다면 전체 대기시간에 콜드 스타트가 크게 반영될 수 있습니다. 같은 환경을 여러 호출에 재사용한다면 패키지 설치 또는 명령 반복 시간의 비중이 커집니다. 비교에선 환경 생성, 첫 명령, 실제 작업 종료를 따로 기록하는 편이 좋습니다.

이 숫자는 특정 날짜·지역의 비교 운영자 측정입니다. 서울 리전, 동시 실행, 요금 또는 가용성까지 입증하지는 않습니다.

- [SandboxPlease 공개 비교표](https://sandboxplease.com/benchmarks)
- [비교 운영자의 Run Cloud 발표](https://x.com/sandboxpls/status/2131313094114660723)
