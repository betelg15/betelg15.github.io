---
title: "Supabase 공식 SDK 6종 발표, Kotlin v4 그룹 변경과 Go 알파"
date: 2026-12-12T00:50:00+09:00
tags: ["Supabase","SDK","Kotlin"]
summary: "Kotlin v4와 Go v0.1은 알파, Flutter v3와 Terraform은 베타로 발표됐습니다. Kotlin의 Maven 그룹과 패키지는 io.supabase로 바뀝니다."
draft: false
---

## 공식 지원과 안정 버전은 다릅니다

Supabase는 12월 11일 Flutter·Swift·Python·Kotlin·Go SDK와 Terraform 제공자까지 여섯 항목의 공식 발표를 냈습니다. Flutter v3와 Terraform 제공자는 베타이며, Swift v3·Python v3·Kotlin v4·Go v0.1은 알파입니다. 공식 팀이 관리하기 시작했다는 사실이 API 호환성을 보장한다는 뜻은 아닙니다.

Kotlin v4는 Maven 그룹과 패키지 이름이 io.supabase로 바뀝니다. 아티팩트 ID는 유지되며, 공급자는 3.x가 저장한 로그인 세션을 v4가 읽을 수 있다고 안내합니다. Gradle은 3.x 모듈과 섞였을 때 빌드를 멈출 수 있으므로 플러그인과 관련 모듈을 함께 점검해야 합니다.

## 업그레이드 시 볼 점

이미 Kotlin 클라이언트를 운영한다면 새 그룹으로 바꾼 별도 브랜치에서 로그인 복구, Realtime 재구독, 의존성 충돌을 먼저 검증하는 편이 좋습니다. 신규 Go 사용도 알파라는 점을 감안해 필요한 서비스 범위를 확인한 뒤 도입할 대상입니다.

- [Supabase 공식 SDK 발표](https://supabase.com/blog/official-supabase-sdks)
- [Kotlin v4 알파 변경 안내](https://supabase.com/changelog/supabase-kt-v4-alpha)
