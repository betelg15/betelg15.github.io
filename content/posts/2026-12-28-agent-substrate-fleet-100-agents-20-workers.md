---
title: "Agent Substrate Fleet: AI 에이전트 100개를 워커 20개로 처리한 상태 재개 실험"
summary: "12월 28일 공개된 Antigravity SDK·Gemini Helium 예제에서 110턴 완료와 10건의 워커 이동을 확인했다. 워커 슬롯 80% 절감은 비용 절감이나 100만 동시 실행을 뜻하지 않는다."
date: "2026-12-28 16:40:00 +0900"
slug: "2026-12-28-agent-substrate-fleet-100-agents-20-workers"
tags: ["Agent Substrate", "Kubernetes", "Gemini Helium", "Antigravity", "AI Agent"]
---

12월 28일 X에서 Antigravity 에이전트 100개를 20개의 워커로 운영한 예제가 소개됐다. 모델 자체의 추론 속도를 높인 것이 아니라, 여러 세션의 대기 시간에 실행 자원을 재사용하는 실험이다. [공개 예제 README](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/agent_substrate_fleet)에 실험 환경과 확인 항목이 명시되어 있다.

## 100개 에이전트와 20개 실행 슬롯

| 항목 | 공개 예제 조건 |
| --- | --- |
| 모델 | Gemini Helium, Google Cloud 호출 |
| 실행 환경 | GCE VM의 kind Kubernetes 클러스터 |
| 버전 | Agent Substrate 1.1.0, Antigravity SDK 0.1.24 |
| 작업 | 합성 CSV 등록 100건과 후속 요청 10건 |
| 동시 워커 | 최대 20개 |
| 결과 | 110턴 모두 종료, 복귀한 10개 에이전트는 다른 워커에서 처리 |

Actor는 각 에이전트의 상태를 나타내고 worker는 실제 실행 슬롯을 제공한다. 작업이 중단되어 대기 상태로 갈 때 파일과 대화 상태를 저장해 두면, 다음 요청에서 원래와 다른 워커에 복원할 수 있다. 예제는 동일한 합성 데이터의 정확한 행과 이전 대화에서 기억해야 할 식별자를 대조한다. 단순히 합계만 같은 다른 파일로 바뀌어도 검증에 실패하도록 구성했다.

100개마다 워커를 하나씩 고정하는 설계와 비교하면 20개의 슬롯은 80% 적다. 그러나 이 비율은 동시 실행 자원의 배정량이다. 모델 호출료, 스토리지, 스냅샷 처리, 네트워크, 클러스터 운영비까지 포함한 실제 금융비용을 80% 줄였다는 측정 결과가 아니다. 100개가 동시에 추론한 것도 아니다.

## 재현 도구와 실제 측정 구분

README에는 모델 없는 스크립트 기반 실행과 실제 Gemini 호출 실행이 분리되어 있다. 100개 규모 설정은 워커 메모리 50GiB를 요구하며 Kubernetes 자체 및 빌드 자원은 별도다. 로컬 리플레이 화면은 기존 실행 로그를 표시하므로 모델 비용을 발생시키지 않는다. 동일 규모의 실제 모델 재현은 별도 Google Cloud 과금이 발생한다. 이 글은 예제 문서를 조사했으며 코드를 실행하지 않았다.

Google Cloud는 11월 5일 Agent Substrate 1.0의 CNCF Sandbox 수용 및 GKE 일반 제공을 발표했다. 12월의 별도 [인프라 부하 실험](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s)은 백만 개의 실행환경을 다루는 수치지만 100개 Antigravity 예제와 동일한 부하 또는 실제 모델 추론 처리량은 아니다.

제품 운영 관점에서는 요청당 비용보다 먼저 상태 복원 실패율, 중복 외부 작업, 대기 시간 분포, 저장 공간과 복구 성공률을 측정하는 것이 적절하다. 여러 고객의 작업 상태가 올바르게 분리되는지도 실제 운영 조건에서 검증해야 한다.

## 출처

- [12월 28일 X 원 게시물](https://x.com/Saboo_Shubham_/status/2137447476391199208)
- [Agent Substrate Fleet 예제 및 실험 조건](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/agent_substrate_fleet)
- [Agent Substrate 저장소](https://github.com/agent-substrate/substrate)
- [Google Cloud 11월 5일 발표](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf)
- [Google Cloud 별도 인프라 벤치마크](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s)
