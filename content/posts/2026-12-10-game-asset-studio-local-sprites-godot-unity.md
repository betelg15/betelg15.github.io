---
title: "Game Asset Studio: 로컬에서 2D 스프라이트를 만들고 Godot·Unity로 내보내기"
date: 2026-12-10T09:40:02+09:00
slug: game-asset-studio-local-sprites-godot-unity
tags: ["게임 개발", "ComfyUI", "로컬 AI"]
draft: false
---

Game Asset Studio는 2D 게임 에셋의 생성과 내보내기를 한곳에 묶은 공개 프로젝트다. [X 소개](https://x.com/mapte_fireball/status/2129768349618024493)가 가리킨 [원본 저장소](https://github.com/JaySpiffy/GameAssetStudio)는 캐릭터 스프라이트, 4·8방향 애니메이션, 자동 타일, 음향 작업과 Godot 4·Unity 내보내기를 문서화한다. 새 생성 모델을 발표한 것이 아니라 ComfyUI의 여러 모델과 에셋 편집·내보내기를 연결한 도구다.

개발자 문서에는 RTX 4080이 포함된 NVIDIA 30·40 시리즈 16–24GB 경로와, 정지 이미지 등으로 범위를 줄인 12GB 경로가 따로 나온다. macOS나 저사양 노트북에서 실행하는 UI·내보내기 구성은 원격 또는 LAN ComfyUI 서버를 사용할 수 있다. 화면이 로컬에서 열린다는 것과 이미지 생성 연산도 같은 장치에서 이뤄진다는 것은 다르다.

16GB에서 모든 모델을 동시에 실행한다거나 생성 시간이 일정하다는 뜻은 아니다. 게임에 넣기 전에는 방향별 프레임의 실루엣, 피벗 및 투명 배경을 직접 비교하는 편이 좋다. 저장소 코드의 MIT 라이선스와 별도로 사용한 모델·오디오의 조건은 [프로젝트의 모델 및 오디오 라이선스 안내](https://github.com/JaySpiffy/GameAssetStudio#model--audio-licenses)와 원 배포처에서 확인해야 한다.
