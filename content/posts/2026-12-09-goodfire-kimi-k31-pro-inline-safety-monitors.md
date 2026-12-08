---
title: "Goodfire, Kimi K3.1 Pro 추론에 붙이는 안전 모니터 공개"
date: 2026-12-09T05:52:06+09:00
slug: goodfire-kimi-k31-pro-inline-safety-monitors
tags: ["Goodfire","Kimi","AI 안전"]
draft: false
---

Goodfire가 Kimi K3.1 Pro의 추론 중 위험 신호를 확인하는 [안전 모니터](https://huggingface.co/Goodfire/kimi-k3.1-monitors)를 공개했다. 모델의 답변만 보고 판단하는 대신, 추론 중 나타나는 내부 신호를 별도 모듈로 살피는 방식이다. 기본 안전 기능을 대체하는 것이 아니라 그 위에 추가 검토를 붙인다.

### 가벼운 탐지 후 필요한 부분만 검토

Goodfire는 가벼운 모니터가 먼저 신호를 확인하고, 의심 구간만 더 정밀한 판정 모델로 넘기도록 설계했다. 사용자 승인 없이 권한 범위를 넘는 행동이나, 외부 문서 속 지시를 본래 작업으로 오인하는 문제를 살피는 데 쓰인다. 모델 카드에는 테스트 위반을 얼마나 감지했는지뿐 아니라 정상 대화에 경보가 뜨는 비율과 판정에 드는 연산 비용도 나와 있다.

### 배포 경로와 평가 한계

[Baseten 모델 페이지](https://www.baseten.co/library/kimi-k31-pro/)에는 일반 모델 API와 별도로 Goodfire 모니터링 경로가 안내돼 있다. Hugging Face의 모니터 가중치는 접근 요청이 필요하다. 공개 테스트에서 탐지를 개선했다는 결과가 모든 서비스에서 위험한 출력이나 도구 실행을 막는다는 뜻은 아니다. 실제 도입에서는 정상 요청이 얼마나 잘못 막히는지와 추가 응답 지연을 함께 확인하고, 데이터 접근과 외부 전송에는 별도 권한 통제를 유지해야 한다.

출처: [Goodfire 모델 카드](https://huggingface.co/Goodfire/kimi-k3.1-monitors) · [Baseten 모델 페이지](https://www.baseten.co/library/kimi-k31-pro/)
