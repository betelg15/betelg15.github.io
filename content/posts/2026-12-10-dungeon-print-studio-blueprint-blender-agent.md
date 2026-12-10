---
title: "Dungeon Print Studio: 층별 평면도에서 Blender 장면까지"
date: 2026-12-10T19:40:00+09:00
slug: "dungeon-print-studio-blueprint-blender-agent"
draft: false
tags: ["3D 제작","Blender","AI 에이전트"]
summary: "Dungeon Print Studio가 평면도 편집과 에이전트 기반 3D 에셋 생성·조립을 연결하는 코드를 공개했습니다."
---

Dungeon Print Studio는 층별 평면도를 만들고, 그 구조를 바탕으로 건물이나 던전 장면을 조립하는 공개 프로젝트입니다. 입력이 자유로운 한 줄 프롬프트 대신 **층과 공간을 표현한 평면도**라는 점이 특징입니다.

브라우저 편집기에서 평면도를 정하면 로컬 연결 프로그램을 거쳐 실행 중인 에이전트에 요청을 전달할 수 있습니다. 공식 README는 Blender에서 절차적으로 배치하는 흐름과, 필요한 곳에 Tripo InfHeartOS로 만든 3D 에셋을 추가하는 흐름을 안내합니다. 원본 평면도를 수정한 뒤 장면을 다시 구성할 수 있어, 레이아웃과 미술 작업을 나눠 관리하려는 팀에 유용할 수 있습니다.

프로젝트 코드의 MIT 라이선스가 외부 서비스 사용료나 생성 에셋 이용 권한까지 보장하는 것은 아닙니다. Tripo 생성은 계정·크레딧과 Blender 애드온이 필요하다고 저장소가 명시합니다.

출처: [Dungeon Print Studio 저장소](https://github.com/Lida-V/DungeonPrintStudio), [제작자 발표](https://x.com/LidaMidorin/status/2130960761023496436).
