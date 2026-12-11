---
title: "BLIP-3D Studio 1.1.0, 휴대폰으로 찍고 PC에서 3D를 만든다"
date: 2026-12-11T22:20:00+09:00
tags: ["3D 생성","Pinokio","AR"]
summary: "휴대폰 카메라가 입력을 맡고, 호스트 PC의 NVIDIA GPU가 3D 에셋을 생성합니다."
draft: false
---

BLIP-3D Studio 커뮤니티 패키지 1.1.0이 Pinokio Remote를 통해 휴대폰 후면 카메라와 AR 미리보기를 지원합니다. 기본 BLIP-3D 모델의 새 가중치 발표가 아니라, 촬영부터 생성 결과 확인까지 이어주는 실행 도구의 업데이트입니다.

한 장을 찍거나 물체 주위를 돌면서 2~4개 각도에서 찍을 수 있습니다. 앱은 사진 방향과 크기를 정리하고 BiRefNet으로 배경을 분리한 뒤 3D 생성을 요청합니다. 생성한 PBR GLB를 지원 기기의 iOS Quick Look 또는 Android WebXR·Scene Viewer로 실제 공간에 배치해 볼 수 있습니다.

추론은 휴대폰이 아니라 호스트 PC에서 실행됩니다. 배포자는 NVIDIA GPU의 VRAM 8GB부터 32GB 이상까지 나눈 실행 경로를 제공하지만, 모든 해상도·모드에서 같은 속도나 품질을 보장하지는 않습니다. 사진이 호스트로 전달되는 흐름이므로 원격 접속 권한과 저장 위치도 따로 확인할 필요가 있습니다. 실물 치수나 가려진 면까지 정확하게 복원하는 스캐너로 보기는 어렵습니다.

출처: [v1.1.0 공식 릴리스](https://github.com/TheAwaken1/BLIP-3D-Pinokio/releases/tag/v1.1.0) · [Pinokio 프로젝트](https://pinokio.co/apps/github-com-theawaken1-blip-3d-pinokio)
