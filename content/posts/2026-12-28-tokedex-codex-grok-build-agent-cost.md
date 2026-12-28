---
title: "Tokedex와 코딩 에이전트 비용: 같은 모델도 실행 환경에 따라 달라진다"
summary: "12월 28일 Artificial Analysis가 GPT-6 Luna로 Codex와 Grok Build를 비교했다. 322개 과제의 점수와 토큰·도구 호출 수를 비교하고, 게이트웨이 비용 집계의 한계를 구분한다."
date: "2026-12-28 17:00:00 +0900"
slug: "2026-12-28-tokedex-codex-grok-build-agent-cost"
tags: ["Tokedex", "Artificial Analysis", "Coding Agent", "Codex", "Grok Build", "Cost"]
---

12월 28일 Artificial Analysis가 같은 모델을 두 코딩 에이전트 환경에서 사용했을 때 작업당 비용이 달라졌다는 <a href="https://x.com/ArtificialAnlys/status/2137444847242117145">비교 결과</a>를 발표했다. 모델 토큰 단가만 보고 에이전트 비용을 예측하기 어려운 이유다.

## 동일 모델 비교

평가 기관이 X에서 공개한 GPT-6 Luna 최대 추론 설정의 322개 소프트웨어 엔지니어링 과제 결과는 다음과 같다.

| 지표 | Codex | Grok Build |
| --- | ---: | ---: |
| Coding Agent Index | 26 | 25 |
| 작업당 API 비용 | $0.19 | $0.28 |
| 작업당 턴 | 89 | 195 |
| 도구 호출 | 88 | 207 |
| 전체 토큰 | 10.1M | 13.6M |
| 캐시 적중률 | 96% | 96% |

게시물은 같은 토큰 단가에도 Grok Build 쪽에 더 많은 턴과 출력 토큰이 발생했다고 설명한다. 표시된 반올림 비용을 단순 나누면 약 1.47배이며, 이 조건을 100개 작업에 그대로 적용하면 $19와 $28이다. 이 값은 실제 제품의 비용 보장이 아니라 평가 데이터의 산술 예시다.

[공개 비교 페이지](https://artificialanalysis.ai/agents/coding-agents/comparisons/codex-vs-grok-build)는 확인 당시 Codex의 Luna 최대 설정 26점·$0.19·10.1M 토큰 행을 제공했지만 Grok Build의 동일 Luna 행은 표시하지 않았다. 따라서 Grok Build의 수치는 평가 기관 X 원문에 근거하며 두 행을 독립적으로 재현하지는 못했다. 현재 비교 페이지 상단의 GPT-6.3 Astra와 Grok 4.7 결과는 다른 모델 조합이므로 섞어 해석하면 안 된다.

## Tokedex가 기록하는 비용

[Tokedex](https://github.com/ArtificialAnalysis/Tokedex)는 Artificial Analysis의 모델 라우팅·사용량 관리 게이트웨이다. OpenAI 및 Anthropic 호환 요청을 지원하며 프로젝트·사용자·모델·공급자 기준으로 사용량을 나눠 볼 수 있다. 자체 배포할 수 있는 MIT 프로젝트다. 비교 결과를 그대로 라우팅 규칙에 적용하기보다는 실제 애플리케이션에서 성공한 작업 단위로 비용과 시간을 기록하는 편이 유용하다.

[공식 비용 집계 문서](https://tokedex.artificialanalysis.ai/gateway/spend-and-usage)는 미가격 모델과 추정 비용을 별도로 구분한다. 가격이 등록되지 않은 호출은 가격이 설정되기 전까지 비용이 0으로 집계될 수 있고, 취소 등으로 실제 사용량이 도착하지 않으면 예상치를 사용한다. 월별 집계 기준은 UTC이고, 사용 로그와 회계용 집계의 보존 범위도 다르다. 공급자 청구서와 대조해야 하는 이유다. 캐시 읽기·쓰기와 유료 호스팅 도구 호출도 비용에 영향을 준다.

## 운영 관점

팀에서 에이전트의 비용을 비교할 때는 동일한 저장소와 과제, 추론 설정을 고정하고 완료율, 검증 통과율, 사람의 수정 시간, 실제 API 비용을 함께 기록하는 것이 좋다. 점수 1점 차이를 일반적인 정확도 차이로 확대 해석할 수 없으며, 토큰 기준 API 단가 계산은 구독제 이용액·인프라·검토 인건비와 별개다.

## 출처

- [Artificial Analysis 12월 28일 원 발표](https://x.com/ArtificialAnlys/status/2137444847242117145)
- [공식 Coding Agent 비교 페이지](https://artificialanalysis.ai/agents/coding-agents/comparisons/codex-vs-grok-build)
- [Tokedex 프로젝트](https://github.com/ArtificialAnalysis/Tokedex)
- [Tokedex 사용량 및 비용 집계 문서](https://tokedex.artificialanalysis.ai/gateway/spend-and-usage)
