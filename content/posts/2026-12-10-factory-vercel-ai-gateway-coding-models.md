---
title: "Factory, Vercel AI Gateway 연동: 팀을 선택해 코딩 모델 사용"
date: 2026-12-10T10:50:15+09:00
slug: factory-vercel-ai-gateway-coding-models
tags: ["Factory", "Vercel", "AI Gateway", "코딩 에이전트"]
draft: false
---

Factory에서 Vercel 계정으로 로그인한 뒤 팀을 선택하면 Vercel AI Gateway를 통해 코딩 모델을 사용할 수 있게 됐다. [Vercel Developers의 발표](https://x.com/vercel_dev/status/2130839745261601061)는 AI Gateway 카탈로그의 400개 이상 모델, 토큰 가격에 대한 추가 마진 없음, 데이터 미보관(ZDR) 라우팅 지원을 함께 안내했다. [Vercel의 공식 행사 안내](https://community.vercel.com/meetups/sleigh-the-backlog-vercel-x-factory-x-orion-hackathon/1000000758)에서도 Factory의 Vercel 로그인 경로를 확인할 수 있다.

## 로그인과 추론 비용은 별개다

Vercel AI Gateway는 모델 제공사의 공개 토큰 단가를 적용한다. 추가 마진이 없다는 말은 추론이 무료라는 뜻이 아니다. [Gateway 요금표](https://vercel.com/docs/ai-gateway/pricing)에 따르면 무료 크레딧은 일부 모델에만 적용되고 모델별 호출 한도도 더 낮다. 발표의 400개 이상은 Gateway 카탈로그 규모이며, 특정 팀에서 모든 모델을 무료로 쓸 수 있다는 의미는 아니다. 실제 사용 전 선택한 팀의 크레딧과 모델 이용 조건부터 확인하는 편이 좋다.

## ZDR은 어디까지 적용되나

[Vercel의 ZDR 설명](https://vercel.com/blog/zdr-on-ai-gateway)에 따르면 이 옵션을 사용하면 Gateway가 데이터 미보관 약정을 맺은 제공사로 요청을 제한한다. 따라서 Factory에 로그인하는 것과 ZDR을 적용하는 것은 같은 일이 아니다. 이 발표만으로 Factory의 작업 기록이나 별도로 연결한 도구에도 같은 보존 정책이 적용된다고 볼 수 없다. 업무 저장소를 연결할 때는 팀의 Gateway 설정과 Factory의 작업 기록 정책을 각각 확인해야 한다.
