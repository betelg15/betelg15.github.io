---
title: "Grok Build, Claude 5.6 지원: 기본 설정에서의 BuildBench 결과"
date: "2026-12-22 05:44:00 +0900"
slug: "2026-12-22-grok-build-claude-5-6-buildbench-default-effort"
tags: ["AI 코딩","Grok Build","Claude","벤치마크"]
summary: "Grok Build의 제공 범위와 기본 추론 설정 결과를 독립 평가와 구분했다."
---

[Grok Build 공식 발표](https://x.com/build/status/2135109293951406285)에 따르면 Claude Opus 5.6과 Sonnet 5.6을 해당 코딩 도구에서 선택할 수 있다. Anthropic의 모델 출시와 별도로, 다른 실행 환경에 제공되기 시작했다는 소식이다.

공개된 BuildBench 4.1의 **기본 추론 설정**에서 Opus 5.6은 58.6점, Opus 5.5는 50.0점이었다. 운영사는 Opus 5.6의 작업당 비용도 전작보다 약간 낮았다고 밝혔다. Sonnet 5.6은 51.1점이었고, 비용이 약 3분의 1이라는 비교 대상은 Opus 5.5다. Sonnet 5.5와의 비교나 모든 코드 작업에서 비용이 그만큼 줄어든다는 뜻은 아니다.

공식 발표는 별도로 입력·출력 100만 토큰당 Opus 5.6 $4·$20, Sonnet 5.6 $2·$10을 안내했다. 토큰 단가와 작업당 비용은 서로 다른 수치다. 또한 BuildBench 기본 설정 결과는 Claude Code에서 xhigh로 측정한 FrontierCode 수치와 평가 과제, 실행 도구, 추론 설정이 모두 다르다. 둘을 같은 순위표처럼 비교하기보다 사용하는 도구에서 자체 과제를 반복해 테스트 통과 여부와 완료 비용을 보는 편이 낫다.
