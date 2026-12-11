---
title: "Lobot에서 팀이 로컬 코딩 에이전트에게 묻는 방식"
date: 2026-12-11T23:50:00+09:00
tags: ["LobeHub","Lobot","코딩 에이전트"]
summary: "채널 호출은 코드가 있는 컴퓨터로 전달된다. LobeHub 2.3.9는 긴 대화의 캐시 상태에 맞춰 요약 경로도 바꾼다."
draft: false
---

[LobeHub의 12월 11일 소개](https://x.com/lobehub/status/2131388066774634788)는 팀 채널에서 구성원의 코딩 에이전트를 멘션해 저장소 관련 질문을 전달하는 Lobot 흐름을 보여 준다. [연결 안내](https://lobehub.com/solutions/remote-control-claude-code)에 따르면 연결한 컴퓨터의 CLI가 실제로 실행되고, 컴퓨터가 오프라인이면 요청은 다시 연결될 때까지 대기한다.

[2.3.8 릴리스](https://github.com/lobehub/lobehub/releases/tag/v2.3.8)는 채널 진행 상황과 작업 컨텍스트를 보강했다. [2.3.9](https://github.com/lobehub/lobehub/releases/tag/v2.3.9)는 긴 대화의 프롬프트 캐시가 만료됐을 때 별도로 선택한 요약 모델을 쓸 수 있게 했다. 요약은 목표·제약·결정·진행 상태 중심이다. 실제 비용 절감폭은 모델과 호출 패턴에 따라 다르다.

팀 채널에서 조회를 편하게 하는 것과 모든 저장소·고객 데이터 공유를 허용하는 것은 별개다. 연결할 작업 디렉터리, 채널의 독자, 요약 모델에 보낼 범위를 먼저 정해야 한다.
