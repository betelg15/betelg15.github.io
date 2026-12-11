---
title: "Pascal Home Assistant 뷰어 공개, 3D 집에서 조명 상태를 보고 바꾸기"
date: 2026-12-12T03:20:00+09:00
tags: ["Pascal","Home Assistant","3D UI"]
summary: "Pascal 공간 장면과 실제 가전 상태를 연결하는 MIT 라이선스 예제입니다."
draft: false
---

Pascal이 Home Assistant와 연결하는 3D 뷰어를 공개했습니다. Pascal에서 만든 집을 화면에 띄우고 연결된 조명·팬 등 실제 장치를 장면의 물체에서 제어하는 예제입니다. 제작사 시연에서는 실제 조명 색이 바뀌면 3D 장면도 갱신되는 양방향 동작을 보여줍니다.

이 기능은 장치를 자동으로 발견해 집 전체를 구성해 주는 모델이라기보다, 편집 가능한 공간 모델과 기존 Home Assistant 장치의 인터페이스를 잇는 뷰어입니다. 프로젝트에는 3D·2D·분할 보기와 방 단위 탐색이 설명돼 있습니다. 여러 사람이 쓰는 집에서는 읽기 화면과 실제 장치를 바꿀 권한을 분리하는 것이 좋습니다.

공개 예제는 MIT 라이선스입니다. 모든 기기와 설정을 지원하는 완제품이라는 뜻은 아니며, 저장소 역시 브라우저 빌드에 비밀 토큰을 넣지 말라고 명시합니다. 이 글에서는 실제 가전을 연결하거나 동작시키지 않았습니다.

- [Pascal 공식 소개](https://x.com/pascal/status/2131449008920973800)
- [Home Assistant 뷰어 예제](https://github.com/pascalorg/viewer-templates/tree/main/home-assistant)
