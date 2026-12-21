---
title: "Google Antigravity 모바일 출시: 클라우드 실행과 내 PC 원격 제어는 다르다"
date: 2026-12-22 03:30:00 +0900
slug: "2026-12-22-google-antigravity-mobile-native-remote"
tags: ["Google Antigravity", "개발도구", "모바일"]
summary: "Android·iOS용 공식 앱이 어떤 작업을 보여 주고, 노트북을 닫아도 되는 경우와 켜 둬야 하는 경우를 구분했다."
---

휴대폰에서 같은 버튼을 누르더라도 실제로 코드가 도는 곳은 다르다.

Google은 12월 21일 [Antigravity의 Android·iOS 네이티브 앱 출시](https://antigravity.google/blog/antigravity-mobile/)를 발표했다. [Android Developers의 공지](https://x.com/AndroidDev/status/2135074510541836393)도 모바일에서 작업 현황, 코드 변경, 푸시 알림을 볼 수 있다고 안내했다. 이번 소식은 원격 실행에 접근할 수 있는 요금제를 확대한 것과 별개로, 작업을 검토하고 제어하는 공식 모바일 앱이 생겼다는 점이다.

## 어디에서 실행되는가

- **Remote Agents:** Google이 관리하는 격리된 클라우드 환경에서 작업한다. 연결한 GitHub 저장소를 대상으로 실행하고, 휴대폰에서 진행 상황과 앱 미리보기를 볼 수 있다. 노트북을 닫아도 클라우드 작업 자체는 이어진다.
- **Remote Control:** 휴대폰을 macOS·Windows·Linux의 Antigravity 데스크톱 앱이나 CLI에 연결해 그 컴퓨터에서 돌고 있는 작업을 제어한다. 로컬에만 있는 파일이나 실행 환경을 쓰는 작업이 클라우드로 옮겨가는 것은 아니므로 컴퓨터가 켜져 있고 연결 가능한 상태여야 한다.

앱에서 에이전트가 응답을 기다리거나 작업을 마치면 푸시 알림을 받을 수 있다. 파일 변경 내역과 테스트 결과를 보고 터미널 명령을 승인하거나 거절할 수 있으며, 계획서의 특정 문장에 인라인 의견도 남길 수 있다. 작은 화면에선 급한 승인이나 결과 확인에 먼저 쓰고, 여러 파일을 바꾼 작업의 최종 검토는 큰 화면에서 이어 하는 편이 실용적이다.

## 설치 전에 확인할 조건

[공식 모바일 문서](https://antigravity.google/docs/mobile/overview/) 기준으로 Android 휴대폰·폴더블은 Android 14 이상, iPhone·iPad는 iOS·iPadOS 26 이상이다. 개인 Google 계정은 양쪽에서 지원한다. 요건을 충족하는 Workspace 계정은 출시 시점에 Android만 지원하며, iOS·iPadOS 지원은 예정이다. Gemini Enterprise 계정은 모바일 지원 대상이 아니다. Google은 유럽경제지역·영국·스위스를 제외한 지원 지역에 배포한다고 밝혔으며, 한국의 개별 기기 설치와 계정별 기능 동작은 직접 검증하지 않았다. 공식 스토어는 [Google Play](https://play.google.com/store/apps/details?id=com.google.android.apps.antigravity)와 [Apple App Store](https://apps.apple.com/app/google-antigravity/id6825611661)다.
