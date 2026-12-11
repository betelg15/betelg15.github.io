---
title: "Stagehand Model Router, 반복 실행의 성공 이력으로 모델을 고른다"
date: 2026-12-12T05:13:00+09:00
tags: ["Stagehand","브라우저 QA","모델 라우팅"]
summary: "Browserbase는 요청 문장 길이보다 동일 워크플로의 실제 성공률을 기준으로 사용하도록 운영 라우터를 개편했다."
draft: false
---

Browserbase가 Stagehand Model Gateway의 라우터를 개편했다. 이전에는 요청 문장 길이와 단계 수로 작업 난도를 추정했지만, 이제는 프로젝트·동작 종류·도메인·정규화된 요청이 같은 실행의 과거 성공 이력을 활용한다. 정형 추출은 출력 스키마도 일치해야 한다.

## 어떤 변화가 있었나

회사 설명에 따르면 같은 작업을 3회 이상 실행했고 성공률이 90% 이상이면 저비용 모델 후보가 된다. 연속 실패가 두 번 생기면 한 번 더 높은 등급 모델로 시도할 수 있다. 저비용 모델 사용 후 성공률이 기준 아래로 떨어지면 기본 모델로 돌아가는 보호 규칙도 있다.

운영 트래픽 스냅샷 재분석에서 저비용 등급으로 분류된 비중은 **act 77%, extract 75%**였다. 이는 제공사가 집계한 라우팅 비율이며 토큰 비용이 75% 줄었다는 뜻이 아니다. 새 작업에는 이력이 필요하고, 회사 테스트의 약 3일은 트래픽에 따라 달라진다.

자사 서비스의 반복 QA처럼 권한이 명확한 작업이라면 모델 티어와 성공 여부를 함께 기록하고, 페이지가 바뀐 뒤에는 성능을 따로 보는 것이 좋다. 지원 범위는 Browserbase가 운영하는 Stagehand API이며 로컬 실행에 같은 동작을 가정하면 안 된다.

- [Browserbase 기술 발표](https://www.browserbase.com/blog/how-we-optimized-model-router-to-cut-browser-workflow-costs)
- [Model Gateway 안내](https://www.browserbase.com/models)
