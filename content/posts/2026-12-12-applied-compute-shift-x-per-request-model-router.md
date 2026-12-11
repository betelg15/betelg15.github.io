---
title: "Shift-X, 코딩 에이전트의 모델을 요청마다 고른다"
date: 2026-12-12T03:50:00+09:00
tags: ["모델 라우팅","코딩 에이전트","Applied Compute"]
summary: "두 모델을 선택하면 요청마다 라우팅한다. 구독이 아니라 API 키로 과금되며 절감률은 작업에 따라 다르다."
draft: false
---

Applied Compute가 Shift-X를 공개했다. Codex나 Claude Code에서 모델 두 개를 고르면 라우터가 요청마다 어느 쪽을 쓸지 결정한다. 한 세션에서 탐색은 상위 모델이 맡고 다음 단계는 더 저렴한 모델로 넘기는 식이다. 비용 우선(Save), 균형(Balanced), 품질 우선(Quality) 모드를 제공한다.

## 적용 범위와 비용

공식 FAQ에 따르면 Codex와 Claude Code는 각 앱에 해당하는 제공사의 모델 쌍을 사용한다. 오픈 모델은 별도의 Decisions API가 선택을 맡고, 실제 서빙은 사용자가 해야 한다. ChatGPT나 Claude의 구독 한도로 처리되지 않으며 제공사 API 키로 과금된다. 공식 설치 안내의 지원 대상은 macOS·Linux이고 Windows는 아직 포함되지 않는다. 제목 생성 등 일부 보조 요청과 Codex의 백그라운드 컨텍스트 압축은 일반 라우팅 경로와 다르다.

발표팀 내부 평가에서 Opus·Haiku 조합의 수용 가능 비율은 Balanced 81.6%, Opus 단독 82.4%였고 작업당 평균 비용이 약 45% 줄었다. 해당 설정의 내부 비교다. 공개 Vals 페이지에서 발표의 1위 주장을 확인할 수 없어 결과에 포함하지 않았다. 팀에서 평가할 때는 토큰 단가보다 통과한 작업당 비용과 재시도율을 함께 보는 편이 낫다.

- [Shift-X 공식 FAQ](https://shift.ac/faq)
- [Applied Compute 공개 발표](https://x.com/appliedcompute/status/2131455916289724684)
- [Vals Router Index](https://www.vals.ai/benchmarks/vals_router_index)
