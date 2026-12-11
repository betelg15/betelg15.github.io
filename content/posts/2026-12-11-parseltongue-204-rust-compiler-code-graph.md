---
title: "Parseltongue 2.0.4, 코딩 에이전트에 Rust 빌드별 호출 관계 제공"
date: 2026-12-11T20:00:00+09:00
summary: "rustc와 rust-analyzer의 근거를 구분해 저장하는 Rust 코드 인덱서입니다."
draft: false
tags: ["Rust","코딩 에이전트"]
---

Parseltongue가 12월 11일 v2.0.4를 공개했습니다. 코딩 에이전트가 Rust 소스의 이름만 찾는 데 그치지 않고, 특정 빌드에서 실제로 어떤 호출이 들어가는지 확인하도록 돕는 도구입니다.

## 소스 검색과 다른 점

같은 파일에도 Cargo 기능 플래그에 따라 서로 다른 함수 호출이 남을 수 있습니다. Parseltongue는 빌드가 가능한 경우 rustc의 중간 표현을 읽고, 편집 중 깨진 코드에서는 rust-analyzer가 해석한 결과를 별도 근거로 표시합니다. 2.0.4 릴리스는 6개 테이블 스키마, 소스 위치로 해석한 구현 정보, 검사 기능 변경을 명시합니다.

## 확인할 경계

빌드 옵션이 달라지면 그래프도 달라집니다. 에이전트에 결과를 줄 때는 어떤 기능 플래그로 인덱싱했는지와 컴파일러가 확인한 결과인지 함께 표시하는 것이 중요합니다. 대상 프로젝트에서 실제 인덱싱은 실행하지 않았고, 배포 바이너리와 라이선스 조건은 사용 전에 확인해야 합니다.

[Parseltongue 릴리스](https://github.com/that-in-rust/parseltongue-rust-LLM-companion/releases) · [프로젝트 문서](https://github.com/that-in-rust/parseltongue-rust-LLM-companion)
