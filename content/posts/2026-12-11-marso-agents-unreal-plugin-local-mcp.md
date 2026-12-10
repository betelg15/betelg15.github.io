---
title: "Marso for Agents: Unreal의 로컬 MCP와 클라우드 소재 생성 분리"
slug: "marso-agents-unreal-plugin-local-mcp"
date: 2026-12-11T04:50:00+09:00
draft: false
tags: ["Unreal Engine","Marso","3D 에셋","MCP"]
summary: "Unreal Editor의 에셋 배치와 Marso Studio의 PBR 생성이 어디서 실행되는지 정리합니다."
---

[Marso for Agents 발표](https://x.com/marsoapp/status/2131083408319098956)에서 확인할 만한 부분은 Unreal Editor 안에서 에이전트가 기존 에셋을 찾고 배치하는 경로입니다. [Unreal 플러그인 문서](https://marso.app/integrations/unreal-engine-plugin)는 로컬 MCP와 클라우드 생성 기능을 별도로 설명합니다.

## 편집은 Unreal 안에서, 생성은 Marso Studio에서

Unreal 플러그인의 로컬 MCP는 레벨에서 에셋을 검색하거나 배치하고, 조명과 정지 이미지 렌더링을 다루는 경로입니다. [원격 Marso MCP](https://marso.app/integrations/marso-mcp)는 Marso Studio에 프로젝트를 만들고 I2M으로 PBR 재질을 생성할 수 있습니다. 로컬 MCP가 있다고 해서 PBR 생성까지 PC 안에서 끝나지는 않습니다. 원격 서버는 로컬 파일을 직접 읽을 수 없습니다.

## 설치 조건과 결과물 검수

안내 페이지에 표시된 0.1.32는 Unreal Engine 5.7·5.8, Windows 64비트 베타입니다. 인터넷과 Marso API 키가 필요하며, API는 유료 플랜과 안내된 체험 기간에 제공됩니다. 기존 라이브러리 검색·배치는 크레딧을 쓰지 않지만 생성·리텍스처·PBR 추가는 크레딧을 소모합니다.

첫 테스트에서는 박스로 만든 임시 레벨의 일부만 바꿔 보고, 가져온 메시의 실제 크기, 충돌 형태, 재질 맵, 에셋 사용권을 검수하는 편이 좋습니다. 게임에 적합하다는 홍보 문구는 프로젝트별 폴리곤·메모리 예산을 통과했다는 뜻이 아닙니다.
