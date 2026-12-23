---
title: "UIverse Claude Roblox Blender Skill: 이미지 생성 메시를 편집 가능한 FBX로 정리"
summary: "Hunyuan3D로 만든 기본 형상을 Blender에서 검수하고 부품별 메시로 분리하는 공개 제작 워크플로다. 자동 리깅과 모델 라이선스는 별도 확인이 필요하다."
date: "2026-12-23 23:00:00 +0900"
slug: "2026-12-23-uiverse-claude-roblox-blender-skill"
tags: [3D, Blender, Game Development, AI Agent]
---

UIverse 제작자가 공개한 Claude용 Roblox Blender 스킬은 이미지에서 3D 메시를 생성하는 과정과 게임 에셋으로 정리하는 과정을 연결한다. 12월 23일 공식 저장소를 확인했다. 새 3D 생성 모델의 발표가 아니라 기존 모델과 Blender 자동화 스크립트를 조합한 커뮤니티 프로젝트다.

## 생성과 편집의 역할 분담

기본 형상은 PC에서 실행하는 Tencent Hunyuan3D-2 계열 모델이 만든다. Claude는 Blender에서 메시 정리, 부품 분리, 토폴로지 재구성, 결과 렌더 확인과 FBX 내보내기를 조율한다. 참조 이미지를 여러 장 준비하더라도 실제 생성에는 대표 이미지 한 장을 사용하고 나머지는 비교 검수에 활용하는 방식이다.

예제는 몸체와 눈, 코 등 각각 색을 지정할 수 있는 별도 메시로 구성된 FBX를 목표로 한다. 공개 저장소에는 곰 모델 예시가 있으며 제작자는 원본 37,742개 삼각형 메시를 1,803개 면으로 정리했다고 설명한다. 삼각형 수와 면 수는 동일한 단위가 아니므로 이를 그대로 폴리곤 감소율로 해석할 수 없다. 예시 외 모델의 품질이나 독립 벤치마크는 검증하지 않았다.

## 실행 환경 및 라이선스

문서에는 Blender 4.2 이상, Claude Code와 Blender 연동 도구, Hunyuan3D-2mini 가중치, 8GB 이상 NVIDIA VRAM이 요구 사항으로 명시돼 있다. 제작자의 12GB 카드에서 기본 형상 생성 약 1~2분이라는 설명도 있으나 전체 FBX 제작 시간은 아니다. Windows 포터블 Hunyuan3D 배포판과 macOS·Linux 환경 설정은 별개다.

저장소의 스크립트는 MIT 라이선스이며 사용 모델에는 Tencent의 별도 라이선스가 적용된다. 특히 상업 에셋 제작 전에는 해당 모델 사용 조건과 참조 이미지 권리를 별도로 검토해야 한다. 로컬 형상 생성만으로 Claude에 전달되는 작업 데이터 전체가 기기 안에 남는다고 단정할 수 없다.

## 활용 시 검증할 점

게임 에셋의 가치는 겉모양뿐 아니라 메시 품질, 부품 경계, UV와 재질, 애니메이션 적용 가능성에도 달려 있다. 공개 예시는 정적 또는 단순 움직임용 저폴리 모델을 중심으로 소개하며 자동 리깅·스킨 가중치·모든 애니메이션 호환을 보장하지 않는다. 실제 Roblox Studio 가져오기와 대상 엔진에서의 표시, 재질, 성능을 확인해야 한다.

출처: [UIverse Claude Roblox Blender Skill 공식 저장소](https://github.com/VynoxGames/claude-roblox-blender-skill-uiverse) (2026-12-23 확인).
