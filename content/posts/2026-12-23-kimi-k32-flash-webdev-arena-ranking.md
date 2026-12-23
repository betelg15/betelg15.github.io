---
title: "Kimi K3.2 Flash Max, WebDev Arena 5위: 공식 점수와 공개 가중치 상태 확인"
summary: "12월 21일 평가표는 176개 모델 중 5위, 1776점으로 표시한다. SNS의 1176점·오픈 가중치 주장과 공식 모델 페이지의 표기가 달라 구분했다."
date: "2026-12-23 09:07:00 +0900"
slug: "2026-12-23-kimi-k32-flash-webdev-arena-ranking"
tags: [LLM, Benchmark, Kimi, WebDev]
---

Moonshot의 Kimi K3.2 Flash가 사용자 비교 평가에서 상위권에 올랐다. [Arena 업데이트 기록](https://arena.ai/company/leaderboard-changelog)은 12월 21일 Max 추론 설정의 모델이 Agent Arena Index와 Code Arena WebDev에 추가되었다고 안내한다. 다만 SNS 게시물에서 소개한 점수와 공개 라이선스 표기는 현재 평가 페이지와 일치하지 않는다.

## 공식 평가 페이지에서 확인한 수치

12월 21일 업데이트로 표시된 [Code Arena WebDev 모델 상세](https://arena.ai/leaderboard/code/webdev/models/kimi-k3.2-flash-max-fgpl)의 전체 순위는 176개 모델 중 5위다. 평점은 1,776(±19), 투표는 1,323건이며 순위의 불확실성 범위는 4~13위로 표시된다. 따라서 특정 한 모델보다 확실히 우수하다고 하기는 어렵다.

세부 분야에서는 시뮬레이션 4위, 게임 5위, React 5위인 반면 HTML은 15위였다. 모델마다 분야별 비교 결과가 다르다는 점이 중요하다. SNS의 1,176점 표기는 이 공식 페이지의 1,776점과 다르므로 여기서는 공식 상세표 값을 사용한다. 자료의 불일치 원인은 확인되지 않았다.

## 가격과 공개 가중치는 별도로 확인해야 한다

평가 상세 페이지의 작업당 중앙값 비용은 0.30달러, 전체 비교 중앙값은 3.08달러로 표시됐다. 이는 평가 환경의 비용 지표이며 실제 서비스의 평균 개발 비용이 아니다. 페이지에 표시된 토큰 단가 역시 Moonshot의 출시 블로그와 일치하지 않는다.

[Moonshot 공식 발표](https://www.kimi.com/en/blog/kimi-k3-2-flash)는 추후 API를 백만 토큰당 입력 0.30달러, 출력 1.20달러에 제공하고 모델 가중치도 향후 수주 내 공개한다고 설명한다. Arena 상세표의 라이선스 분류도 현재 독점 모델이다. 따라서 평가 결과가 있다고 해서 다운로드 가능한 공개 가중치 모델로 간주할 수 없다. [Kimi Code 문서](https://www.kimi.com/code/docs/en/)에는 이용 가능한 코딩 모델로 올라 있지만 일반 API와 로컬 가중치 제공 여부는 별개다.

개발자에게는 비용뿐 아니라 현재 사용 가능한 접속 방식, 라이선스, 실제 대상 업무의 첫 실행 성공률과 수정 시간까지 비교하는 것이 유용하다. 이번 글의 평가는 공개 데이터에 대한 확인이며 자체 실행 테스트는 아니다.

## 출처

- [Arena 변경 기록](https://arena.ai/company/leaderboard-changelog)
- [Code Arena WebDev Kimi K3.2 Flash Max](https://arena.ai/leaderboard/code/webdev/models/kimi-k3.2-flash-max-fgpl)
- [Moonshot Kimi K3.2 Flash 발표](https://www.kimi.com/en/blog/kimi-k3-2-flash)
- [Kimi Code 공식 문서](https://www.kimi.com/code/docs/en/)
