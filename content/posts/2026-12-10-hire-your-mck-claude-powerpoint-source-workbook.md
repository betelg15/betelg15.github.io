---
title: "Hire Your McK: Claude가 편집 가능한 PPT와 수치 출처 장부를 함께 생성"
date: 2026-12-10T09:40:01+09:00
slug: hire-your-mck-claude-powerpoint-source-workbook
tags: ["Claude", "PowerPoint", "AI 에이전트"]
draft: false
---

공개 프로젝트 Hire Your McK는 의사결정 질문이나 기존 조사 자료를 받아 PowerPoint 초안과 별도의 Excel 출처 장부를 만드는 Claude 스킬이다. McKinsey 공식 제품은 아니다. [X 소개](https://x.com/joaopedroiaa/status/2130347781927633198)에서 언급된 결과물 구성은 [개발자 저장소](https://github.com/brianlee0113/hire-your-mck)의 설명과 예시로 확인할 수 있다.

핵심은 슬라이드가 이미지 한 장으로 굳지 않는다는 점이다. 차트와 텍스트는 PowerPoint에서 편집할 수 있고, 출처 장부는 슬라이드별로 값, 단위, URL과 근거를 남기도록 설계됐다. 계산값은 수식으로 추적하고, 확보하지 못한 값은 임의로 채우지 않는 것이 문서상 원칙이다. 기존 분석을 그대로 옮기는 작업과 공개 자료부터 조사하는 작업도 구분한다.

예시의 회사는 가상이며, 공개 자료를 사용했다. 예시 산출물이나 스킬의 확인 절차 자체가 모든 자료의 정확성을 보장하지 않는다. 중요한 수치는 원문에서 기간·단위·분모를 다시 확인하고, 장부와 슬라이드 값이 일치하는지 검토해야 한다. 공개 저장소의 스킬 코드는 MIT 라이선스지만, 참조 자료와 결과물에 포함된 제3자 자료의 사용 조건은 별개다.
