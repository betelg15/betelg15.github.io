---
title: "A2UI Decision Models: 화면 선택과 내용 생성을 분리하는 실험적 SDK"
summary: "Google이 소개한 A2UI 실험적 확장은 화면 템플릿 선택을 결정 모델에 맡긴다. 16개 구조화 화면 시험에서 기존 방식과 동일한 93.8% 통과율, 입력 토큰 약 12분의 1을 보고했다."
date: "2026-12-25 02:10:00 +0900"
slug: 2026-12-25-a2ui-decision-models-experimental
tags: [AI Agent, Generative UI, Python, Open Source]
---

Google은 12월 21일 [A2UI 결정 모델 활용법](https://developers.googleblog.com/en/using-decision-models-with-a2ui/)을 공개했다. 기존 Python Core와 Agent SDK의 검증 기능 업데이트와는 별도로, UI를 만드는 과정 자체를 가볍게 하려는 방식이다. [PyPI](https://pypi.org/project/a2ui-agent-experimental/)에서 12월 22일 공개된 실험 패키지 0.2.1을 확인했다. Python 3.10 이상, Apache-2.0이다.

## 무엇이 달라지나

A2UI는 앱에 등록된 컴포넌트로 에이전트의 응답을 화면에 그린다. 기존 Express 방식은 LLM이 화면 구조와 데이터를 생성한다. 새 확장은 미리 정의된 카드 중 어떤 것을 쓸지, 어떤 필드가 필요한지 등을 별도의 선택 문제로 나누고, 자유로운 텍스트 생성이 필요한 부분에는 LLM을 사용한다. 선택 결과의 확신도가 낮으면 기존 생성 방식이나 일반 텍스트로 돌아갈 수 있다.

## 공식 측정 결과

| 항목 | Google이 제시한 결과 |
| --- | --- |
| 구조화 화면 16종 | DecisionFormat과 Express 모두 93.8% 통과 |
| 입력 토큰 | DecisionFormat이 약 12분의 1 |
| Typeahead 샘플 30개 배치 (배치당 약 5개 질문) | Jev 중앙값 113ms, Gemini Decision 2 중앙값 317ms |

이 수치는 해당 샘플과 시험 조건의 결과다. 실제 화면의 전체 응답시간, 운영비용, 모든 화면의 정확도가 같은 비율로 개선된다는 근거는 아니다. 특히 Jev와 Gemini의 결과는 서로 다른 입력 지원 범위를 고려해야 한다.

## 제품 개발에서 볼 점

상담 내역, 결제 조회, 예약 요청처럼 반복되는 화면은 미리 정의하고, 예외적인 요청만 자유 생성에 맡기는 구조를 검토할 수 있다. 실제 서비스에서는 화면 표시까지 걸린 시간의 p95, 잘못된 필드 선택, 템플릿 미지원 비율, 요청당 비용을 따로 측정하는 것이 좋다. 화면에서 버튼이 나타났다는 사실이 업무 수행 권한을 의미하지 않으므로 인증과 서버 측 업무 검증은 별도로 유지해야 한다.

이 패키지는 아직 실험적이며 공개 API가 바뀌거나 삭제될 수 있다. 운영 서비스에 바로 적용하기보다 작은 샘플로 구분해 테스트할 만하다. 독립적인 재현 실험은 수행하지 않았다.

## 출처

- [Google Developers Blog, 2026-12-21](https://developers.googleblog.com/en/using-decision-models-with-a2ui/)
- [A2UI Decision Models 공식 문서](https://a2ui.org/guides/decision-models/)
- [a2ui-agent-experimental 0.2.1](https://pypi.org/project/a2ui-agent-experimental/0.2.1/)
