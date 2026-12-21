---
title: "Meta ActionMeshV2 데모: 영상으로 기존 메시를 움직이되 UV와 텍스처는 유지"
date: 2026-12-21 20:13:00 +0900
slug: "2026-12-21-actionmeshv2-video-existing-mesh-demo"
tags: ["3D 생성", "애니메이션", "Blender", "Meta"]
summary: "Meta의 ActionMeshV2 공개 데모에서 영상만 입력하는 방법과 기존 메시를 유지하는 방법을 나눠 살펴봤다."
---

Meta의 공식 Hugging Face 계정에 [ActionMeshV2 데모](https://huggingface.co/spaces/facebook/ActionMeshV2)가 공개됐다. [공개 이력](https://huggingface.co/spaces/facebook/ActionMeshV2/commits/main)과 [데모 설명](https://huggingface.co/spaces/facebook/ActionMeshV2/blob/main/README.md)을 보면, 참조 영상의 움직임을 3D 메시 애니메이션에 옮기는 두 가지 입력 방식이 있다.

### 기존 캐릭터가 있다면 영상만 넣지 않는다

영상만 넣으면 첫 프레임에서 TripoSG로 메시를 만든 뒤 그 메시를 움직인다. 기존 캐릭터를 쓰고 싶다면 영상에 GLB 또는 OBJ를 함께 넣는다. 문서 기준으로 Y축이 위쪽이고 메시 포즈가 영상 첫 프레임과 맞아야 한다. 이 경로는 입력 메시의 면 연결 구조(토폴로지), UV, 텍스처를 유지한다고 설명한다. 캐릭터의 외관을 새로 생성하고 싶은 경우와, 이미 만든 자산에 움직임만 붙이고 싶은 경우가 다르다.

### 게임에 넣기 전에 확인할 것

**메시 애니메이션과 뼈대 리깅은 같은 결과물이 아니다.** 움직이는 메시를 얻었다고 해서 편집 가능한 관절 계층이나 기존 게임 캐릭터로 옮기기 쉬운 스켈레톤이 자동으로 준비됐다는 뜻은 아니다. 실제 작업에서는 짧은 참조 영상으로 변형이 심한 부분을 먼저 확인하고, 사용하는 엔진이 결과물의 애니메이션 형식을 받는지도 확인해야 한다. 데모는 공개됐지만 [데모 저장소 라이선스](https://huggingface.co/spaces/facebook/ActionMeshV2/blob/main/LICENSE.txt)는 비상업 연구 조건을 명시한다. 상용 제작이라면 코드와 가중치 각각의 조건을 확인해야 한다.
