---
title: "Keenable Live Monitors: 웹 변화 감지에서 속도와 재현율을 비교하기"
slug: "keenable-needle-live-monitors-benchmark"
date: 2026-12-11T02:20:00+09:00
draft: false
tags: ["웹 모니터링","에이전트","벤치마크"]
summary: "304개 질의를 24시간 관찰한 비교에서 재현율의 분모와 측정 조건을 살폈습니다."
---

Keenable은 12월 10일 웹 주제를 감시하는 **Live Monitors**와 공개 비교 평가를 발표했습니다. 같은 사건을 다룬 여러 문서를 하나의 업데이트로 묶고, 새 사건을 얼마나 많이, 얼마나 일찍 찾는지 비교합니다.

공개 실행은 12월 8일 23:51 UTC부터 24시간 동안 304개 질의를 Keenable, Exa, Perplexity, Parallel에 적용했습니다. 평가가 보고한 Keenable의 재현율 78.2%는 네 서비스 중 하나라도 찾았고 관련 있다고 판정된 사건을 분모로 삼았습니다. 웹에서 실제로 발생한 모든 사건을 분모로 한 수치가 아닙니다.

공급사가 직접 설계한 비교이고 API별 호출 주기와 최대 반환 건수가 다릅니다. 날짜 미확인 사건은 재현율에 들어가도 신선도 측정에는 들어가지 않습니다. 직접 고를 때는 팀에 중요한 사건으로 검증 목록을 만든 뒤 누락, 중복 알림, 발견 지연을 따로 볼 수 있습니다.

- [Keenable 공개 평가 자료](https://github.com/keenableai/needle-live-monitors)
