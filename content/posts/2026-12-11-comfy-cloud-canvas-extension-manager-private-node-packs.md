---
title: "Comfy Cloud, 캔버스에서 커스텀 노드 팩을 설치하는 방식 공개"
slug: comfy-cloud-canvas-extension-manager-private-node-packs
date: 2026-12-11T09:00:00+09:00
draft: false
tags: ["ComfyUI","Comfy Cloud","Workflow"]
summary: "11월의 Custom Build와 이번 캔버스 내 Extension Manager 안내를 구분했다."
---

[ComfyUI의 공식 안내](https://x.com/ComfyUI/status/2131173033503334422)는 Comfy Cloud의 Extension Manager에서 캔버스를 벗어나지 않고 환경을 구성하는 방법을 소개했다. 커뮤니티 노드 팩을 고르거나, GitHub·ZIP으로 자체 팩을 가져올 수 있다고 밝혔다. 클라우드가 커스텀 노드를 처음 실행한다는 뜻은 아니다. 11월 [Custom Build 공지](https://blog.comfy.org/p/your-custom-comfyui-is-now-in-comfy)는 이미 개발자 플랫폼에서 노드, 모델, LoRA와 의존성을 패키징한 뒤 같은 캔버스에서 실행하는 흐름을 안내했다.

## 이번 차이는 설정하는 곳

기존 흐름이 준비한 빌드를 캔버스에서 골라 쓰는 데 초점이 있었다면, 새 안내는 작업 화면에서 노드 팩을 가져오는 경험에 초점을 맞춘다. 공개 안내만으로는 모든 노드의 Python·CUDA 의존성이 지원되거나 모든 계정에 같은 메뉴가 노출된다고 단정할 수 없다. 11월 공지의 유료 Custom Build 조건도 새 UI의 정확한 제공 범위와 동일하다고 가정하면 안 된다.

팀 환경을 옮길 때는 민감정보가 없는 작은 워크플로로 시작하고, 직접 관리하는 노드 팩을 넣기 전에 코드와 의존성을 확인하는 편이 낫다. 동일한 입력과 시드로 출력을 비교하고, GPU 실행 비용과 모델 저장 비용도 따로 확인할 항목이다.
