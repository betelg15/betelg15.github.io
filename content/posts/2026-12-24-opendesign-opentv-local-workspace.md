---
title: "OpenDesign OpenTV: 영상 제작 단계를 편집 가능한 작업공간으로 통합"
summary: "OpenDesign은 12월 23일 OpenTV 공식 발표에서 장면별 편집과 200개 이상 템플릿을 소개했다. 편집기 라이선스와 모델 이용 비용은 별개다."
date: "2026-12-24 19:10:00 +0900"
slug: "2026-12-24-opendesign-opentv-local-workspace"
tags: [AI Video, Open Source, Creative Tools]
---

## 공식 발표와 실제 공개 시점

OpenDesign이 12월 23일 배포한 공식 보도자료에서 OpenTV와 200개 이상의 템플릿을 소개했다. 다만 프로젝트의 공개 커뮤니티 안내는 이미 12월 16일에 게시됐다. 23일은 공식 발표 시점이며 최초 코드 공개일과 동일하지 않다.

## 무엇을 제공하나

OpenTV는 짧은 영상과 모션 코믹 제작에서 대본, 스토리보드, 키프레임, 영상 생성, 최종 편집을 하나의 작업공간으로 묶는 도구다. 장면 단위로 편집할 수 있으므로 전체 프로젝트를 다시 만들지 않고 일부 장면을 수정하는 흐름을 지향한다. 공식 발표는 Codex와 Claude Code를 포함한 20개 이상의 코딩 에이전트와 MCP/CLI 연결을 지원한다고 설명한다.

OpenMotion과 OpenGame은 별도 프로젝트이며, OpenDesign Router는 모델 서비스 연결을 제공하는 별도 계층이다. OpenTV 자체가 새 영상 생성 모델인 것은 아니다.

## 비용과 권리

공식 소프트웨어는 Apache 2.0 기반이지만 외부 모델을 이용하면 공급자의 비용 및 약관이 적용된다. 로컬 프로젝트 저장과 모델의 완전 오프라인 실행도 구분해야 한다. 템플릿·참조 미디어·생성 결과의 이용 권리는 소프트웨어 라이선스와 동일하다고 가정할 수 없다.

## 개발 관점

장면 단위 재작업이 가능한 구조는 반복 제작 과정에서 승인에 필요한 시간과 폐기되는 생성 결과를 줄일 수 있다는 가설을 제시한다. 실제로는 같은 길이와 품질 기준의 프로젝트를 비교해 승인된 장면당 비용, 수정 횟수, 전체 작업 시간을 측정해야 한다. 공식 발표의 생산비 절감 홍보 문구를 독립 검증 결과로 해석해서는 안 된다.

## 출처

- [OpenDesign 공식 보도자료 (2026-12-23)](https://www.globenewswire.com/news-release/2026/12/23/3426769/0/en/opendesign-launches-opentv-with-200-templates-to-expand-its-open-source-ai-creative-suite.html)
- [OpenTV 공식 GitHub 저장소](https://github.com/nexu-io/opentv)
- [OpenTV 공개 커뮤니티 안내 (2026-12-16)](https://github.com/nexu-io/opentv/discussions/326)
