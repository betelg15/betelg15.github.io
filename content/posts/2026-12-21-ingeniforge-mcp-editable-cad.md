---
title: "IngeniForge: 에이전트가 그럴듯한 그림 대신 수정 가능한 CAD를 만든다"
date: 2026-12-21 23:05:00 +0900
slug: "2026-12-21-ingeniforge-mcp-editable-cad"
tags: ["CAD", "MCP", "3D 프린팅"]
summary: "IngeniForge는 설계 에이전트를 build123d와 OpenCascade에 연결한다. 편집 가능한 형상과 제조 검증의 차이를 짚는다."
---

[IngeniForge](https://github.com/pytomprog/ingeniforge)는 Claude나 Codex 같은 에이전트가 CAD 명령을 호출하도록 만든 공개 MCP 서버다. 에이전트가 형상을 이미지로 그려 내는 대신, 부품과 구멍·힌지 같은 요소를 지정하면 build123d와 OpenCascade가 기하를 계산한다. 제작자는 관절이 있는 책상 램프 설계 예시를 공개했다.

## 결과물은 한 장의 이미지가 아니다

저장소 설명에 따르면 모델을 로컬 3D 화면에서 확인하고 편집할 수 있다. 부품을 전달할 때는 STL·3MF뿐 아니라 다른 CAD 도구에서 쓸 STEP과 2D DXF를 내보낼 수 있다. 처음부터 메시만 내보내는 방식보다, 구멍 위치나 조립 치수를 변경한 뒤 형상을 다시 확인하기에 적합한 구성이다.

## 무엇을 실제로 시험했나

프로젝트 문서는 Linux에서 Claude와 실제 설계 대화를 시험했다고 설명한다. Codex는 서버 연결을 시험했지만 실제 설계 대화까지 확인하지 않았고, Windows·macOS의 Claude도 같은 수준의 검증을 제시하지 않는다. 형상이 계산됐다는 사실이 강도나 전기 안전을 입증하지는 않는다.

우선 전기 부품이 없는 작은 브래킷 등에서 치수 변경, 부품 간 맞춤, STEP 재열기까지 확인해 보는 편이 좋다. 램프처럼 안전 검토가 필요한 물건은 설계 파일이 나왔다는 이유로 검증을 생략할 수 없다.

출처: [공식 저장소와 지원 범위](https://github.com/pytomprog/ingeniforge) · [책상 램프 시연 소개](https://3dprinting.com/news/ingeniforge-mcp-toolkit-lets-ai-agents-design-printable-hardware/)
