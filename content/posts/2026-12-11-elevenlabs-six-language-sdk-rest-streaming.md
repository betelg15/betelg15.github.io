---
title: "ElevenLabs, Java·Go·Rust 등 공식 SDK 6종 추가"
date: 2026-12-11T23:00:00+09:00
tags: ["ElevenLabs","SDK","음성 AI"]
summary: "음성 API를 같은 명세로 생성한 공식 SDK가 8개 언어로 늘었다. Java는 1.2.1, 이번 다른 신규 SDK는 1.2.0이다."
draft: false
---

ElevenLabs의 [공식 변경 기록](https://elevenlabs.io/docs/changelog/2026/12/7)은 기존 Python·TypeScript에 Go, Java, C#(.NET), Ruby, PHP, Rust 공식 SDK를 추가했다고 안내한다. 12월 11일 개발자 계정의 소개가 최초 출시일은 아니다. 문서에 명시된 최신 버전은 Java 1.2.1과 나머지 신규 5종 1.2.0이며, 12월 8일자 API 정의를 반영한 버전이다.

## 개발자에게 달라지는 점

공통 REST 명세에서 생성된 타입 있는 클라이언트로 음성 스트리밍, WebSocket API, 상담 에이전트·도구 정의를 연결할 수 있다. 새 버전은 Issues, Reception과 사용량 제한 API 클라이언트도 추가했다. JVM 팀은 Maven Central의 io.elevenlabs:elevenlabs-java를 쓸 수 있다. 문서 기준 최소 버전은 Java 8, Go 1.22, Ruby 3.3, PHP 8.1이다.

SDK가 추가됐다고 음성 모델을 로컬에서 구동하거나 API 호출이 무료가 되는 것은 아니다. [공식 시작 가이드](https://elevenlabs.io/docs/eleven-api/quickstart/)로 스트리밍 종료·재시도 처리부터 검증하고, API 키는 서버에서 관리하는 편이 안전하다.
