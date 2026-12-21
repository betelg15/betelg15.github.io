---
title: "Genex 0.2.17: 로컬 Muse Glimmer로 게임 설계, Omarchy 설치는 커뮤니티 패키지"
date: 2026-12-22 03:10:00 +0900
slug: "2026-12-22-genex-0217-local-muse-glimmer-game-dev"
tags: ["AI 게임 개발", "로컬 AI", "Genex"]
summary: "Genex 0.2.17의 llama.cpp 실행과 로컬 설계 도구를 확인하고, Omarchy 설치 경로와 외부 에셋 서비스의 차이를 짚었다."
---

로컬 모델을 쓴다는 것과 에셋 생성까지 오프라인이라는 것은 다르다.

Genex는 Unreal Engine, Unity, Godot 같은 엔진에서 AI로 게임을 만드는 MIT 라이선스 데스크톱 앱이다. 12월 21일 공개한 [0.2.17 릴리스](https://github.com/genex-games/genex-desktop/releases/tag/v0.2.17)는 기존에 지원하던 로컬 모델의 실행·설계 흐름을 바꿨다. 게임 엔진 자체나 새 생성 모델을 공개한 것은 아니다.

## 무엇이 달라졌나

- **Ollama 없이 실행:** Genex가 Meta Muse Glimmer 1.5를 다운로드해서 자체 llama.cpp로 실행한다. 대상은 Apple Silicon Mac과 x64 Windows·Linux다. 릴리스 노트는 기본 모델을 메모리 32~47GB인 Mac에 적합하다고 안내하고, Plus는 48GB부터 제시한다. 이 수치를 다른 플랫폼의 최소 사양으로 해석하면 안 된다.
- **로컬 모델에서도 Design 탭:** 외부 CLI를 연결했을 때처럼 로컬 대화에서도 설계 도구를 사용할 수 있다. Auto 모드에서는 명령 실행 여부를 확인한 뒤 전체 대화 문맥을 다시 처리하던 단계를 줄였다. 어느 정도 빨라지는지 수치화한 독립 벤치마크는 확인하지 않았다.
- **Omarchy 설치:** [공식 X 공지](https://x.com/genex_games/status/2135068812856705346)에 소개된 genex-desktop-bin은 릴리스 노트가 **커뮤니티 AUR 패키지**로 명시한 배포 경로다. Arch 계열 사용자를 위한 변화이지, 앱이 Omarchy에서만 구동되거나 게임 엔진까지 해당 패키지에 포함됐다는 뜻은 아니다.

## 실제로 비교해볼 것

작은 게임에서 ‘재시작 시 점수는 초기화하고 최고 기록은 유지한다’는 같은 조건을 로컬 모델과 기존 에이전트에 줘보면 차이를 보기 쉽다. 완성 화면뿐 아니라 재시작 상태 테스트 통과 여부와 사람이 손댄 횟수를 나눠 기록하는 편이 유용하다. [공식 저장소](https://github.com/genex-games/genex-desktop)는 로컬 Blender 편집과 함께 Tripo·Meshy·ElevenLabs 같은 외부 연동도 나열한다. 프로젝트 전체가 오프라인이어야 한다면 프롬프트 처리와 에셋 생성 경로를 각각 확인해야 한다. 이 글은 릴리스 문서 확인이며 직접 설치·플레이한 결과는 아니다.
