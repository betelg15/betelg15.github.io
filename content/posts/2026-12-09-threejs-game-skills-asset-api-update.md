---
title: "Three.js 게임 제작 스킬 업데이트: 이미지·3D 자산 생성 기본값 변경"
date: 2026-12-09T13:42:45+09:00
slug: threejs-game-skills-asset-api-update
tags: ["Three.js","게임 개발","에이전트"]
draft: false
---

[Three.js Game Skills](https://github.com/majidmanzarpour/threejs-game-skills)가 브라우저 게임용 자산을 만드는 에이전트 스킬의 외부 API 연동을 업데이트했습니다. 12월 9일 커밋에서 기본 이미지 모델을 [Gemini Nano Banana 3](https://github.com/majidmanzarpour/threejs-game-skills/commit/718f9d3daf6ce36a9ed5fdacd25b068621a03676)로, 기본 3D 모델을 [Tripo H3.5](https://github.com/majidmanzarpour/threejs-game-skills/commit/04a71a7ceac0e144a7977f9e60df1cb7520bf5b4)로 바꿨습니다. [통합 변경 커밋](https://github.com/majidmanzarpour/threejs-game-skills/commit/8cbda8bbfeb9b47b4c683bc32edb9bf04e3e16e2)은 ElevenLabs 오디오 연동 변경도 포함합니다.

## Three.js 자체 릴리스는 아닙니다

이 저장소는 게임플레이, UI, 자산 제작, 검수를 전문 스킬에 나눠 맡기도록 에이전트를 안내하는 프로젝트입니다. 업데이트는 생성 기능을 쓰는 프로젝트에서 기본으로 선택되는 모델과 연동 방식에 관한 것입니다. 렌더러가 바뀌거나 기존 게임의 자산이 자동으로 교체되는 것은 아닙니다.

외부 자산 생성 기능을 쓰려면 해당 서비스의 API 접근 권한이 필요합니다. 해상도와 모델 버전을 높여도 브라우저에서 좋은 성능이 보장되지는 않습니다. 최종 번들 크기와 첫 로딩 시간, 모델 면 수, 모바일 프레임을 실제 게임에서 확인하는 편이 좋습니다.
