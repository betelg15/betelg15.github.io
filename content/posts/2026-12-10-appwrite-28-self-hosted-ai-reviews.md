---
title: "Appwrite 2.8: 자체 서버의 AI 코드 리뷰, 코드가 어디로 가나"
date: 2026-12-10T23:51:00+09:00
slug: "appwrite-28-self-hosted-ai-reviews"
description: "자가 호스팅 Appwrite에 추가된 리뷰 서비스의 모델 선택과 데이터 처리 경계를 정리합니다."
tags: ["Appwrite","코드 리뷰","자가 호스팅"]
---

Appwrite 2.8은 SaaS에서 먼저 소개한 Monitors·Reviews·Videos를 자체 서버에도 넣었습니다. 이 가운데 **Reviews는 연결한 저장소의 PR을 읽고 요약·인라인 의견·판정을 남기는 기본 비활성 기능**입니다. 코드를 실행해 테스트하는 도구는 아닙니다.

## 서비스와 모델의 위치는 따로 정한다

리뷰 작업을 처리하는 서비스는 자체 Appwrite 옆에서 돌지만, 모델은 운영자가 고릅니다. 외부 모델 API를 선택하면 리뷰 요청이 그 제공자로 나갑니다. OpenAI 호환 API로 사내 모델을 연결할 수도 있습니다. 이 경우에도 Git 서비스와 PR 결과를 주고받는 경로는 별도이므로, 자체 서버라는 이유만으로 전체 흐름이 오프라인이라고 보면 안 됩니다.

문서상 모델은 요청당 **출력 토큰 32,000개**를 허용해야 합니다. 입력 컨텍스트가 긴 모델이어도 출력 한도가 더 작으면 호출이 실패할 수 있습니다. GitHub 연동은 저장소 읽기 외에 PR·이슈·체크 쓰기 권한도 필요한 구성입니다. 처음 도입할 때는 테스트 저장소 하나에 연결하고, 어떤 변경 내용이 모델에 전달되는지와 리뷰가 어디에 표시되는지부터 확인할 만합니다.

출처: [Appwrite 2.8 공식 발표](https://appwrite.io/blog/post/appwrite-2-8-self-hosted) · [자가 호스팅 Reviews 문서](https://appwrite.io/docs/advanced/self-hosting/configuration/reviews) · [Appwrite X 발표](https://x.com/appwrite/status/2131013983708836114)
