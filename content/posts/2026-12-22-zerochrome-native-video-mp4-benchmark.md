---
title: "ZeroChrome: 브라우저 없는 영상 렌더링, MP4 저장까지 재면 얼마인가"
date: "2026-12-22 09:20:00 +0900"
slug: "2026-12-22-zerochrome-native-video-mp4-benchmark"
tags: ["영상 자동화", "Remotion", "벤치마크"]
summary: "ZeroChrome의 브라우저 없는 렌더링 실험에서 프레임 처리와 MP4 출력의 속도 차이, 호환 범위를 확인했다."
---

[ZeroChrome](https://github.com/codejunkie99/zerochrome/blob/main/README.md)은 일부 Remotion TSX 장면을 Chromium 없이 그리는 실험용 영상 엔진이다. AI가 영상 템플릿을 코드로 만드는 작업에도 연결할 수 있지만, ZeroChrome 자체가 영상을 생성하는 AI 모델은 아니다.

## 30배와 4.5배는 다른 수치다

개발자가 공개한 Linux x86-64 4코어 환경의 720p·540프레임 예시에서 Remotion 4.0.550은 4.92fps였다. 150.65fps는 프레임 렌더링만 잰 값이며, MP4 출력은 22.35fps였다. 개발자 표에서 각각 약 30.6배와 4.5배에 해당한다. 다운로드하거나 업로드할 완성 파일이 필요한 작업이라면 프레임 생성 수치보다 MP4 결과가 더 가까운 기준이다. 공개 저장소에 원래 예시의 일부 스프라이트와 음원이 빠져 있어 이 수치를 그대로 재현할 수 있다고 보기는 어렵다.

## 내 영상 템플릿으로 먼저 확인할 점

네이티브 렌더러는 Linux x86-64용이며 기본 지원 범위를 벗어나는 DOM·CSS는 아직 불완전하다. 다른 지원 환경에서는 Skia 미리보기를 쓸 수 있지만, 이 경로까지 같은 성능이 나온다는 발표는 아니다. 팀에서 반복 제작하는 자막이나 제품 소개 템플릿 하나로 시작해 폰트, 장면 전환, 오디오 싱크를 확인하고, 입력부터 MP4 저장까지 걸리는 시간을 비교하는 편이 낫다.

* [ZeroChrome 공식 README와 측정 조건](https://github.com/codejunkie99/zerochrome/blob/main/README.md)
