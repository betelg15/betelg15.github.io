---
title: "Hermex 2.5: Hermes 작업을 멈춰도 대기 중인 요청은 남긴다"
slug: "hermex-25-hermes-paused-queue"
date: 2026-12-11T01:10:00+09:00
draft: false
tags: ["Hermes","iOS","AI Agent"]
---

Hermes를 자체 서버에서 운영하는 사용자를 위한 iPhone·iPad 클라이언트 Hermex 2.5가 App Store에 올라왔다. 이번 버전에서 눈에 띄는 건 실행 중인 작업을 중지해도 대기 중인 요청을 바로 이어서 실행하지 않고, 재개를 누를 때까지 보류한다는 점이다.

## 휴대폰은 제어 화면, 서버는 실행 환경

제어 센터·잠금 화면·동작 버튼에서 새 대화를 열거나 다른 앱에서 보낸 자료를 기존 대화로 공유할 수 있다. 입력창 설정에는 프롬프트 캐시 유지 시간을 표시하는 기능도 생겼다. 캐시 시간 표시는 모델 제공사의 비용 할인이나 캐시 적중 보장을 뜻하지 않는다.

Hermex 자체가 휴대폰에서 에이전트를 구동하지는 않는다. 접근할 수 있는 Hermes 호스트는 별도로 필요하며, 앱 소개는 선택적인 푸시 알림에 별도 릴레이가 쓰인다고 설명한다. 장기 작업을 중지할 때 화면의 상태와 실제로 서버 쪽 외부 작업까지 정리됐는지는 나눠 보는 편이 좋다.

[App Store 버전 기록](https://apps.apple.com/us/app/hermex/id6767006319) · [공개 저장소](https://github.com/uzairansaruzi/hermex)
