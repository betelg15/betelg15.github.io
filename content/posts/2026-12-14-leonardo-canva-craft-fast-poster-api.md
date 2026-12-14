---
title: "Canva Craft Fast가 Leonardo에 추가: 포스터 생성 API에서 볼 것"
date: 2026-12-14 18:30:00 +0900
tags: ["Canva", "Leonardo.Ai", "이미지 생성", "API"]
summary: "Canva 이미지 모델의 Fast 변형이 Leonardo에 추가됐습니다. REST API 설정과 포스터 문구의 정확성을 확인할 방법을 정리했습니다."
---

Leonardo.Ai가 12월 14일 Canva Research의 이미지 생성 모델 **Canva Craft Fast**를 자사 서비스에 추가했다고 발표했습니다. Canva의 기본 Craft 모델을 처음 공개한 소식과는 별개입니다. 이번에 확인된 것은 Fast 변형이 Leonardo에 들어왔고, Leonardo 개발자 문서에 전용 모델 식별자가 공개됐다는 점입니다.

## 글자가 보이는 것과 정확하게 읽히는 것은 다르다

Canva는 Craft 계열이 이미지를 그리기 전에 요소의 위치·크기·시각적 우선순위와 문구를 계획하는 단계를 둔다고 설명합니다. 헤드라인과 사진 배치가 중요한 포스터에서 의미 있는 접근이지만, 그 설명이 Fast 변형의 한국어 교정 성능을 보증하지는 않습니다. 예를 들어 같은 행사명과 날짜를 넣어 세로와 정사각형 포스터를 생성한 뒤, 글자 누락·받침·숫자 순서와 제목의 배치 일치 여부를 분리해 보는 편이 좋습니다. 교정이나 재사용이 중요한 본문은 이미지 속 글자에만 의존하지 않고 편집 가능한 텍스트로 올리는 방식이 더 확실합니다.

## Leonardo REST API에서 확인한 설정

공식 가이드는 v2 생성 API의 모델 ID를 **canva/craft-1-fast**로 지정합니다. 가로·세로는 문서에 열거된 픽셀 값으로 설정하며 기본은 각각 2,048입니다. 한 요청의 이미지 수는 1~8장이고 기본은 4장입니다. 프롬프트 향상은 AUTO·ON·OFF를 지원하며, 생성물의 공개 여부도 요청에서 명시할 수 있습니다. 동일한 카피의 결과를 비교한다면 프롬프트 향상 여부와 이미지 수를 고정해 두는 편이 차이의 원인을 파악하기 쉽습니다.

Canva가 자체 편집기에서 설명하는 Magic Layers와 Leonardo API의 이미지 생성 결과는 같은 기능으로 보지 않았습니다. 사례별 실제 응답 시간, 현재 과금·플랜 제한, 한국어 문구 정확도 및 Leonardo API 결과의 편집 가능한 레이어 제공 여부는 이번 자료에서 확인하지 못했습니다.

- [Leonardo의 Fast 모델 발표](https://x.com/LeonardoAi/status/2132369784587047088)
- [Leonardo 공식 REST API 가이드](https://docs.leonardo.ai/docs/canva-craft)
- [Canva Research의 Craft 아키텍처 소개](https://www.canva.com/newsroom/news/canva-craft/)
