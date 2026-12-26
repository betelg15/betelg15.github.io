---
title: "Google Antigravity Apps: 웹앱 10개 무료 호스팅의 실제 조건"
date: "2026-12-27 07:50:00 +0900"
slug: 2026-12-27-google-antigravity-apps-starter-tier-deploy
summary: "연말 예제를 계기로 공식 배포 문서를 확인했다. 개인 Pro·Ultra 대상의 적격 Starter Tier 프로젝트는 최대 10개 서비스를 공유하며 앱당 단일 인스턴스 제한이 있다."
tags: [AI, Google, Antigravity, CloudRun, Cloud]
---

## 코드 생성에서 서비스 배포까지

Google Antigravity가 연말 공식 블로그에서 웹앱을 만들고 호스팅하는 사례를 소개했다. X에서는 최대 10개 앱을 무료로 배포할 수 있다는 부분이 주목받았다. 공식 Antigravity Apps 문서에서 확인하면 이 기능은 새로운 모델 출시가 아니라 AI 에이전트가 Google Cloud의 배포 및 관리 기능과 연결되는 방식이다. 최근 공개된 모바일 앱에서도 지원하지만 원격 에이전트와 호스팅은 서로 다른 기능이다.

## 무료 조건 확인

| 항목 | 공식 문서의 조건 |
| --- | --- |
| 구독 | 개인 Google AI Pro 또는 Ultra |
| 적격성 | 계정과 지역이 Google Cloud Starter Tier 요건 충족 |
| 서비스 수 | Starter Tier 프로젝트당 최대 10개 Cloud Run 서비스 |
| 공유 한도 | Google AI Studio 등 지원되는 Google 도구와 프로젝트 한도 공유 |
| 확장 | 지원 지역 하나, 앱당 최대 인스턴스 한 개, 유휴 시 0개로 축소 |
| 도메인 | HTTPS 주소 및 하위 .cloud.run 주소 제공 |

무료 구독이나 AI Plus 계정에서도 원격 에이전트를 이용할 수 있지만, 공식 문서 기준 Antigravity Apps 배포 기능 자체는 개인 Pro와 Ultra에 한정된다. 또한 유료 구독이 있어도 무료 Starter Tier 대상인지 별도로 확인해야 한다. 자동 확장이나 열 개를 넘는 서비스가 필요하면 일반 과금 프로젝트를 검토해야 한다. 무료 호스팅은 모델 추론 한도, 별도 서비스 요금까지 모두 없다는 뜻이 아니다.

## 백엔드 연결과 운영

Cloud Run 호스팅 외에도 Cloud Firestore, Google 로그인용 Firebase Authentication, 관계형 데이터가 필요할 때의 Firebase SQL Connect가 문서에 안내되어 있다. 외부 서비스나 Google Workspace API에는 별도 조건이 적용될 수 있다. 생성된 앱이 인증과 데이터 저장을 지원한다는 것과 실제 서비스의 접근 권한이 올바르게 설정됐다는 것은 별개다.

개인용 프로토타입이나 간단한 공유 도구를 빠르게 검증하기에는 유용할 수 있다. 다수 고객이 접속하는 제품이라면 예상 동시 사용자 수, 유휴 상태에서 재시작되는 응답 지연, 데이터 접근 범위, 증가할 수 있는 운영 비용을 별도로 평가해야 한다. 이번 확인은 공식 공개 문서 기반이며 실제 프로젝트 개설이나 배포는 수행하지 않았다.

## 출처

- [X 소개](https://x.com/dubidubabap/status/2136947364841783678)
- [Google Antigravity 공식 배포 문서](https://antigravity.google/docs/apps/)
- [Google Antigravity 연말 공식 웹앱 사례](https://antigravity.google/blog/holiday-virtual-fireplace-with-antigravity-apps/)
