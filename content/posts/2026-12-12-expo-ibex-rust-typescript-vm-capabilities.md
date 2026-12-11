---
title: "Expo Ibex: Rust에 내장하는 JIT 없는 TypeScript VM"
date: 2026-12-12T01:50:00+09:00
tags: ["Expo","Rust","TypeScript"]
summary: "호스트 데이터를 직접 공유하고 모듈별로 권한을 부여하는 에이전트용 런타임."
draft: false
---

Expo가 **Ibex**를 일반에 소개했다. Rust 애플리케이션에 내장되는 JavaScript·TypeScript 런타임으로, JIT 없이 실행하며 호스트와 스크립트가 데이터를 직접 공유하도록 설계됐다. Expo가 소개한 약 3MiB는 런타임 규모로, 모든 앱의 최종 크기를 보장하지 않는다.

Ibex는 패키지별로 허용 기능을 부여하는 권한 모델을 제공한다. 개발 도구에는 구조화 JSON 출력이 있어 코딩 에이전트가 실행 결과를 읽을 수 있다. 권한을 나눈다는 설명은 기존 Node.js 패키지의 완전 호환이나 독립 보안 검증을 뜻하지 않는다.

앱에 스크립팅을 내장하는 팀은 필요한 호스트 함수만 노출한 상태에서 호환성과 데이터 교환 성능을 평가할 수 있다. 저장소는 MIT 라이선스다.

- [Expo Ibex 코드와 설계 문서](https://github.com/expo/ibex)
