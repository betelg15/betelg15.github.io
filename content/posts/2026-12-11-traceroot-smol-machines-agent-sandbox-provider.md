---
title: "Traceroot에 smol machines 연결: 에이전트 실행 환경과 추적을 분리한다"
slug: "traceroot-smol-machines-agent-sandbox-provider"
date: 2026-12-11T05:00:00+09:00
draft: false
tags: ["AI 인프라","Traceroot","샌드박스"]
summary: "샌드박스 실행 위치, Docker Compose 제약, 세션 수명을 구분합니다."
---

[smol machines 통합 문서](https://www.smolmachines.com/docs/integrations/traceroot)는 Traceroot의 에이전트 샌드박스를 smol cloud나 로컬 엔진에서 실행할 수 있다고 설명합니다. 통합 코드는 Traceroot 에이전트 서비스에서 smolmachines Node SDK 1.36.1을 고정해 사용합니다.

## 배포 방식에 따라 실행 위치가 달라집니다

제공되는 Docker Compose 구성은 클라우드 실행만 지원합니다. 로컬 엔진을 쓰려면 에이전트 서비스를 직접 실행하는 경로를 봐야 합니다. 클라우드 기기는 문서상 15분간 유휴 상태이면 정지되고 24시간 후 삭제됩니다. 정지 상태의 디스크는 삭제 전까지 과금과 머신 한도에 포함될 수 있습니다.

에이전트 개선을 비교한다면 같은 입력과 초기 상태를 사용하고, 모델·프롬프트·샌드박스 가운데 한 가지만 바꾸는 편이 좋습니다. 무엇이 결과를 바꿨는지 추적하려면 실행 버전과 실패 원인을 기록하고, 비교에 필요한 산출물은 임시 VM의 수명에만 맡기지 마세요. [발표](https://x.com/smolmachines/status/2131082941833056576)의 분기 벤치마킹 아이디어와 실제 배포 기본 동작은 구분할 필요가 있습니다.
