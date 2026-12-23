---
title: "Pixel Grove: 이미지 모델 없이 코드로 만든 2만 가지 움직이는 픽셀 에셋"
summary: "Codex 활용 실험에서 출발한 Pixel Grove가 4,000개 소재와 5개 스타일의 스프라이트를 CC0로 공개했다. JavaScript Canvas 실행과 이미지 파일 내보내기를 구분해서 살펴본다."
date: "2026-12-23 20:30:00 +0900"
slug: "2026-12-23-pixel-grove-20000-animated-canvas-sprites"
tags: [AI Coding, Game Development, Pixel Art, JavaScript]
---

Pixel Grove는 픽셀 아트 애니메이션을 이미지 파일로 미리 저장하지 않고 JavaScript로 그리는 공개 컬렉션이다. 12월 23일 확인한 [공식 저장소](https://github.com/goemon-labs/pixel-grove)에는 4,000개 소재를 다섯 스타일로 구현한 총 20,000개 스프라이트가 표시된다. 같은 날 공유된 15,000개라는 수치보다 늘어난 상태다. 제작자가 Codex를 이용해 코드를 작성하는 실험으로 시작했다고 밝힌 프로젝트다.

## 어떻게 동작하는가

각 항목은 애니메이션 프레임에 해당하는 그림을 Canvas에 표시하는 JavaScript 함수다. 실행 중 이미지 생성 모델에 요청하는 방식이 아니다. 공식 문서에는 초당 12프레임 애니메이션과 별도의 외부 이미지 파일·빌드 과정이 필요 없는 구성이 설명되어 있다.

| 항목 | 공식 문서 기준 |
| --- | --- |
| 소재 | 4,000종 |
| 스타일 | 8비트, 16비트, 단색 1비트, Hi-Bit, 등각 투영 |
| 합계 | 20,000개 (소재와 스타일 조합) |
| 출력 | Canvas 애니메이션 및 파일 내보내기 |
| 라이선스 | CC0 1.0 |

[웹 카탈로그](https://goemon-labs.github.io/pixel-grove/)에서는 스타일별로 찾아보고 PNG, 스프라이트 시트, GIF, SVG 또는 코드 등으로 가져갈 수 있다고 안내한다. 에이전트용 탐색 문서도 제공한다. 모든 스프라이트를 직접 실행해 품질을 검사한 것은 아니다.

## 게임 제작에서 활용할 때

웹 게임에서는 그림을 코드로 유지하면 이미지 경로 관리가 단순해질 수 있다. 기존 게임 엔진에서 텍스처를 사용한다면 스프라이트 시트로 내보내는 방식도 고려할 수 있다. 다만 12fps 애니메이션의 프레임 일관성, 캐릭터별 크기, 피벗 및 충돌 영역 적합성은 게임 엔진에서 확인해야 한다. 20,000개라는 숫자는 완전히 다른 캐릭터가 20,000명이라는 뜻이 아니다.

CC0는 제작자가 저작권을 최대한 포기한다는 표기다. 상업적 사용을 허용한다는 프로젝트 설명과 별개로 특정 상표, 제3자 IP 또는 생성 결과의 권리 문제까지 모두 자동 해결되지는 않는다. 출시 게임에는 직접 확인한 소재만 넣는 편이 좋다.

## 참고 자료

- [Pixel Grove 공식 저장소](https://github.com/goemon-labs/pixel-grove)
- [Pixel Grove 웹 카탈로그](https://goemon-labs.github.io/pixel-grove/)
- [CC0 라이선스 원문](https://github.com/goemon-labs/pixel-grove/blob/main/LICENSE)
