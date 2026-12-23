---
title: "Comfy Tatami와 Unreal Engine 5 연결: 사진 한 장에서 PBR 재질까지"
date: "2026-12-23 19:00:00 +0900"
slug: 2026-12-23-comfy-tatami-unreal-material-workflows
summary: "12월 22일 공개된 Unreal 작업 사례를 바탕으로 5종 재질 맵, 로컬 메모리 부담, 클라우드 비용과 실험용 플러그인의 한계를 정리했다."
tags: [ComfyUI, Unreal Engine, PBR, AI 3D]
---

Comfy Org가 12월 16일 공개한 Tatami는 평면 텍스처로부터 물리 기반 렌더링(PBR)에 필요한 재질을 추정하는 오픈웨이트 모델이다. 12월 22일 공식 블로그에는 Unreal Engine 5 에디터에 연결한 작업 사례가 추가됐다. 모델 자체의 발표와 이번 통합 사례는 구분할 필요가 있다.

## 무엇을 생성하나

- Base color: 기존 조명의 영향을 줄인 표면 색상
- Normal: 작은 요철의 방향 정보
- Height: 표면의 상대적 높낮이
- Roughness: 반사의 퍼짐 정도
- Ambient occlusion: 틈이나 구석의 차폐 정보

Metallic은 추정하지 않으며 높이 맵의 값은 실제 치수를 보장하지 않는다. Tatami 가중치는 Apache 2.0이지만 함께 사용하는 이미지 생성 모델과 외부 에셋의 권리는 별도로 확인해야 한다.

## Unreal 연결과 실제 작업 비용

공식 사례는 UE 5.9와 실험용 Comfy for Unreal 0.3.0을 사용한다. 로컬 ComfyUI, Cloud, Router를 선택할 수 있고 가져온 에셋에 생성 조건을 남긴다. 직접 레벨을 제작하는 사례이지 자동으로 완성된 게임의 일반적 품질을 증명하는 것은 아니다.

작성자가 RTX 4080 16GB에서 512×512 재질은 무리 없이 생성했지만 더 높은 해상도에서는 시스템 RAM을 사용했다고 설명했다. 로컬 모델 다운로드는 약 80GB라고 안내한다. 이는 특정 장비에서의 관찰이며 모든 GPU의 성능 보장은 아니다. Router에 입력 이미지를 보내는 경우 생성 견적 단계에서 이미지가 전송될 수 있으므로 비용과 데이터 취급을 먼저 확인해야 한다.

## 개발자 관점

재질 제작의 첫 번째 초안을 빨리 만드는 데 의미가 있다. 반복되는 타일 경계, 법선 방향, 실제 크기, 반사 표현은 에디터에서 검수해야 한다. 같은 재질을 서로 다른 조명에 배치한 뒤 실제 아티스트가 수정한 횟수와 승인까지의 시간을 비교하면 도입 효과를 판단하기 좋다. 플러그인은 비공식 실험 프로젝트로 유지보수나 지원 주기를 보장하지 않는다.

## 출처

- [Comfy Tatami 공식 발표 (12월 16일)](https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material)
- [Unreal Engine 5 통합 작업 사례 (12월 22일)](https://blog.comfy.org/p/build-highly-detailed-worlds-with)
- [Comfy 공식 업데이트 목록](https://docs.comfy.org/whats-new)
- [모델 카드와 라이선스](https://huggingface.co/Comfy-Org/Comfy-Tatami)
