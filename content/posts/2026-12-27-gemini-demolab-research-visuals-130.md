---
title: "Gemini DemoLab 1.3.0: 조사 결과를 시각 자료로 만드는 research-visuals 스킬"
summary: "Gemini 팀의 공개 스킬 저장소에 12월 21일 research-visuals가 합쳐졌다. 97.5%는 AI 심사 선호도이며 사실 정확도 97.5%를 뜻하지 않는다."
date: "2026-12-27 22:00:00 +0900"
slug: "2026-12-27-gemini-demolab-research-visuals-130"
tags: ["Google", "Gemini", "Agent Skills", "Research", "Visualization"]
---

## Google이 공개한 것은 무엇인가?

최근 X에서 Google의 AI 데모 제작 지침이 공개됐다는 소식이 다시 공유되고 있다. 실제로 Gemini 팀은 공개 저장소 DemoLab에 연구·프론트엔드·시각화에 필요한 에이전트 스킬을 제공한다. 12월 21일 병합된 PR #10에서 `research-visuals`가 추가되고 플러그인 버전이 1.3.0으로 변경된 사실을 확인했다. 따라서 저장소 전체가 오늘 처음 공개됐다는 설명과는 구분해야 한다.

## 네 가지 스킬의 역할

- `deep-research`: 복잡한 질문을 여러 조사 단위로 나누어 근거를 확인하고 출처가 있는 보고서를 만드는 데 사용한다.
- `gemini-frontend-design`: 웹 인터페이스의 구성, 색상, 글꼴, 이미지와 상호작용 방향을 잡는다.
- `nano-banana-parallax`: 사진과 투명 배경 요소를 여러 깊이의 화면 레이어로 결합하고 스크롤에 반응하는 웹 화면을 구성한다.
- `research-visuals`: 검증된 자료를 그래프·지도·도해로 정리하되, 읽을 수 있는 표 데이터는 별도로 유지하는 방식을 제시한다.

## 97.5%라는 수치의 의미

저장소의 자체 평가 설명에 따르면 40개 주제에 대해 Gemini 4 모델을 멀티모달 평가자로 사용했다. 기존 조사 결과에 렌더링한 Mermaid 도표를 붙인 방식과 비교했을 때, 새 시각화 스킬을 추가한 출력이 80개의 방향별 비교 중 78개에서 선호됐다. 이는 **시각 자료를 포함한 결과물의 비교 선호도**다. 조사한 주장의 97.5%가 사실이라는 의미는 아니다.

별도로 DeepSearchQA 일부 5개 문제에서 측정한 정확도는 5/5를 유지했고, 명시적으로 텍스트만 요구한 경우에는 시각 자료를 만들지 않았다고 보고한다. 5개 사례 결과를 전체 질문으로 일반화할 수 없으며 평가자가 AI라는 점도 고려해야 한다.

## 제품 관점

연구와 시각화는 역할을 분리하는 편이 재검증에 유리하다. 보고서의 숫자는 먼저 원본을 확인하고, 그래프는 그 숫자에 맞는 축과 단위로 표시하는 것이 중요하다. 예쁜 결과물이 데이터 정확성을 보증하지 않으므로 동일한 자료로 표와 그래프의 값 일치율, 잘못된 축·범례, 이해에 필요한 시간을 비교할 만하다.

DemoLab은 Apache 2.0 라이선스의 공개 저장소지만 Google이 정식으로 지원하는 제품은 아니라고 명시한다. 별도의 모델 API 사용이나 외부 도구 실행이 필요한 기능은 비용 및 권한 범위를 확인해야 한다.

## 출처

- [Gemini DemoLab 공개 저장소](https://github.com/google-gemini/demolab)
- [12월 21일 research-visuals 병합 PR #10](https://github.com/google-gemini/demolab/pull/10)
- [플러그인 버전 정보](https://github.com/google-gemini/demolab/blob/main/plugin.json)
- [발견 경로: X 공개 게시물](https://x.com/kaigooddev/status/2137164009724096562)
