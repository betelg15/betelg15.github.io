---
title: "DeviceRouter 공개 예고: 여러 모바일 테스트 환경을 한 API로 연결"
slug: "agent-device-devicerouter-private-preview-mobile-tests"
date: 2026-12-11T03:30:00+09:00
draft: false
tags: ["모바일 테스트","에이전트","DeviceRouter"]
summary: "iOS 시뮬레이터와 Android 에뮬레이터 공급자를 한 접점으로 묶는 비공개 프리뷰다. 일반 공개·실기기 지원은 확인되지 않았다."
---

agent-device 개발자가 12월 10일 DeviceRouter를 소개했다. 에이전트에서 여러 업체의 클라우드 iOS 시뮬레이터와 Android 에뮬레이터를 쓰도록, 접속 주소와 API 키를 한 곳으로 모으는 구상이다. 제작자는 Limrun, Expo, Revyl, run.cloud를 초기 연동 대상으로 명시했다.

## 접속 가능 여부와 운영 비용은 별개다

발표에서 공급자 정가에 중간 마진을 붙이지 않는다고 설명했다. 무료라는 뜻이 아니며, 실제 공급자별 시간 단가나 지역, 지원 OS 버전과 동시 실행 한도는 공개 발표만으로 확인되지 않는다. 12월 10일 확인 시 서비스 링크는 비밀번호가 필요한 비공개 프리뷰로 연결됐다. 일반 이용 가능이나 기기 실행 성공을 확인한 것은 아니다.

정식 이용이 열리면 같은 앱 빌드에서 설치 성공률, 실행 환경 준비 시간, 영상·로그 확보, 실패 후 환경 초기화 여부를 비교할 만하다. 시뮬레이터에서 통과했다고 카메라·센서·푸시나 실제 기기 성능까지 보장되지는 않으므로 릴리스 검증에 실기기 단계를 남겨야 한다.

출처: [제작자 공개 발표](https://x.com/thymikee/status/2131088748536291785) · [DeviceRouter 프리뷰 접속 페이지](https://agent-device.dev/router)
