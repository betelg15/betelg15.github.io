---
title: "inferd 0.7.3: 여러 에이전트가 쓰는 Mac 서버의 문맥 복원 수정"
slug: inferd-073-agent-snapshot-resume-qwen4
date: 2026-12-11T09:00:00+09:00
draft: false
tags: ["Local AI","Apple Silicon","Inference"]
summary: "384개 동시 요청 벤치마크와 장시간 구동 서버의 스냅샷 복원 개선을 구분했다."
---

한 Mac Studio에서 384개 에이전트를 동시에 돌렸다는 소식은 [inferd 저장소](https://github.com/Incept5-AI/inferd)의 짧은 문맥을 사용하는 동시 추론 실험이다. 프로젝트는 M5 Ultra에서 각각 4K 문맥을 가진 384개 요청의 합산 3,288토큰/초를 보고했다. 이것은 에이전트 384개가 각자 목표를 수행했다는 평가나 한 요청의 출력 속도가 아니다.

## 운영에서 더 중요한 수정

[inferd 0.7.3 릴리스](https://github.com/Incept5-AI/inferd/releases/tag/v0.7.3)는 오래 켜 둔 Mac 서버에서 이전 실행이 남긴 스냅샷이 쌓이면, 일부 에이전트의 재개 지점이 사라져 전체 문맥을 다시 읽던 문제를 수정했다. 작성자 실험의 M5 Pro Mac mini, 16개 요청·4K 조건에서 복원 성공은 라운드당 7~9개에서 16개로 늘었고 첫 토큰까지 걸리는 중앙값은 6~8초에서 1.1초로 줄었다. 새로 시작한 서버는 기존에도 이 문제의 영향을 받지 않았다.

같은 버전은 SSD에 n-gram 테이블을 둔 Mac의 Qwen4 추측 디코딩도 복구했다. Mac 배포 파일은 macOS 27용이며 DGX Spark는 별도 배포 파일이다. 반면 GLM-5.3, GLM-5.3-Flash 등 일부 모델은 이 릴리스부터 지원에서 빠졌다. [공식 벤치마크](https://inferd.incept5.ai/benchmarks.html)를 비교할 때는 문맥 길이, 정밀도, 배치 크기와 새 서버인지 여부를 맞춰야 한다.
