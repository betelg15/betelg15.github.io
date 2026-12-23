---
title: "A2UI Python Core 0.10·Agent SDK 0.15: 생성형 UI의 타입과 상태 검증 강화"
summary: "12월 22일 공개된 A2UI Python 패키지 업데이트는 컴포넌트 ID, null 처리와 카탈로그 갱신 규칙을 변경했다. 기존 에이전트는 호환성 테스트가 필요하다."
date: "2026-12-23 21:20:00 +0900"
slug: 2026-12-23-a2ui-python-core-010-agent-sdk-015
tags: [AI Agent, Generative UI, Python, Open Source]
---

A2UI 프로젝트는 2026년 12월 22일 Python 패키지인 a2ui-core 0.10.0과 a2ui-agent-sdk 0.15.0을 함께 공개했다. 소셜 미디어에서 언급되는 2만 스타보다 개발자가 실제로 확인할 변화는 서버가 생성하는 화면의 상태와 타입에 관한 것이다. [공식 릴리스](https://github.com/a2ui-project/a2ui/releases)와 [Core 패키지](https://pypi.org/project/a2ui-core/0.10.0/), [Agent SDK 패키지](https://pypi.org/project/a2ui-agent-sdk/0.15.0/)에서 버전을 확인할 수 있다.

## A2UI는 무엇인가

모델이 매번 HTML이나 실행 코드를 작성하는 대신, 사용할 카드·버튼·입력 필드와 데이터의 구조를 JSON으로 전달한다. 앱은 자신이 등록한 컴포넌트로 그 화면을 구성한다. 같은 화면 구조를 React나 모바일 앱 등 서로 다른 렌더러에 연결하려는 접근이다. 결제 승인이나 업무용 입력 폼처럼 텍스트 답변만으로 불편한 작업에 적용할 수 있다. 실제 업무 수행 권한은 별도로 서버에서 검증해야 한다.

## 이번 Python 릴리스의 변화

- Core: 뒤늦게 등록된 호환 카탈로그가 기존 화면에도 반영된다. 기존 화면의 카탈로그 집합이 고정된다고 가정했던 코드라면 동작을 확인해야 한다.
- Core: 표현식의 null 값이 빈 문자열이 아닌 Python None으로 들어온다. 사용자 지정 함수의 빈 값 처리 결과가 바뀔 수 있다.
- Core: 데이터 모델의 잘못된 경로 갱신이 중간 상태를 남기지 않도록 수정했다.
- Agent SDK: 화면 구성 과정에서 명시적 컴포넌트 ID 중복을 오류로 처리한다. 함수 반환 타입과 필드 타입 검증도 엄격해졌다.
- Agent SDK 0.15.0은 Core 0.10.x를 요구한다. 두 패키지를 함께 검토해야 한다.

## 도입 관점

프로덕션 에이전트에서는 입력 폼의 일부만 변경될 때 값이 유지되는지, 기존 화면에 새 카탈로그가 적용되는지, null과 빈 문자열이 구분되는지, 중복 ID가 정상적으로 거부되는지 테스트할 만하다. 사용자에게 보이는 화면과 실제 업무 API의 상태가 분리되지 않도록 확인하는 것이 중요하다.

이번 버전은 Python SDK 업데이트이며 모든 클라이언트 렌더러가 동시에 새 프로토콜로 전환됐다는 의미는 아니다. 패키지 설명에서 v1.0 지원이 명시되어 있지만, 실제 연결할 호스트와 렌더러의 지원 버전을 별도로 확인해야 한다. 독립적인 응답속도 측정치는 이번 자료에서 확인하지 못했다.

## 출처

- [A2UI 공식 저장소](https://github.com/a2ui-project/a2ui)
- [A2UI 공식 릴리스](https://github.com/a2ui-project/a2ui/releases)
- [a2ui-core 0.10.0](https://pypi.org/project/a2ui-core/0.10.0/)
- [a2ui-agent-sdk 0.15.0](https://pypi.org/project/a2ui-agent-sdk/0.15.0/)
