---
title: "ComputeSDK 샌드박스 비교: 첫 명령 시간과 OpenCode 타입 검사 완료 시간은 다르다"
date: 2026-12-12T02:40:00+09:00
tags: ["AI 에이전트","샌드박스","벤치마크"]
summary: "12월 11일 DAX 결과는 환경 준비·설치·타입 검사를 합산합니다. 첫 명령 지연과 별도 지표입니다."
draft: false
---

ComputeSDK가 12월 11일 자 샌드박스 DAX 결과를 공개했습니다. 새 환경에서 시스템 패키지와 Node.js를 준비하고, Bun을 받은 뒤 고정된 OpenCode 커밋을 복제합니다. 마지막으로 의존성을 설치하고 타입 검사까지 실행합니다. 단순히 샌드박스에서 첫 명령이 뜨는 속도를 재는 별도 TTI 테스트와는 다른 값입니다.

해당 날짜 공식 표에는 Promigence 31.48초, Isorun 38.63초, Daytona 43.39초, Modal 47.52초로 나왔습니다. 운영하는 코드 에이전트의 작업이 초기화보다 타입 검사나 빌드에 오래 걸린다면, 워크로드 전체 시간과 실패 구간을 함께 보는 편이 낫습니다.

이 값은 ComputeSDK의 해당 날짜 측정입니다. 프로젝트, 실행 리전, 자원 배정, 캐시와 과금 방식이 바뀌면 자사 환경 순위도 바뀔 수 있습니다. 표는 갱신되므로 아래 날짜를 확인하세요.

- [ComputeSDK 샌드박스 결과](https://www.computesdk.com/benchmarks/sandboxes)
- [측정 방법과 지표 정의](https://www.computesdk.com/methodology)
