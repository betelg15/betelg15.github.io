---
title: "RUSTWIND: Claude Opus 5.6으로 77개 3D 모델을 코드 생성한 브라우저 게임"
summary: "공개 제작 문서에 따르면 Blender 스크립트로 모델을 만들고 셰이더와 Web Audio로 장면과 소리를 구현했다. Blyth 오디오 338크레딧은 전체 제작비가 아니다."
date: "2026-12-22 20:40:00 +0900"
slug: "2026-12-22-rustwind-opus-56-blender-blyth-game"
tags: ["AI", "Claude", "Blender", "게임개발", "Three.js", "MCP"]
---

개발자 Yusuf K가 12월 22일 Claude Opus 5.6과 Blyth AI MCP를 활용한 브라우저 게임 RUSTWIND를 공개했다. 바닷물이 빠져나간 해저를 오토바이로 달리는 가상 세계를 배경으로 한다. 이 사례의 의미는 AI가 만든 화면만이 아니라 제작 코드와 아트 방향, 오디오 권리 문서까지 공개했다는 점에 있다.

## 제작 스택과 역할 분리

프로젝트 README에 기재된 제작자 설명을 기준으로 정리했다.

| 영역 | 구현 방식 |
| --- | --- |
| 게임 코드 | Claude Code에서 Opus 5.6을 활용해 JavaScript와 Three.js r187로 제작, Vite 8로 빌드 |
| 3D 에셋 | AI가 작성한 Python 스크립트를 Blender 5.3에서 실행해 모델 77개, 총 약 87.8만 삼각형 생성 |
| 물·하늘·날씨 등 | 실행 중 셰이더와 코드로 합성 |
| 사운드 | Blyth MCP로 효과음 10개와 내레이션 5개 생성, 음악 라이브러리에서 3곡 선택. 일부 소리는 Web Audio로 합성 |

별도 AI 3D 모델 생성 서비스를 사용하지 않았다는 것이 제작자의 설명이다. 여러 모델을 생성한 것이 곧 매 프레임 87.8만 삼각형을 전부 렌더한다는 뜻은 아니다. 저장소에는 거리별 상세도와 가시성 처리에 관한 별도 코드도 포함돼 있다.

## 이미지보다 중요한 제작 규칙

ART.md에는 해양 생물 형태, 잠수 장비에서 따온 디자인, 색상·재질과 각 장소의 분위기를 정의해 놓았다. 게임을 만드는 AI에 장면마다 독립적인 이미지를 요청하기보다 같은 세계관의 조형 규칙을 먼저 정해 일관성을 확보하는 접근이다. README는 원본 Blender 스크립트로 산출 모델을 다시 만들 수 있는 경로도 제공한다.

## 비용과 라이선스

제작자가 공개한 Blyth 사용량은 효과음과 내레이션 초안을 포함해 338크레딧이다. 여기에 Claude 구독·추론 비용, 렌더링 시간, 제작자의 노동과 수정 비용이 포함되었다고 볼 근거는 없다. 크레딧을 게임 전체의 달러 제작비로 환산할 수도 없다.

CREDITS.md에 따르면 코드, Blender 스크립트와 생성된 모델은 MIT 라이선스다. 오디오 파일과 Blyth 로고에는 이 라이선스가 적용되지 않으며 다른 프로젝트에 사용할 때 별도 권리를 확인해야 한다. 공개 저장소에 포함되어 있다는 사실만으로 모든 산출물을 자유롭게 재배포할 수 있는 것은 아니다.

실제 게임의 프레임률과 플레이 재미, 개발 기간, 모델의 독립적인 기여도는 이 글에서 실측하지 않았다. 공개 코드와 제작자의 설명을 확인했으며, 게임 페이지는 제작자가 연결한 주소다. 별개의 플레이 테스트가 필요하다.

## 공개 출처

- [RUSTWIND 공개 소스 및 제작 문서](https://github.com/Yusufkuscu/rustwind-last-tide)
- [ART.md 아트 방향](https://github.com/Yusufkuscu/rustwind-last-tide/blob/main/ART.md)
- [CREDITS.md 에셋별 이용 권리](https://github.com/Yusufkuscu/rustwind-last-tide/blob/main/CREDITS.md)
- [제작자가 올린 발표](https://x.com/KscYusuf/status/2135327153256599737)
- [제작자가 연결한 게임 페이지](https://yusufkuscu.github.io/rustwind-last-tide/)
