---
title: "JOSIE 1.0.7, 통화가 이어지는 동안 Mac 에이전트에 작업을 넘긴다"
date: 2026-12-11T22:40:00+09:00
tags: ["음성 AI","Apple Silicon","JOSIE"]
summary: "전이중 음성 엔진 AmphionLive가 사용자 대화와 백그라운드 작업을 분리합니다."
draft: false
---

JOSIE 1.0.7은 Apple Silicon Mac에서 쓰는 전이중 음성 엔진 AmphionLive를 추가했습니다. 사용자가 검색처럼 시간이 걸리는 일을 요청하면 음성 세션이 JOSIE 에이전트에 작업을 넘기고, 통화는 계속 이어갑니다. 결과가 도착하면 다시 음성으로 전달합니다.

개발자는 0.6B·1.7B·4B·9B 모델 선택을 안내합니다. macOS 14 이상과 Apple Silicon이 필요하며 이 통화 기능은 실험적입니다. 9B의 8비트 로컬 사본은 약 12GB 메모리가 필요하고, 4비트는 검색을 맡긴 직후에도 검색할 수 없다고 말하는 경우가 알려져 있습니다.

음성 모델이 기기에서 실행된다는 것과 요청한 웹 검색까지 오프라인이라는 것은 다릅니다. 음성 비서 구현이라면 통화 유지 자체뿐 아니라 작업 접수, 실패, 실제 결과를 따로 전달하는지도 확인할 만합니다.

출처: [JOSIE 1.0.7 릴리스](https://github.com/Goekdeniz-Guelmez/JOSIE/releases/tag/v1.0.7)
