---
title: "GPT‑6.3 Astra 공개, Codex 장시간 작업 모드와 영상·오디오 이해 추가"
date: 2026-12-12T04:30:00+09:00
tags: ["OpenAI","Codex","Responses API"]
summary: "GPT‑6.3 Astra는 Codex와 Responses API에 Persistent 모드를 추가했다. API 토큰 단가는 6.2 Astra와 같다."
draft: false
---

OpenAI가 12월 11일 GPT‑6.3 Astra를 발표했다. 개발자에게 가장 큰 변화는 한 요청에 더 오래 작업할 수 있는 Persistent 모드와 녹음·영상을 직접 분석하는 기능이다. 두 기능은 지원 범위가 같지 않다.

## 채널별로 달라지는 기능

Persistent 모드는 Codex와 Responses API에 추가됐다. 어려운 단일 요청에서 더 오래 작업할 수 있는 옵션이지 모든 실행이 정해진 시간 안에 끝난다는 보장은 아니다. 오디오·영상 이해는 ChatGPT와 Codex에서 배포를 시작했고, 개발자는 Responses API와 Agents API에서도 접근할 수 있다고 공식 발표가 안내한다. 작업에 넣을 영상의 길이와 형식, 실행 한도는 사용하는 표면의 문서를 별도로 확인해야 한다.

OpenAI 발표의 Terminal-Bench 4.1 표에서 6.3 Astra는 67.3%, 작업당 $4.40이었다. 다른 코딩 평가인 FrontierCode-AA 2.0에서는 48.4%로 Fable 5.2의 48.8%보다 낮았다. 평가별 결과가 다르므로 실제 저장소에서 테스트 통과율과 총 실행 비용을 함께 비교하는 것이 낫다.

ChatGPT와 Codex의 Plus·Pro·Business·Edu·Enterprise에 순차 적용된다. API ID는 gpt-6.3-astra이며 100만 토큰당 입력 $8, 캐시 입력 $0.40, 출력 $40이다. 장시간 실행은 토큰 단가가 같아도 작업당 소비량이 달라질 수 있다.

- [OpenAI 공식 발표 및 요금](https://openai.com/index/introducing-gpt-6-3-astra/)
- [공개 시스템 카드](https://deploymentsafety.openai.com/gpt-6-3-astra)
