---
title: "Blender와 MiniMax H3: 16GB VRAM에서 광고 컷의 배경 일관성을 높인 제작 사례"
date: "2026-12-22 23:10:00 +0900"
slug: 2026-12-22-minimax-h3-blender-blocking-16gb-ad-workflow
summary: "RTX 4080 Super 16GB에서 저해상도 3D 블록아웃을 참조 영상으로 활용한 광고 제작자의 경험을 정리한다. 생성 시간과 전체 제작 비용은 구분한다."
tags: [AI Video, MiniMax H3, Blender, Local AI]
---

12월 21일 공개된 [광고 제작자의 실사용 사례](https://www.reddit.com/r/StableDiffusion/comments/1yq9ltf/how_3d_blocking_saved_consistency_camera_feel_and/)는 영상 생성 AI에 장면을 매번 새로 그리게 하는 대신, 먼저 3D 공간에서 촬영 계획을 고정하는 접근을 보여 준다. 새 모델 발표가 아니라 작업 방법과 제작 경험의 공개다.

## 장면 배치와 촬영을 분리한다

같은 카페에서 찍는 여러 컷을 만들 때, 각 컷마다 별도 프롬프트를 입력하면 가구나 창문의 위치가 달라질 수 있다. 제작자는 Blender에 공간을 한 번 만들어 여러 카메라를 배치했으며, 장면의 움직임을 간단한 도형으로 표현했다. 그 뒤 MiniMax H3 Ref2VA에 공간과 캐릭터의 참조 이미지, 저해상도 사전 시각화 영상을 함께 제공했다.

이 방식은 장면의 미술적 완성도를 만드는 과정과 촬영 구도를 계획하는 과정을 분리한다. 카메라와 동선을 수정하더라도 이전에 배치한 공간 구성을 재활용할 수 있다. 참조에 사용되는 사진과 캐릭터는 본인이 권리를 가진 자료 또는 명시적으로 사용 허락을 받은 자료여야 한다.

## 제작자가 공개한 처리 시간

| 출력 조건 | 생성 시간(제작자 보고) |
| --- | --- |
| 704×1280, 7초 | 약 4분 |
| 544×960, 10초 | 약 3분 |

환경은 RTX 4080 Super 16GB, 시스템 RAM 64GB이며 WanGP에서 Ref2VA를 실행했다. 사전 시각화 영상은 144×256, 24fps였고, 생성된 장면은 LTX 2.5로 업스케일하고 CapCut에서 편집했다. 특정 가속 설정과 여러 LoRA가 적용된 결과라 다른 장치나 기본 모델 속도를 그대로 대표하지 않는다.

## 한계와 평가 기준

원문은 컷 사이 일관성이 좋아졌다고 설명하지만 손의 움직임과 타이밍이 정확히 복사되지는 않는다고도 밝혔다. 배경 변경이나 불필요한 컷이 생기는 문제도 남는다. 광고 매출이나 시청 성과에 대한 언급은 제작자의 진술이며, 객관적인 전환율·광고비 내역이나 대조 실험은 공개되지 않았다.

실제 제품 제작에서는 생성 한 번당 소요 시간만 보는 것보다 수정 횟수, 최종 채택 컷의 비율, 배경과 시선 연속성, 업스케일·음향·편집까지 포함한 **채택된 컷당 비용**을 비교하는 편이 유용하다. 동일한 대본과 승인된 참조 자료로 비교 평가해야 블록아웃의 효과를 정량화할 수 있다. 이 글은 제작자 보고를 정리한 것으로 직접 재현한 결과가 아니다.

## 출처

- [제작자 원문: How 3D blocking saved consistency, camera feel and time for my winning AD](https://www.reddit.com/r/StableDiffusion/comments/1yq9ltf/how_3d_blocking_saved_consistency_camera_feel_and/)
- [MiniMax H3 공식 프로젝트](https://github.com/MiniMax-AI/MiniMax-H3)
