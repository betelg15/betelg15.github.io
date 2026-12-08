---
title: "Mitte, Nano Banana 3 편집기에 8K·투명 PNG 옵션 추가"
date: 2026-12-09T07:51:23+09:00
slug: mitte-nano-banana-3-8k-editor
tags: ["Mitte", "Nano Banana 3", "이미지 편집"]
draft: false
---

Mitte가 웹 편집기에 Google의 Nano Banana 3를 추가했습니다. 별도 이미지 생성 API를 구성하지 않고도 웹에서 해상도를 선택할 수 있는 연동입니다. 공개 화면의 해상도 메뉴에서 **1K·2K·4K·8K**를 확인했습니다. 실제 이미지 생성은 실행하지 않아 8K 결과물의 픽셀 크기나 품질, 크레딧 차감량은 확인하지 않았습니다.

## 생성과 후속 편집은 별개

Mitte는 한 번에 1~4개 이미지, JPEG·PNG·WebP 출력과 최대 14개 참조 이미지를 지원한다고 안내합니다. 투명 배경이 필요할 때는 PNG를 선택하는 경로를 안내하고, 레이어 분리·개체 추출·업스케일·벡터화는 생성 후 별도 도구로 제공합니다. **8K 출력과 기존 이미지의 8K 업스케일은 같은 작업이 아니며**, 일반 생성 결과가 자동으로 편집 가능한 레이어를 가진다는 뜻도 아닙니다.

[Google의 모델 문서](https://ai.google.dev/gemini-api/docs/image-generation) 역시 Nano Banana 3의 8K 출력을 명시합니다. 이 해상도 자체는 Mitte가 새로 만든 모델 기능이 아닙니다. Mitte의 차이는 해상도 선택, 여러 시안 생성, 후속 편집을 브라우저에서 이어갈 수 있다는 점입니다. 인쇄물이라면 저해상도로 구도부터 잡고 최종 시안에만 8K를 쓰는 편이 낫습니다. 배경 보존이나 색상 지정이 중요한 작업에서는 결과 파일을 직접 비교해 보세요.

[Mitte Nano Banana 3 편집기와 지원 형식](https://mitte.ai/node/nano-banana-3)
