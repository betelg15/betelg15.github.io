---
title: "Meta, AI·분석용 데이터 실행 엔진 Velox를 Linux Foundation에 기여"
date: 2026-12-10T05:00:21+09:00
slug: meta-velox-linux-foundation-ai-data-engine
tags: [Meta, Velox, LinuxFoundation, 데이터인프라]
draft: false
---

Meta가 오픈소스 데이터 처리 엔진 **Velox**를 Linux Foundation에 기여했다. [Linux Foundation의 12월 7일 발표](https://www.linuxfoundation.org/press/linux-foundation-announces-intent-to-launch-velox-foundation)는 기여와 함께 Velox Foundation 설립 계획을 공개했다. 2022년 공개된 엔진을 새로 내놓은 것이 아니라, 여러 조직이 공동으로 개발할 수 있도록 운영 주체를 바꾸는 소식이다.

## 쿼리를 계획하는 시스템과 실제로 실행하는 엔진을 분리

Velox는 분석이나 AI에 쓰이는 데이터 처리 기능을 조합해 여러 시스템에서 재사용할 수 있게 만든 C++ 실행 엔진이다. 예를 들어 상위 시스템은 어떤 작업을 할지 정하고, 실제 데이터 처리에 필요한 실행 기능을 Velox에 맡기는 방식이다. [Meta 발표](https://engineering.fb.com/2026/12/07/open-source/meta-is-contributing-velox-to-the-linux-foundation/)와 재단 발표에는 Google Cloud의 Spark 실행 엔진과 IBM watsonx.data의 Presto 기반 처리 사례가 언급된다.

이 변화는 AI 모델을 학습·서빙하는 새 프레임워크가 나온 것이 아니며, 기존 적용 시스템의 속도가 즉시 달라지는 것도 아니다. 개발자가 확인할 변화는 [공동 저장소](https://github.com/velox-foundation/velox)와 이후 관련 프로젝트를 관리할 중립적 운영 구조다.
