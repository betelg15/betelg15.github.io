---
title: "AMD, GPU 병목을 찾는 rocprofiler PC Sampling 에이전트 스킬 소개"
date: "2026-12-30 04:30:00 +0900"
slug: "2026-12-30-amd-agent-skill-rocprofiler-pc-sampling"
summary: "AMD가 코딩 에이전트용 PC Sampling 스킬을 소개했다. 공식 SKILL.md와 ROCprofiler-SDK 문서를 비교해 수집 데이터, 지원 GPU, beta 안정성 제약과 프로파일링 결과 해석 방법을 정리했다."
tags: ["AMD", "ROCm", "AI 에이전트", "프로파일링", "GPU 최적화"]
---

AMD의 공식 AI 계정이 GPU 커널에서 시간을 많이 소비하는 위치를 찾아주는 코딩 에이전트 스킬을 소개했다. 공식 저장소에 있는 rocprofiler-pc-sampling의 문서와 ROCprofiler-SDK의 하드웨어 지원 및 제약을 확인했다. 기존 PC sampling 기법 자체가 이번에 처음 등장한 것은 아니며, 새 소식은 이를 에이전트가 활용할 수 있는 형태의 스킬이다.

## 1. 스킬이 하는 일

프로그램 카운터(PC)를 실행 중에 표본으로 수집해 어떤 GPU 명령어에 샘플이 집중되는지 조사한다. AMD 스킬은 환경 점검, 프로파일링 데이터 수집, 포함된 분석 스크립트로 주요 위치와 정체 원인 요약 등의 절차를 설명한다. 디버그 심볼과 최적화된 빌드를 함께 사용해야 소스 줄과 대표적인 실행 특성을 연결할 수 있다.

공식 문서는 두 가지 수집 방식과 출력 제약을 구분한다. JSON·CSV를 지원하며 기본 rocpd 형식에는 PC sampling 결과가 포함되지 않는다. 데이터 해석은 실제 커널 실행 시점과 연결해야 한다. 수집 표본이 적으면 결과가 충분하지 않을 수 있고, host-trap 방식은 실제 원인 명령어 주변에 표본이 기록될 수 있다. 많이 표본으로 잡힌 위치가 반드시 수정 가능하거나 비효율적이라는 뜻은 아니다.

## 2. 지원 GPU와 안정성 조건

| GPU 계열 | Host-trap | Stochastic |
|---|---|---|
| MI210·MI250·MI250X (CDNA2) | 지원 | 미지원 |
| MI300A·MI300X·MI325X (CDNA3) | 지원 | 지원 |
| MI350P·MI350X·MI355X (CDNA4) | 지원 | 지원 |

이는 ROCprofiler-SDK 1.4.2 공식 문서의 Instinct 지원표이고, ROCm 설치 및 펌웨어 상태 등에 따라 실제 설정 가능 여부가 달라진다. MI100은 필요한 하드웨어 지원이 없는 것으로 설명된다. 다른 Radeon GPU나 NVIDIA RTX에서 동작하는 것을 뜻하지 않는다.

**PC sampling은 아직 베타다.** AMD 공식 API 문서는 시스템 안정성·성능에 영향을 주거나 장치가 멈출 수 있음을 경고한다. 따라서 운영 환경에서 무작정 실행하는 도구가 아니라 안전한 별도 평가 환경에서 지원 상태와 안정성을 확인해야 한다. 이번 조사에서는 설치하거나 실행하지 않았다.

## 3. 에이전트 기반 최적화의 실용적인 평가 기준

에이전트가 병목 후보를 안내하는 것과 실제 소프트웨어가 개선되는 것은 별개의 성과다. 이미 승인된 테스트 환경에 대해 동일한 업무 부하를 사용하고, 수정 전후 처리 시간·출력 정합성·메모리 사용량을 측정하는 것이 중요하다. PC sampling은 그중 원인을 추정하는 자료가 될 수 있다. 이번 공개 문서에 이 스킬을 사용한 독립적인 성능 개선률은 제시되지 않았다.

## 출처

- [AMD 공식 rocprofiler-pc-sampling SKILL.md](https://github.com/amd/skills/blob/main/skills/rocprofiler-pc-sampling/SKILL.md)
- [ROCm SDK 1.4.2 지원 GPU 및 PC sampling 공식 문서](https://rocm.docs.amd.com/projects/rocprofiler-sdk/en/docs-10.2.0/how-to/using-pc-sampling.html)
- [PC sampling 공식 안정성 경고](https://rocm.docs.amd.com/projects/rocprofiler-sdk/en/latest/api-reference/pc_sampling.html)
- [AMD 공개 X 발표](https://x.com/AIatAMD/status/2137941798429261979)

확인 시각: 2026-12-30 04:30 KST. 공개 문서 기반 조사이며 실제 구동과 성능 재현은 수행하지 않았다.
