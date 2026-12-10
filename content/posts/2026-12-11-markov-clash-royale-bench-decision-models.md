---
title: "Clash Royale Bench: AI 8종의 실시간 게임 판단을 비교한 61경기"
slug: "markov-clash-royale-bench-decision-models"
date: 2026-12-11T03:20:00+09:00
draft: false
tags: ["벤치마크","의사결정 모델","게임 AI"]
summary: "AI 56경기와 사람 5경기를 치렀다. 게임 속 행동 반영 지연은 고정했으며 실제 API 시간은 별도 기록했다."
---

Markov Studios가 12월 10일 Clash Royale Bench를 공개했다. 실시간 전략 게임의 상태를 보고 행동을 고르는 모델 8종을 비교한 소규모 평가다. AI끼리 56경기, 사람과 AI가 5경기를 했다.

AI 중 Liquid d1.3 Ultra와 Mammoth 1의 전적은 모두 11승 3패였다. 주최 측의 상대 전적 보정 지표에서는 Liquid가 1780, Mammoth가 1721이었다. 사람 기준 참가자는 상위 모델을 상대로 4승 1패였다. 사람 표본이 한 명이고 AI 점수의 불확실성 구간도 겹치므로 순위를 모든 전략 게임이나 실시간 의사결정 문제로 확대할 수 없다.

## 실시간이라는 말의 범위

평가장에서는 관측과 행동 반영 사이를 5틱으로 고정하고, 실제 API 지연과 비용은 따로 기록했다. 예를 들어 Liquid는 경기당 0.0218달러와 API 시간 평균 747ms로 보고됐다. 이 조건은 모델의 행동 선택을 비교하기 좋지만, 네트워크가 느려져 행동 자체가 늦어지는 서비스의 품질을 그대로 측정한 것은 아니다. 게임 자동화에서 시간을 평가하려면 판단 품질과 실제 지연이 점수에 주는 영향을 별도로 봐야 한다.

출처: [Markov Studios 평가 원문과 방법론](https://www.markovstudios.com/research/clash-royale-bench)
