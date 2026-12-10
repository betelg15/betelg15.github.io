---
title: "Mixel Live2D Studio, 한 장의 그림으로 만드는 브라우저 아바타 도구 공개"
date: 2026-12-10T13:51:00+09:00
slug: mixel-live2d-studio-webgl2-single-image
tags: ["캐릭터", "WebGL2", "오픈소스"]
draft: false
---

Mixel Games가 한 장의 일러스트를 브라우저에서 분리하고 움직임을 붙이는 Mixel Live2D Studio의 코어를 공개했습니다. 이름에 Live2D가 들어가지만, 개발사 설명에 따르면 Cubism SDK 대신 자체 WebGL2 엔진으로 렌더링합니다.

## 브라우저 안에서 되는 일과 외부 AI를 쓰는 일

- 로컬 빠른 분리는 이미지에 5개 레이어를 만드는 경로입니다. 공개 데모에는 별도로 26개·33개 레이어를 사용한 완성 예제가 있습니다. 한 장을 넣으면 어느 그림이든 33개 레이어가 자동으로 생긴다는 뜻은 아닙니다.
- AI 보조 분리는 Google AI Studio·OpenRouter 등의 키를 직접 연결하거나 호스팅 크레딧을 쓰는 별도 경로입니다. 외부 경로를 선택할 때는 원본 이미지 제공 조건을 먼저 확인해야 합니다.
- 공개 페이지는 HTML5와 OBS용 내보내기를 안내합니다. Cubism SDK를 쓰지 않는다는 설명은 기존 Cubism 프로젝트로 곧바로 가져올 수 있다는 보장이 아닙니다.

## 무엇부터 비교할까

공개 저장소는 MIT 라이선스이고, 웹 화면은 호스팅 크레딧과 구분해 오픈 코어라고 표시합니다. 게시물의 60fps는 제작사 주장으로, 기기별 실측값은 확인하지 못했습니다. 직접 그린 일러스트를 넣어 눈·머리카락 경계가 어색하게 잘리는지와 필요한 포맷으로 내보낼 수 있는지부터 보는 편이 좋습니다.

출처: [Mixel 공개 데모](https://mixel.games/tools/live2d) · [MIT 코어 저장소](https://github.com/mixel-games/mixel-toolbox) · [제작사 공개 X 게시물](https://x.com/mixelgames1/status/2130842878696169907)
