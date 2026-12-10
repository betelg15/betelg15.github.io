---
title: "HP Z2 Mini G3a: 로컬 AI용 192GB 통합 메모리의 조건"
slug: "hp-z2-mini-g3a-192gb-unified-memory"
date: 2026-12-11T01:30:00+09:00
draft: false
tags: ["로컬 AI","AMD","워크스테이션"]
summary: "통합 메모리 용량이 커졌지만 GPU 전용 메모리나 추론 속도와 같은 뜻은 아닙니다."
---

HP는 12월 9일 AMD Ryzen AI Max PRO 400 시리즈와 Radeon 내장 그래픽을 사용하는 **Z2 Mini G3a**를 발표했습니다. 일부 구매 구성에서 CPU와 GPU가 공유하는 시스템 메모리를 최대 **192GB**로 선택할 수 있습니다.

## 큰 모델을 올리는 것과 빠르게 실행하는 것은 별개입니다

공유 메모리가 크면 전용 VRAM이 작은 그래픽카드에서 어려운 모델도 검토할 수 있습니다. 하지만 192GB 전체가 모델에 전용으로 배정되는 것은 아니며, 가중치 외에 KV 캐시와 운영체제 메모리도 필요합니다. HP 각주에 따르면 128·192GB 구성의 메모리 속도는 최대 8,000MT/s, 16·32·64GB 구성은 최대 8,533MT/s입니다. 대용량 구성을 고른다고 메모리 속도도 함께 오르는 것은 아닙니다.

로컬 추론 장비로 비교하려면 원하는 런타임의 Radeon 지원과 같은 모델·양자화·컨텍스트에서의 실제 처리량을 확인해야 합니다. HP.com 판매는 **2027년 2월 예상**으로, 국내 가격과 출시일은 이 발표에서 확인되지 않았습니다.

- [HP 공식 발표 및 구성 각주](https://www.hp.com/us-en/newsroom/press-releases/2026/hp-brings-ai-closer-to-where-work-happens.html)
