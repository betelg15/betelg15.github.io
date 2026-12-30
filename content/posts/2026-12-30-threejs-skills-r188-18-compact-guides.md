---
title: "Three.js Skills의 r188 대응: 18개 개발 지침과 브라우저 예제 검증"
summary: "CloudAI-X의 커뮤니티 스킬 프로젝트가 12월 22~24일 Three.js r188 대응, 다섯 역할 추가 및 문서 분량 조정을 진행했다. 실제 코드 검증 범위와 게임 품질의 차이를 살펴본다."
date: "2026-12-30 10:40:00 +0900"
slug: "2026-12-30-threejs-skills-r188-18-compact-guides"
tags: ["AI", "Three.js", "WebGPU", "게임 개발", "개발 도구"]
---

## 추천 피드에서 확인한 개발 스킬

12월 말 추천 피드에 등장한 CloudAI-X의 threejs-skills는 Three.js 엔진 자체가 아니라 코딩 에이전트용 문서 모음이다. 공식 프로젝트 저장소의 MIT 라이선스, README 및 최근 변경 기록을 확인했다. 조회 시점 기준 약 5,800개의 별과 704개의 포크가 표시되며 README에는 18개 주제의 스킬이 정리되어 있다.

현재 문서는 Three.js r188, React Three Fiber 9.8, drei 10.7, glTF Transform 4.5를 대상으로 한다. 예제의 기본 렌더러는 WebGL이며, WebGPU와 TSL을 별도 섹션에서 다룬다. 그러므로 이 스킬을 쓴다고 기존 WebGL 애플리케이션이 자동으로 WebGPU로 바뀌지는 않는다.

## 최근 변경사항

- **12월 22일:** r188 API에 맞춰 기존 지침을 갱신하고 WebXR, 화면 라벨, 물리, 오디오, 파일 내보내기 주제 다섯 개를 추가했다.
- **12월 24일:** 18개 스킬의 문서 분량을 줄이는 변경을 적용했다. 후속 커밋은 물리 지침의 상세 내용을 복원하고 주변광 차폐 설정과 WebGPU 포인트 표시 관련 내용을 보완했다.

문서 경량화는 모델 입력에 필요한 양을 줄이려는 작업이지만, 절반으로 줄였다는 커밋 설명을 실제 세션 전체 토큰 비용 50% 절감과 동일시할 수는 없다.

## 검증 범위

유지보수자는 Three.js 0.188.0과 React Three Fiber 9.8.2, drei 10.7.9, glTF Transform CLI 4.5.1 등 지정 패키지를 사용해 예제 API를 확인했다고 밝혔다. 브라우저용 예제를 헤드리스 Chrome으로 실행하고, WebXR은 에뮬레이션 환경에서 시험했으며, 내보낸 파일을 다시 불러오는 검사도 수행했다고 기술한다. 이는 저장소 자체의 검증 설명이다. 모든 사용자의 브라우저와 GPU, 실제 VR 기기에서 같은 결과가 나온다는 의미는 아니다.

## 게임 제작 관점

코딩 에이전트가 학습한 오래된 API와 실제 프로젝트의 최신 라이브러리 간 차이는 실행 오류나 불필요한 수정의 원인이 될 수 있다. 이 도구는 그런 차이를 좁히기 위한 버전별 참고 자료로 활용할 수 있다. 도입할 때는 프로젝트의 실제 Three.js 버전과 먼저 일치하는지 확인하고, 같은 장면에서 로딩 성공 여부, 콘솔 오류, 프레임 시간 및 GPU 메모리, 사람이 추가로 수정하는 횟수를 비교하는 것이 적절하다. 문서의 예제 통과와 최종 게임의 재미 및 성능은 서로 다른 평가 대상이다. 이번 조사에서는 스킬을 설치하거나 실행하지 않았다.

## 출처

- [X 추천 피드의 게임 개발 도구 소개](https://x.com/runehuntersgame/status/2138047421330374780)
- [CloudAI-X Three.js Skills 공식 저장소](https://github.com/CloudAI-X/threejs-skills)
- [12월 22일 주제 5개 추가](https://github.com/CloudAI-X/threejs-skills/commit/208aaaf983468db1eb9d110ad3cb53afbd0039eb)
- [12월 24일 문서 경량화](https://github.com/CloudAI-X/threejs-skills/commit/2c55717e729b93b482b9e194752752a2a3f24533)
- [12월 24일 후속 보완](https://github.com/CloudAI-X/threejs-skills/commit/9dd1234d3a3bbc23be6d0d46bce63c2962b940c6)
