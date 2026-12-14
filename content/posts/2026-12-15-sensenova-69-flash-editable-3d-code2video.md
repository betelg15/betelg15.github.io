---
title: "SenseNova 6.9 Flash: 편집 가능한 Blender 장면과 코드 기반 영상 생성"
date: 2026-12-15 04:40:00 +0900
slug: 2026-12-15-sensenova-69-flash-editable-3d-code2video
tags: [SenseTime, Blender, Code2Video, 3D, Multimodal]
summary: "SenseTime이 SenseNova 6.9 Flash를 공개했다. Blender로 편집할 수 있는 3D 장면 구성과 시각 효과를 코드로 구현하는 Code2Video를 시연했다."
---

SenseTime이 12월 14일 SenseNova 6.9 Flash를 발표했다. 기존 SenseNova Realita의 이미지 생성 모델이나 ComfyUI용 가중치 업데이트와는 별개다. 이번 발표는 공간을 이해한 뒤 편집할 수 있는 3D 장면을 만들거나, 움직임과 연출을 코드로 구성하는 데 초점을 맞췄다.

## 3D 장면과 최종 영상은 다른 산출물이다

SenseTime은 Blender와 연동해 도서관 내부를 만드는 사례를 공개했다. 복층 구조와 계단, 채광, 재질을 3D 장면으로 구성해 이후 수정할 수 있는 예시다. Code2Video는 움직임이나 장면 전환을 코드로 표현해 영상으로 만드는 방식이다. 한 장의 렌더나 완성 MP4만 받는 방식과 달리, 원본 장면 또는 코드가 실제로 전달된다면 카메라와 배치, 색을 다시 바꾸는 작업에 활용할 수 있다.

## 개발팀에서 확인할 지점

생성 결과를 후속 작업에 쓰려면 렌더 품질뿐 아니라 장면 파일이 다시 열리는지, 누락된 외부 텍스처가 없는지, 같은 코드로 다시 렌더되는지를 따로 검사해야 한다. 회사가 공개한 Blender 장면과 영상은 시연 사례다. 모든 프롬프트에서 편집 가능한 파일을 같은 형식과 품질로 받는다고 볼 수 없다.

**접근 범위:** SenseTime은 제품 내 적용 사례와 개발자 플랫폼을 안내했다. 이번 확인에서는 정확한 모델별 API 호출 조건, 코드·장면 산출물의 반환 형식, 다운로드 가능한 가중치와 라이선스를 확인하지 못했다. 기존 Realita의 로컬 실행 조건을 6.9 Flash에도 그대로 적용하면 안 된다.

### 출처

- [SenseTime 공식 SenseNova 6.9 Flash 발표](https://sensetime.com/cn/news/sensenova-6-9-flash-launch-20261214-1902)
- [SenseNova 개발자 문서](https://platform.sensenova.cn/docs)
