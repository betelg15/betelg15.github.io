---
title: "BLIP-3D 공개, 텍스트와 여러 사진을 PBR 3D 에셋으로"
date: 2026-12-09T02:32:03+09:00
slug: "salesforce-blip-3d-text-image-pbr"
description: "Salesforce AI Research 등이 공개한 BLIP-3D의 입력 방식, 재질 출력, 체크포인트와 라이선스를 살펴봅니다."
tags: ["AI", "모델 공개"]
draft: false
---

Salesforce AI Research와 대학 연구진이 **BLIP-3D**의 [논문](https://arxiv.org/abs/2612.04855), [코드](https://github.com/SalesforceAIResearch/BLIP-3D), [가중치와 데이터 컬렉션](https://huggingface.co/collections/weikaih/blip-3d-6b0f63cc734f543f1bf202f4)을 공개했다. 텍스트, 사진 한 장, 또는 카메라 자세 정보가 없는 동일 물체 사진 2~4장을 같은 3D 생성 파이프라인에 넣을 수 있다.

## 형태와 재질을 함께 만든다

연구진은 Qwen3-VL을 의미와 속성의 단서로, DINOv3를 이미지의 세밀한 형태 단서로 활용한다. 공개 파이프라인은 대략적인 공간 구조를 잡고, 기하를 만든 뒤, 재질을 생성한다. 결과를 담은 GLB에는 기본 색상, 금속성, 거칠기 등 PBR 재질 정보가 들어가고, 재질을 뺀 형태는 GLB 또는 OBJ로 별도 출력된다. 단일 이미지 추론에서 저장소가 안내하는 입력은 물체만 남긴 투명 배경 RGBA 이미지다. 내장 배경 제거기는 없다.

논문의 비교 실험에서는 카메라 자세 없이 네 방향 사진을 입력했을 때 반대편 시점 유사도 지표가 0.804에서 0.858로 올랐다. 연구진의 평가 조건에서 나온 결과로, 어떤 물체든 실제 형태를 정확히 복원하거나 곧바로 제작에 쓸 수 있다는 뜻은 아니다. 여러 장을 넣을 수 있다면 결과에서 보이지 않았던 면이 얼마나 개선되는지 비교해 볼 만하다.

## 공개 범위와 사용 조건

저장소가 현재 제공하는 것은 구조·기하·재질용 체크포인트 세 개를 쓰는 버전이다. 세 단계를 하나의 체크포인트로 묶은 **BLIP-3D-Unified**는 저장소에 아직 ‘coming soon’으로 표시돼 있다. 입력 형태를 통합했다는 설명과 단일 체크포인트가 공개됐다는 주장은 구분해야 한다.

[프로젝트 코드 라이선스](https://github.com/SalesforceAIResearch/BLIP-3D/blob/main/LICENSE.txt)는 CC BY-NC 4.0이다. 코드 공개를 곧바로 상업 이용 허용으로 해석하면 안 된다. 제품에 넣으려면 가중치와 데이터, 외부 구성요소의 조건도 따로 확인해야 한다. 브라우저에서 살펴볼 수 있는 [연구진 데모](https://huggingface.co/spaces/weikaih/BLIP-3D)도 있다.
