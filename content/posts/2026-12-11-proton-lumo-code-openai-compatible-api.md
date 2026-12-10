---
title: "Proton Lumo Code: 코딩 에이전트 공개와 API의 데이터 경로"
slug: "proton-lumo-code-openai-compatible-api"
date: 2026-12-11T01:40:00+09:00
draft: false
tags: ["Proton","코딩 에이전트","API"]
summary: "Proton 모델, 외부 모델, 로컬 모델을 선택할 때 프로젝트 데이터의 처리 경로가 달라집니다."
---

Proton은 12월 10일 터미널용 코딩 에이전트 **Lumo Code**와 OpenAI 호환 **Lumo API**를 공개했습니다. 에이전트는 프로젝트 파일을 읽고 수정하며 명령과 테스트를 실행할 수 있습니다. 변경 사항은 검토 화면에서 볼 수 있고, Plan은 파일 편집 없이 방향을 검토하는 모드이며 Ask는 변경이나 명령 실행 전 확인을 받는 모드입니다. Zed 등 Agent Client Protocol을 지원하는 편집기에서도 연결할 수 있습니다.

## 로컬에서 실행하는 도구와 로컬에서 추론하는 모델은 다릅니다

Proton 모델을 고르면 요청은 Proton의 유럽 추론 서버에서 처리됩니다. 다른 제공자의 모델을 고르면 그 제공자의 정책을 따릅니다. Ollama 또는 LM Studio의 로컬 모델도 선택할 수 있지만, 연결한 MCP나 다른 외부 도구의 데이터 경로까지 자동으로 로컬이 되는 것은 아닙니다. Proton은 선택적 마스킹 모드를 제공하지만, 프로젝트에만 쓰는 비밀 값이나 고객 정보가 빠짐없이 가려진다는 의미는 아닙니다.

기존 앱에서 API를 검토할 때는 OpenAI 호환이라는 설명만으로 기능이 완전히 동일하다고 보지 않는 편이 좋습니다. 실제로 사용하는 도구 호출, 스트리밍 이벤트, 오류 응답과 사용량 집계부터 확인할 수 있습니다.

- [Proton 공식 발표](https://proton.me/blog/lumo-code-api) · [제품 설명](https://proton.me/lumo/code)
