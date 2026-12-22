---
title: "DigitalOcean, Claude 5.6 서버리스 추론 추가: 비용과 데이터 보관 차이"
summary: "12월 21일 Opus·Sonnet 5.6이 추가됐다. 일반 토큰 요금은 Opus가 Sonnet의 두 배이며 Opus 5.6은 30일 보관 정책이 적용된다."
date: "2026-12-23 03:00:00 +0900"
slug: 2026-12-23-digitalocean-claude-56-inference
tags: [AI Cloud, LLM, Data Privacy]
---

DigitalOcean Inference는 12월 21일 Claude Opus 5.6과 Sonnet 5.6의 서버리스 제공을 발표했다. 모델 자체의 신규 출시가 아니라 기존 관리형 서비스에서 제공 범위를 확대했다는 소식이다.

## 비용 비교

공식 가격표에 기재된 표준 처리 요금(미국 달러, 토큰 100만 개 기준)은 다음과 같다.

| 모델 | 입력 | 출력 | 캐시 읽기 |
| --- | ---: | ---: | ---: |
| Opus 5.6 | 4.00 | 20.00 | 0.40 |
| Sonnet 5.6 | 2.00 | 10.00 | 0.20 |

일반 입력 100만 개와 출력 10만 개를 사용한다면 캐시·별도 비용 제외 계산 기준 각각 6달러와 3달러다. 이는 가상의 토큰 사용량에 대한 산술 예시이며 동일 작업의 실제 비용이 반드시 두 배라는 뜻은 아니다.

## 기업 데이터 정책에 유의

12월 22일 확인된 DigitalOcean 데이터 개인정보 보호 안내에 따르면 외부 제공사 모델의 요청은 해당 모델 제공사로 전달된다. Opus 5.6은 안전 검토 목적의 입력·출력 데이터 30일 보관이 의무라고 명시된다. 일반 Anthropic 모델에 적용되는 무보관 방침과는 차이가 있고, 법적 요구나 악용 방지 등 예외도 존재한다. Files API와 배치 처리 역시 별도의 보관 조건이다.

따라서 비용이나 모델 품질뿐 아니라 민감정보를 넣지 않는 데이터 정책과 조직의 요구 조건에 맞는지 검토해야 한다. 벤치마크 성적을 해당 호스팅 환경의 속도·신뢰성 측정값으로 보아서는 안 된다.

## 출처

- [DigitalOcean Inference 12월 21일 업데이트](https://docs.digitalocean.com/products/inference/)
- [공식 가격표](https://docs.digitalocean.com/products/inference/details/pricing/)
- [데이터 개인정보 보호 안내](https://docs.digitalocean.com/products/inference/details/data-privacy/)
