---
title: "UnrealCodeGraph 0.1.0 공개: Unreal C++ 호출 관계를 로컬 MCP로 탐색하기"
summary: "Windows x64에서 Unreal Engine C++과 Blueprint의 참조를 SQLite 인덱스로 탐색하는 MIT 라이선스 도구가 공개됐다. 읽기 전용 MCP와 개발자 자체 벤치마크의 조건을 살펴본다."
date: "2026-12-29 03:10:00 +0900"
slug: "2026-12-29-unrealcodegraph-0-1-0-local-code-mcp"
tags: ["AI", "MCP", "Unreal Engine", "C++", "Game Development"]
---

12월 27일 Naotsun이 UnrealCodeGraph의 첫 공개 버전 0.1.0을 출시했다. 코딩 에이전트가 엔진 전체의 파일을 무작정 읽는 대신, 개발자가 사용하는 코드 탐색 인덱스를 함께 조회하도록 만드는 접근이다.

## 무엇이 제공되는가

- Windows x64용 데스크톱 앱, 브라우저 UI, CLI와 읽기 전용 MCP 서버가 동일한 로컬 SQLite 인덱스를 사용한다.
- 함수 선언과 호출 후보, 상속 관련 코드, 서로 다른 엔진 버전 간의 차이를 탐색한다. 지원되는 uncooked UE5 Blueprint 자산에서 C++ 참조를 찾아 대응하는 소스 후보를 확인할 수도 있다.
- Tree-sitter 기반 구문 분석과 선택된 번역 단위에 대한 추가 Clang 분석을 제공한다. 후자의 정확도는 생성 헤더, UBT 응답 파일 및 실제 빌드 환경에 의존한다.
- 원본 프로젝트 소스 변경 없이 인덱스를 갱신할 수 있으며, 샘플 탐색에는 Unreal Engine 설치가 필요하지 않다. 도구 원본 코드는 MIT 라이선스다.

## 자체 평가의 해석

공개 README의 여섯 문항 C++ 조회 과제에서 Codex, Claude Code, Antigravity 모두 18점 만점을 기록했다. 개발팀이 각 방식으로 세 번 실행한 중앙값을 비교한 결과다.

| 에이전트 | 도구 호출 감소 | 소요 시간 감소 | 처리 토큰 감소 |
|---|---:|---:|---:|
| Codex | 92.9% | 15.7% | 40.4% |
| Claude Code | 95.0% | 59.5% | 55.5% |
| Antigravity | 81.8% | 32.1% | 7.3% |

비교 시간에는 초기 인덱스 구축이 포함되지 않는다. 방식별 프롬프트도 달랐고, 별도 코드 편집 과제에서는 오히려 그래프 도구의 처리 토큰이 증가했다. 이 결과는 특정 조회 과제에서의 잠재적 효율을 보여 주며 일반적인 개발 비용 절감률을 증명하지는 않는다.

## 실무에서 확인할 점

함수명이 같거나 오버로드·동적 디스패치·조건부 컴파일이 있으면 구문 수준의 연결 후보가 실제 런타임 호출 관계와 다를 수 있다. 에이전트는 원본 소스와 빌드 조건을 함께 확인해야 한다. 로컬 인덱스에는 파일 경로와 소스 일부가 담길 수 있고, 연결된 AI 클라이언트가 조회한 내용을 모델 제공자에게 전달할 수도 있다. 읽기 전용 MCP가 곧 외부 전송 없음이라는 뜻은 아니다.

현재 공개 패키지는 Windows x64 대상이며, 개발 도구가 전혀 없는 깨끗한 Windows에서의 검증은 아직 완료되지 않았다고 릴리스가 명시한다. macOS용 실행 파일이나 독립적인 장기 성능 검증은 확인하지 못했다.

대규모 Unreal 프로젝트에서 에이전트가 변경할 코드와 영향 범위를 찾는 비용을 낮추는 데 유용할 가능성이 있다. 실제 적용 전에는 동일한 질문과 프롬프트로 인덱스 초기 비용, 반복 조회 정확도, 호출·토큰·시간을 함께 비교하는 편이 좋다.

## 출처

- [개발자 발표](https://x.com/Naotsun_UE/status/2137572549756383240)
- [공식 v0.1.0 릴리스](https://github.com/Naotsun19B/UnrealCodeGraph/releases/tag/v0.1.0)
- [공식 저장소 및 README](https://github.com/Naotsun19B/UnrealCodeGraph)
- [개발자 벤치마크](https://github.com/Naotsun19B/UnrealCodeGraph/blob/master/BENCHMARK.md)
