---
title: "Angelo 2.3: 관절 마커를 확인한 뒤 리깅하는 Blender 포크"
slug: angelo-23-blender-agent-rig-markers-local-models
date: 2026-12-11T08:10:00+09:00
draft: false
tags: ["Blender","3D","MCP"]
summary: "Blender 5.3 기반 독립 배포판의 리깅·베이크·로컬 모델 연동과 운영체제 조건을 정리했다."
---

[Angelo 2.3 릴리스 노트](https://angelo.studio/releases)의 발표일은 12월 6일이다. Blender 5.3.0을 기반으로 한 독립 GPL 배포판으로, Blender Foundation의 공식 제품은 아니다. 이번 판에서 실무적으로 눈에 띄는 변화는 에이전트의 관절 후보 제안과 사람이 확인한 뒤 실제 리그를 만드는 단계가 분리됐다는 점이다.

## 자동 리깅도 관절 확인이 먼저

Rig from Markers는 서 있는 캐릭터의 관절 위치를 마커로 보여준다. 에이전트를 쓰면 이미지에서 관절 후보를 제안할 수 있지만, 리그가 자동으로 확정되는 것은 아니다. 마커를 검토한 뒤 Rigify 기반 IK/FK 리그를 생성하고 메시를 연결한다. 여러 저해상도 메시를 이름으로 고해상도 원본과 짝지어 한 번에 텍스처를 베이크하는 기능도 추가됐다. 기존 캐릭터 한 개를 복제해 손가락, 팔꿈치 변형, 익스포트 후 계층 구조부터 확인해 볼 만하다.

## 내 모델 서버에 연결할 수 있다

[공식 문서](https://angelo.studio/docs)는 Ollama·LM Studio·vLLM·llama.cpp 같은 별도 모델 서버 설정과 Claude Code·Codex 등 외부 클라이언트의 MCP 연결을 구분한다. 앱의 소스 라이선스와 연결한 모델·서비스의 조건은 별개다. Apple Silicon용 macOS 26 이상, Windows 배포본, Linux x86-64 베타(glibc 2.28 이상)가 안내돼 있다. 특정 연산의 최고 배속을 전체 씬 작업이나 AI 응답 속도로 일반화할 근거는 없다.
