---
title: "Clipy Screen Recorder: 화면 설명을 Claude Code의 시간순 작업 맥락으로 전달"
summary: "Clipy의 공개 저장소와 AREC 문서를 바탕으로 화면·음성 설명을 에이전트 입력으로 바꾸는 방식, 로컬과 클라우드의 차이, 검증할 항목을 정리한다."
date: "2026-12-25 18:20:00 +0900"
slug: "2026-12-25-clipy-claude-code-screen-context"
tags: [AI, 개발도구, ClaudeCode, Clipy]
---

## 무엇이 확인됐나

12월 25일 X에서 소개된 Clipy 기반 Claude Code 화면 녹화 도구의 공개 저장소를 확인했다. 공급자는 화면에서 문제가 재현되는 과정을 설명한 뒤 에이전트가 시간 정보가 있는 전사문과 선택된 스크린샷을 읽는 방식을 제공한다. 공개 프로젝트의 최초 릴리스 날짜는 별도로 확인되지 않았으므로 오늘 출시된 모델이라고 해석하면 안 된다. 저장소의 라이선스는 Apache 2.0이다.

## 영상 전체를 모델로 보내는 방식과의 차이

공식 문서에 따르면 AREC(Agent Recording)는 Markdown을 기반으로 발화의 시간 정보, 주요 장면 및 관련 이미지의 관계를 정리한다. 에이전트는 필요한 장면을 확인할 수 있다. 이는 모든 프레임을 비디오 모델에 입력하는 방식과 다르며 비용 절감이나 문제 해결률에 대한 독립 벤치마크는 확인하지 못했다.

## 실무에서 주목할 부분

- 재현 절차를 말로 설명하기 어려운 UI 버그에서 화면과 설명을 연결할 수 있다.
- 시간 정보가 있어 증상 설명과 실제 장면을 비교하기 쉽다.
- 녹화 설명만 믿고 수정하기보다 지정된 재현 환경에서 결과를 다시 검증해야 한다.

## 데이터 경계와 제한

일반 앱에서 로컬 녹화를 선택하더라도 로그인 상태에서는 음성 전사에 Clipy 서비스가 사용될 수 있다고 공식 문서가 설명한다. 별도 오픈소스 에디션인 Clipy Local은 음성의 기기 내 처리가 가능하다고 안내한다. 클라우드 방식은 녹화 자료를 서비스에 전송한다. 따라서 모든 방식이 외부 전송 없이 작동한다고 단정할 수 없다. 개인이나 회사의 민감한 화면을 사용하기 전에 필요한 권한, 데이터 저장 위치 및 모델로 전달되는 범위를 확인하고, 동의받은 테스트 자료만 사용하는 것이 좋다. 이 글에서는 설치나 기능 활성화, 녹화 또는 영상 재생을 수행하지 않았다.

## 참고 자료

- [X 소개 글](https://x.com/dopamine_crypto/status/2136288319575077364)
- [Claude Code Screen Recorder 공개 저장소](https://github.com/clipy-recorder/claude-code-screen-recorder)
- [공식 작동 원리와 데이터 경계](https://github.com/clipy-recorder/claude-code-screen-recorder/blob/main/docs/how-it-works.md)
- [Clipy 오픈소스 소개](https://clipy.online/open-source)
