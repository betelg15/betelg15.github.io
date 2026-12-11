---
title: "Ante 0.4.5: 로컬 코딩 에이전트의 워크트리 표시와 모델 선택 개선"
date: 2026-12-11T17:10:00+09:00
summary: "단일 Rust 실행 파일의 로컬 GGUF 모드와 0.4.5 변경 사항을 구분해 살펴봅니다."
draft: false
tags:
  - "Coding Agent"
  - "GGUF"
  - "Rust"
---

Antigma Labs가 12월 10일 UTC에 [Ante v0.4.5](https://github.com/AntigmaLabs/ante/releases/tag/v0.4.5)를 공개했다. Ante는 외부 런타임 의존성 없는 단일 Rust 실행 파일을 배포하는 터미널 코딩 도구다. 저장소의 약 15MB는 압축된 도구 다운로드 크기이며, 모델 가중치는 포함하지 않는다.

## 이번 릴리스의 변경

연결된 Git 워크트리에서는 상태줄이 프로젝트와 워크트리를 구분한다. 체크아웃을 찾을 때 현재 작업 디렉터리만 보지 않고 가장 가까운 Git 표시를 기준으로 삼는다. 오프라인 모델을 불러올 때 지원 빌드와 실제 llama.cpp 빌드가 맞지 않으면 오류에 두 빌드를 모두 표시한다. 모델 선택 메뉴에는 MiniMax M4와 OpenRouter의 Qwen4-35B-A3B가 추가됐다. 이는 해당 모델을 로컬에 함께 배포한다는 뜻은 아니다.

## 도입할 때

로컬 GGUF는 모델과 지원되는 추론 엔진을 별도로 준비해야 한다. 코드가 외부로 나가면 안 되는 팀은 로컬 설정을 확인하고 외부 제공자 경로와 구분한 뒤, 먼저 읽기 전용 프로젝트에서 모델 품질과 지연을 분리해 평가할 만하다. 코어 소스는 Apache-2.0으로 공개되며, 모델의 라이선스는 별도다.

출처: [공식 v0.4.5 릴리스](https://github.com/AntigmaLabs/ante/releases/tag/v0.4.5) · [프로젝트 README](https://github.com/AntigmaLabs/ante) · [공개 X 게시물](https://x.com/hsianghui/status/2131292230140981388)
