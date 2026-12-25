---
title: "Knowledge Compiler 1.4.6: AI 에이전트의 프로젝트 기억을 Markdown에 보관하기"
summary: "GoogleCloudPlatform 공개 저장소의 12월 22일 릴리스는 OKF 문서 메타데이터 보존과 Windows·macOS 동작을 개선했다. 로컬 문서 저장과 모델의 완전한 오프라인 실행은 다르다."
date: "2026-12-25 20:40:00 +0900"
slug: 2026-12-25-knowledge-compiler-146-okf-notes
tags: [AI, Agent, Knowledge Base, Markdown, Developer Tools]
---

## 무엇이 공개됐나

Knowledge Compiler는 PDF, 프레젠테이션, Office 문서, 개발 중 정리한 내용을 읽기 쉬운 Markdown 지식 저장소로 정리하는 도구다. GoogleCloudPlatform 조직의 공개 저장소에서 확인할 수 있으며, 12월 22일 21:55 UTC에 v1.4.6이 릴리스됐다. 저장소는 이 프로젝트가 Google의 공식 지원 제품은 아니라고 명시한다.

## 프로젝트 지식을 유지하는 방식

Open Knowledge Format(OKF) v0.3을 사용하는 이 도구는 원본 자료, 정리된 지식 노트, 목차와 변경 기록을 구분한다. 매번 PDF 전체를 모델에 전달하는 대신 필요한 노트를 찾아 관련 문서와 연결하는 것이 목표다. 문서 검색 기능과 지식 그래프를 표시하는 브라우저 화면도 제공한다.

## 최신 버전에서 바뀐 점

- 예약된 목차와 변경 기록 파일이 다른 작업에서 일반 공유 문서로 잘못 취급되지 않도록 보호하는 동작을 보완했다.
- OKF v0.3의 생성 정보 형식과 기존 문서 형식을 함께 처리하도록 검사를 개선했다.
- Windows의 문자 인코딩 문제, macOS에서 지식 그래프를 열 때의 지연 등을 수정했다.
- Linux·macOS·Windows 세 운영체제에 대한 테스트 자동화를 확대했다.

이전 v1.4.5(12월 18일)에서는 여러 코딩 에이전트가 같은 형식의 스킬을 이용할 수 있도록 호환성을 확대했다.

## 확인할 점

저장소에 표시된 Apache-2.0 라이선스와 로컬 Markdown 저장은 특정 모델의 장기 기억 기능과는 다르다. 모델 자체가 기억력을 높였다는 발표도 아니며, 외부 모델이나 선택적인 클라우드 기능을 사용한다면 자료 처리 위치와 접근 권한을 별도로 확인해야 한다. 사람이 검증한 자료와 AI가 요약한 자료를 분리하고 출처를 남기는 용도로 이해하는 것이 적절하다. 이번 릴리스에서 실제 업무의 검색 정확도나 비용 절감률을 독립적으로 측정하지는 않았다.

## 출처

- [Knowledge Compiler 공식 공개 저장소](https://github.com/GoogleCloudPlatform/knowledge-compiler)
- [v1.4.6 릴리스 및 변경 내역](https://github.com/GoogleCloudPlatform/knowledge-compiler/releases/tag/v1.4.6)
- [프로젝트 문서](https://googlecloudplatform.github.io/knowledge-compiler/)
- [X에서 확인한 공개 게시물](https://x.com/YanzhuT95936/status/2136292630036443192)
