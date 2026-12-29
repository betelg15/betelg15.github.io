---
title: "Tenstorrent, Galaxy Blackhole에서 Kimi K3.1 Pro 서빙 공개: OpenRouter 요금과 속도"
summary: "Tenstorrent가 Kimi K3.1 Pro의 자체 가속기 기반 서빙을 소개했다. OpenRouter 제공자별 가격과 관측 속도, Galaxy Blackhole 하드웨어 사양을 구분해 확인했다."
date: "2026-12-30 05:30:00 +0900"
slug: "2026-12-30-tenstorrent-kimi-k31-pro-openrouter-pricing"
tags: ["Tenstorrent", "Kimi", "OpenRouter", "AI 인프라", "추론"]
---

Tenstorrent가 공식 X에서 Galaxy Blackhole 기반 Kimi K3.1 Pro 서빙을 발표했다. OpenRouter의 공개 제공자 목록과 모델 페이지에 Tenstorrent가 실제로 표시되는 것을 확인했다. 새 모델 발표가 아니라 이미 공개된 모델의 다른 하드웨어 기반 서비스 제공 소식이다.

## 어떤 하드웨어인가

Galaxy Blackhole은 32개의 Blackhole ASIC으로 구성된 서버다. 제조사가 공개한 서버 사양은 Block FP8 기준 23 PFLOPS, 총 6.2GB 온칩 SRAM, 1TB GDDR6 메모리와 16TB/s 메모리 대역폭이다. 이 수치는 개별 서버의 사양이며, 이번 Kimi 서비스의 실제 서버 대수나 동시 처리량 및 전력은 공개 발표로 확인되지 않았다.

## API에서 보이는 제공자별 지표

12월 30일 05:30 KST 전후 OpenRouter에서 확인한 Tenstorrent의 Kimi K3.1 Pro 제공 조건이다.

| 항목 | 확인값 |
| --- | ---: |
| 입력 100만 토큰 | $2.00 |
| 출력 100만 토큰 | $10.00 |
| 캐시 읽기 100만 토큰 | $0.20 |
| 표시 지연 시간 P50 | 0.70초 |
| 표시 생성 속도 P50 | 63 tok/s |
| 표시 가동률 | 96.60% |

동일 페이지의 실제 가격 차트에는 입력 유효 단가 $0.3856/100만 토큰, 캐시 적중률 89.7%가 표시됐다. 이 값은 이용 패턴을 반영한 관측치다. 새 요청의 비캐시 입력 가격 $2.00을 대체하는 고정 요금은 아니다. 관측 시간과 부하에 따라 지연과 가동률 등은 변동한다.

예를 들어 비캐시 입력 10만 토큰과 출력 1만 토큰의 명목 비용은 $0.20 + $0.10 = $0.30이다. 입력 전체가 캐시 읽기 단가로 처리된다고 가정하면 $0.02 + $0.10 = $0.12가 되지만, 실제 캐시 적중을 보장하지 않는다.

## 의미와 확인할 점

같은 모델을 여러 하드웨어 제공자가 호스팅하면 개발자는 동일한 작업을 비교하기 쉬워진다. 다만 단일 사용자 생성 속도만으로 서버 전체 처리량, 전력당 성능 또는 가격 경쟁력을 결론낼 수는 없다. 긴 문맥을 반복 사용했을 때의 캐시 적중률, 첫 응답 지연 분포, 도구 호출 정확도, 실패 후 재시도 비용까지 함께 비교해야 한다.

이 글은 공개 서비스 표와 공식 발표를 확인한 결과이며 직접 API 요청이나 독립 성능 측정은 수행하지 않았다.

## 출처

- [Tenstorrent 공식 X 발표](https://x.com/tenstorrent/status/2138003459672572161)
- [OpenRouter Tenstorrent 제공자 목록](https://openrouter.ai/provider/tenstorrent)
- [Kimi K3.1 Pro 제공자별 가격 및 관측치](https://openrouter.ai/moonshotai/kimi-k3.1-pro/)
- [Galaxy 공식 하드웨어 사양](https://tenstorrent.com/hardware/galaxy)
