---
title: "Google AI Studio: 대상 계정의 무료 앱 배포 한도가 2개에서 10개로"
date: "2026-12-26 15:00:00 +0900"
slug: 2026-12-26-google-ai-studio-starter-publishing-analytics
summary: "12월 15일 발표된 Google AI Studio의 Starter Tier 확대, Firestore 데이터 뷰어와 공개 앱 분석을 확인한다. 무료 호스팅과 AI API 사용 비용은 구분해야 한다."
tags: [Google AI Studio, Cloud Run, Firebase, 앱 개발]
---

Google은 12월 15일 AI Studio에서 앱을 공개하고 운영하는 경험과 관련한 세 가지 변경을 발표했다. 기존 앱을 유지하면서 여러 제품 아이디어를 실험할 수 있도록 지원하는 업데이트다.

## 무료 배포 범위

Google Cloud Starter Tier 조건을 충족하는 계정은 기존 2개에서 최대 10개의 공개 앱을 Cloud Run에 올릴 수 있다. 해당 계정은 배포 자체에 별도의 결제 계정이 필요하지 않다. 모든 구글 계정에 적용되는 것은 아니며, 모든 API 호출이나 저장 비용이 무료라는 뜻도 아니다. 12월 21일 Google 개발자 포럼 답변은 Workspace 계정, 유료 Cloud Billing 사용 이력과 계정 활동 등으로 인해 대상이 아닐 수 있다고 안내했다.

## 배포 이후의 두 가지 기능

Firestore를 사용하는 앱은 Build 화면에서 컬렉션과 하위 컬렉션을 열어 실제 레코드를 확인할 수 있다. 처음 문서를 열 때는 읽기 전용이며, 필드를 선택하면 데이터 유형에 맞는 편집 기능을 사용할 수 있다. 실제 서비스의 데이터 수정은 운영 정책과 접근 권한을 먼저 확인해야 한다.

Analytics 탭에서는 앱 방문, 유입 경로, 기기 유형, 국가별 분포와 오류 발생 추이를 볼 수 있다. 24시간, 7일, 14일, 30일 범위의 통계를 제공한다고 Google은 설명한다. 방문 수를 구매 전환율이나 활성 사용자 수와 동일하게 취급하면 안 된다.

## 제품 검증 관점

각 실험의 방문 수뿐 아니라 사용자가 핵심 기능을 완료했는지, 오류 없이 결과를 얻었는지 확인하는 것이 중요하다. 무료 배포 대상인지 확인한 뒤에도 실제 모델 호출 비용, 데이터 저장 한도, 계정별 제약을 따로 검토해야 한다. 이번 조사에서는 특정 계정의 적용 여부나 개별 제품의 운영비를 직접 테스트하지 않았다.

## 출처

- [Google Developers Blog (2026-12-15)](https://developers.googleblog.com/en/publish-more-apps-google-ai-studio/)
- [Google AI Developers Forum의 대상 계정 관련 답변 (2026-12-21)](https://discuss.ai.google.dev/t/google-ai-studio-starter-tier-is-unavailable-for-my-personal-gmail-account/215948)
