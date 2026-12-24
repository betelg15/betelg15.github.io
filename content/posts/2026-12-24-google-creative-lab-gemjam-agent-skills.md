---
title: "Google Creative Lab GemJam: 음악 이론과 MIDI를 다루는 에이전트 스킬"
summary: "Google Creative Lab의 공개 저장소는 음악 이론·기보·MIDI·Web Audio용 스킬 컬렉션을 확인해 준다. 모델 출시가 아니라 개발 지침과 도구 묶음이다."
date: "2026-12-24 13:50:00 +0900"
slug: "2026-12-24-google-creative-lab-gemjam-agent-skills"
tags: [AI Agent, Google, MIDI, Music Technology]
---

Google Creative Lab의 공개 GitHub 저장소에 GemJam이라는 음악 관련 에이전트 스킬 컬렉션이 등장했다. 12월 21일 Google for Developers의 공식 영상도 Gemini의 음악적 추론을 탐색한 프로젝트를 소개한다. 12월 23일 보도에 따르면 컬렉션에는 8개 스킬이 포함된다. 현재 확인한 저장소의 상위 README에서 컬렉션의 존재와 용도를 확인했지만, 개별 스킬 8개 전체와 예제의 실행 결과는 직접 검증하지 않았다.

## 코드와 지침을 재사용하는 스킬

공식 저장소는 각 스킬 패키지를 에이전트가 참고하는 지침 문서, 보조 자료, 스크립트로 설명한다. GemJam의 범위에는 음악 이론, 기보, MIDI, Web Audio가 포함된다. 새 음원 모델이나 생성 서비스의 출시가 아니라 특정 분야의 작업을 지원하는 소프트웨어 자료라는 점이 핵심이다.

## 교육·분석 앱 관점

음악 학습용 앱이라면 사용자가 연주한 음의 분석과 오답 안내, 박자 표시, 악보 인터페이스 등 서로 다른 기능을 분리해 평가할 수 있다. 예를 들어 입력 인식의 정확도와 시각적 피드백의 지연을 각각 측정하는 것이 좋다. 이런 기능이 모두 즉시 동작한다거나 높은 정확도를 보장한다는 의미는 아니다.

## 라이선스와 한계

저장소의 라이선스는 Apache-2.0이며, 외부 자료는 각자의 원래 라이선스를 유지한다. 이 라이선스가 저작권 있는 악보나 음원 이용 권한까지 부여하는 것은 아니다. 교육용 분석에서도 적법하게 이용할 수 있는 자료만 쓰고, 음악과 음성 등 입력·출력의 권리를 별도로 확인해야 한다. README는 공식 지원 제품이 아님을 명시한다.

## 출처

- [Google Creative Lab 공식 저장소](https://github.com/googlecreativelab/agent-skills)
- [Google for Developers 공식 GemJam 소개 영상](https://www.youtube.com/watch?v=53M1MRb08bw)
- [The Decoder, 12월 23일 보도](https://the-decoder.com/google-creative-lab-open-sources-eight-skills-that-teach-ai-agents-music-theory-and-browser-audio/)
