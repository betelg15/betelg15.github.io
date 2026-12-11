---
title: "refine-taste, 브라우저 코멘트로 디자인 비교 캔버스 개선"
date: 2026-12-11T19:50:00+09:00
summary: "extract-taste의 초기 결과를 원본과 다시 비교하고 수정안을 새 버전으로 남기는 MIT 스킬입니다."
draft: false
tags: ["디자인 도구","코딩 에이전트"]
---

ibelick이 디자인 참고자료를 코드로 옮기는 extract-taste에 후속 스킬 refine-taste를 추가했습니다. 기존 캔버스를 원본과 대조하고 차이가 큰 부분을 수정한 뒤 다음 버전으로 저장합니다. 브라우저에서 남긴 코멘트로 수정 방향을 지정할 수도 있습니다.

## 기존 기능과의 차이

extract-taste가 참고 화면의 색상, 글꼴, 주요 요소를 초기 캔버스로 만들면 refine-taste는 반복 수정에 집중합니다. 예컨대 첫 결과의 버튼은 괜찮지만 제목 줄바꿈과 여백이 다를 때, 코멘트로 바꿀 위치를 짚고 전후 버전을 비교할 수 있습니다.

## 조건과 한계

원본 저장소는 MIT이지만 참고 이미지, 글꼴, 상표나 외부 사이트 자산의 재사용 권리까지 주는 것은 아닙니다. 기존 extract-taste 캔버스와 호환되는 에이전트가 필요합니다. 공식 코드와 공개 시연을 확인했으며 실제 디자인 일치율을 측정한 것은 아닙니다.

[refine-taste 원본](https://github.com/ibelick/skills/blob/main/skills/refine-taste/SKILL.md) · [프로젝트 저장소](https://github.com/ibelick/skills)
