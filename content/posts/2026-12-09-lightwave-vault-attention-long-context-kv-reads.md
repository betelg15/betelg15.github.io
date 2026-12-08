---
title: "Lightwave Vault Attention 공개, 256K 문맥에서 읽는 데이터 줄여"
date: 2026-12-09T06:51:38+09:00
slug: lightwave-vault-attention-long-context-kv-reads
tags: ["Lightwave","장문 추론","KV 캐시"]
draft: false
---

Lightwave가 [Vault Attention 기술 보고서](https://lightwave.ai/research/vault-zero-training-sparse-attention-with-logarithmic-growth)를 공개했다. 기존 모델을 다시 학습하지 않고, 생성할 때 읽어야 하는 과거 토큰 정보를 줄이려는 희소 어텐션 방식이다. 문맥이 길어지면 매번 전체 대화 기록을 읽는 비용이 커진다는 문제를 겨냥했다.

### 26배는 읽기량 비교지, 응답 속도가 아니다

Qwen3-30B-A3B의 256K 문맥에서 한 어텐션 층이 토큰 하나를 생성할 때 요청한 데이터는 기존 방식 약 537MB, Vault 약 20.17MB였다. 32K에서 256K로 문맥이 길어질 때 기존 방식의 읽기량은 8배, Vault는 1.64배 늘었다. 256K를 넘어서는 보고서의 값은 실제 대규모 서빙 결과가 아니라 추정이다.

같은 H200에서 256K 문맥 사용자 한 명을 처리할 때 답변이 시작된 뒤 토큰 간 대기 시간은 10.176ms에서 7.369ms로 줄었다. 반면 첫 토큰은 기존 방식이 먼저 나왔고, 두 방식 모두 측정한 28개 서비스 조건 중 23개에서는 기존 방식이 더 높은 출력 처리량을 보였다. 긴 기록을 가진 사용자를 동시에 처리하려는 팀에는 살펴볼 연구지만, 전반적인 속도 개선으로 읽기보다는 문맥 길이·동시 사용자 수별 편차를 봐야 한다.

출처: [Lightwave 공식 보고서](https://lightwave.ai/research/vault-zero-training-sparse-attention-with-logarithmic-growth) · [공식 X 발표](https://x.com/lightwave_ai/status/2130412845451907528)
