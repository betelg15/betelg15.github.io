---
title: "Strands Rust 에이전트 AWS Lambda 실험: 55ms 콜드 스타트는 무엇을 측정했나"
summary: "개발자가 공개한 Rust ARM64 Lambda 실험과 Strands 팀 공식 비교를 대조했다. 초기화 55.43ms, 최대 메모리 34MB의 조건과 전체 작업 시간을 구분한다."
date: "2026-12-30 02:10:00 +0900"
slug: "2026-12-30-strands-rust-lambda-cold-start-case"
tags: ["AWS", "Rust", "Strands", "Lambda", "AI 에이전트", "서버리스"]
---

## 핵심 소식

개발자 Francesco Ciulla는 Strands Harness SDK의 Rust 버전으로 에이전트를 구현해 AWS Lambda ARM64에 배포한 사례를 X에 공유했다. 12월 21일 본인이 공개한 영상 설명 및 측정 결과를 확인했다. AWS 파트너 콘텐츠이며 별도의 독립 반복 실험은 아니다.

## 개발자 사례와 공식 비교

공개 사례에서 CloudWatch 초기화 시간은 55.43ms, 최대 메모리 사용량은 34MB, 컴파일된 ARM64 바이너리는 19MB라고 보고됐다. 개발자는 Bedrock 모델 호출과 GitHub 공개 저장소 데이터를 조회하는 도구를 결합했고, 별도의 작성 글에서 도구 실행 및 모델 추론을 포함한 전체 작업 시간은 8.8초였다고 설명했다.

Strands 개발팀의 11월 30일 공식 발표에도 별도의 비교가 있다. ARM64 Lambda, 1,024MB 설정, Bedrock의 Amazon Nova를 사용한 동일 에이전트의 100회 실행 중앙값이다.

| 지표 | Rust | TypeScript | Python |
|---|---:|---:|---:|
| 콜드 스타트 | 50ms | 635ms | 2,428ms |
| 최고 메모리 사용량 | 48MB | 195MB | 192MB |

이는 공식 개발팀 측정과 개인 파트너 사례가 대체로 비슷한 초기화 시간을 보여준다는 의미다. 사용자 응답 또는 모델의 추론이 55ms 안에 끝났다는 뜻은 아니다. 34MB와 48MB는 서로 다른 프로그램에서 측정된 수치다.

## 개발·운영 관점

Strands Harness는 구성된 에이전트 환경이고 SDK는 그 아래 실행 루프와 도구·모델 연결을 제공한다. Rust는 v0.1.0 개발자 프리뷰로 공개돼 API 변경 가능성이 있다. 공식 빠른 시작 문서는 Rust 1.96 이상을 요구하며 기본 모델 제공 경로는 Bedrock이다.

서버리스에서 초기화 오버헤드와 메모리를 낮추는 것은 자주 종료·재시작되는 작업에 유용할 수 있다. 그러나 운영 비용을 판단할 때에는 모델의 입력·출력 사용량, 도구 호출 시간, 전체 함수 실행 시간, 메모리 설정과 동시 실행 조건을 따로 측정해야 한다. 이번 확인은 SDK 공식 문서와 작성자 시연에 기반하며 해당 저장소를 실행하거나 실제 AWS 요금을 측정하지 않았다.

## 출처

- [개발자 X 발표](https://x.com/FrancescoCiull4/status/2137912899448537162)
- [개발자 12월 21일 시연 영상 및 측정 결과](https://www.youtube.com/watch?v=Yq98ZI4cb-E)
- [개발자 LinkedIn 공개 설명](https://it.linkedin.com/in/francesco-ciulla-roma)
- [Strands 공식 Rust 지원 발표 및 비교](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/)
- [Rust SDK 공식 문서](https://strandsagents.com/docs/user-guide/sdk/quickstart/rust/)
