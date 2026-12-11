---
title: "Agent Barn 0.29.0: 자체 Kubernetes에서 에이전트 실행과 기록 관리"
date: 2026-12-11T16:20:00+09:00
draft: false
tags: ["AI 에이전트", "Kubernetes", "운영"]
summary: "Hermes의 긴 대화 압축과 예약 실행 응답을 바꿨다. 자체 호스팅이어도 연결 서비스로 데이터가 나갈 수 있다."
---

Agent Barn 0.29.0은 팀이 Kubernetes에서 운영하는 에이전트의 실행 이력과 비용을 모으는 오픈소스 도구의 릴리스다. 에이전트마다 OpenClaw 또는 Hermes를 고르고 개별 워크로드로 운영한다. 제어 계층은 에이전트 템플릿, 도구 연결, 지출과 호출 이력을 다룬다.

12월 9일 태그의 변경 기록에는 Hermes의 긴 대화용 컨텍스트 압축, 예약 실행의 최종 응답 처리 수정, 메모리 조회 개선이 들어 있다. 프로젝트가 에이전트 런타임 자체를 대체하는 것은 아니며, 런타임별 승인 동작도 다르다. 처음 연결하는 도구는 읽기 권한으로 작게 시작해 호출 기록과 승인 로그가 실제로 남는지 확인하는 편이 좋다.

저장소는 Apache-2.0으로 표시된다. Kubernetes와 PostgreSQL, 모델 연결은 운영팀이 관리한다. 자체 호스팅이어도 외부 모델·도구 API에 요청할 수 있고 설정에 따라 제품 분석 트래픽이 있을 수 있으므로, 망 분리나 무반출을 기본값으로 가정하면 안 된다.

- [Agent Barn 0.29.0 릴리스](https://github.com/aai-labs/agent-barn/releases/tag/v0.29.0)
- [공식 저장소](https://github.com/aai-labs/agent-barn)
