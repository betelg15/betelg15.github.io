---
title: "Claude Opus 5.6·Sonnet 5.6 공개: 토큰 단가는 같아도 작업 비용은 다르다"
date: "2026-12-22 05:00:00 +0900"
slug: "2026-12-22-claude-opus-sonnet-5-6-pricing-effort"
tags: ["AI","Anthropic","Claude","LLM 비용"]
summary: "무료 기본 모델과 API 단가, 추론 강도가 실제 작업 비용에 미치는 차이를 짚었다."
---

Anthropic이 [공식 발표](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)에서 Claude Opus 5.6과 Sonnet 5.6을 함께 공개했다. 한국 시간 12월 22일 기준 Claude 유료 플랜에는 두 모델이 제공되며, 무료 플랜의 기본 모델은 Sonnet 5.6이다. Anthropic은 Opus의 시각·공간 이해와 복잡한 작업에서의 검토를, Sonnet의 반복 업무 처리 능력을 주요 개선점으로 꼽았다.

| Claude Platform 기본 단가 | 입력 100만 토큰 | 출력 100만 토큰 |
| --- | ---: | ---: |
| Opus 5.6 | $4 | $20 |
| Sonnet 5.6 | $2 | $10 |

## 실제 비용은 추론 설정과 작업 단위로 비교

토큰당 가격이 유지됐다고 해서 같은 작업을 끝내는 비용도 같지는 않다. Anthropic은 기본 설정으로 실행한 자체 Claude Code 실험에서 Sonnet 5.6이 이전 Sonnet 5.5보다 약 10% 더 들었다고 설명했다. 더 많은 도구 정보를 문맥으로 가져와 꼼꼼하게 작업했다는 설명이다. 낮은 추론 강도는 이 차이를 줄이는 옵션이지만, 그 절감폭이 모든 저장소에 적용된다는 뜻은 아니다.

두 모델은 Claude Platform에서 적응형 추론을 사용하고 이를 끄는 요청은 오류가 난다. 추론을 끈 Sonnet 5.5를 쓰던 배치라면 모델 ID만 바꾸지 말고 기존 테스트 입력에 대해 완료율, 소요 시간, 완료 1건당 비용을 같이 측정하는 편이 낫다. 특히 자동 코드 수정의 경우 첫 결과가 아니라 테스트를 통과한 결과까지의 비용을 비교하면 차이가 더 잘 보인다.

- [Anthropic 발표 및 가격·가용성 안내](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
