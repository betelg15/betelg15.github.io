---
title: "Nano Banana 3, Ima Studio와 Topview에 추가: 편집·내보내기 범위는 다르다"
date: 2026-12-11T20:50:00+09:00
tags: ["Nano Banana 3","이미지 생성","영상 제작"]
summary: "두 서비스가 같은 이미지 모델을 붙였지만 파일 형식과 영상 전환 방식은 다르다. 기본 생성 해상도와 8K 확대도 구분해야 한다."
draft: false
---

Ima Studio와 Topview가 각각 Nano Banana 3를 서비스에 추가했다. 같은 Google 모델을 쓰더라도 편집 화면에서 지원하는 조작과 실제 다운로드하는 파일은 같지 않다.

## 서비스별 차이

- **Ima Studio:** 객체 일부를 변경하거나 요소를 분리하고 투명 소재를 만드는 예제를 공개했다. 자체 발표에서는 편집 가능한 SVG도 소개했지만, 공식 사용 가이드는 레이어·마스크·투명 파일·SVG가 사용하는 화면의 옵션에 따라 달라질 수 있다고 안내한다. 투명 파일이나 편집 가능한 텍스트가 납품 요건이면 결과 원본을 편집기에서 열어 확인해야 한다.
- **Topview:** Nano Banana 3를 Board에서 선택한 뒤 커버나 장면을 이미지-투-비디오의 첫 프레임으로 넘길 수 있다. 공식 FAQ는 현재 이미지 다운로드 형식을 PNG로 표시한다. Google API 또는 Flow의 레이어·SVG 기능이 Topview에도 모두 열렸다는 뜻은 아니다. 같은 서비스에서 HappyWan을 선택해 이미지에서 영상으로 전환할 수 있으며, 이미지와 영상 생성은 각각 크레딧 조건을 확인해야 한다.

Google은 기본 1K·2K 생성과 4K·8K 확대를 구분한다. 8K 파일이 나온다는 것과 네이티브 8K 생성은 다르다. 모델 이름만으로 파일 구조나 요금을 가정하지 말고 투명 채널, 텍스트 수정 가능 여부, 해상도, 비용을 먼저 비교하는 편이 낫다.

- [Ima Studio 사용 가이드](https://imastudio.com/blog/nano-banana-3-capabilities)
- [Topview Nano Banana 3 기능과 FAQ](https://www.topview.ai/nano-banana-3)
- [Topview HappyWan](https://www.topview.ai/happy-wan)
- [Google DeepMind 모델 안내](https://deepmind.google/models/nano-banana/nano-banana-3/)
