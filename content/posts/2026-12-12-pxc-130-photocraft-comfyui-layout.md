---
title: "PxC 1.3.0: PhotoCraft에 ComfyUI 영역별 이미지 생성 추가"
date: 2026-12-12T01:30:00+09:00
tags: ["ComfyUI","PhotoCraft","Image Editing"]
summary: "편집기에서 사각형으로 구도를 지정하고 생성 결과를 새 레이어로 받는다."
draft: false
---

PhotoCraft용 로컬 생성 도구 **PxC 1.3.0**이 12월 10일 공개됐다. **Layout to Image**에서 사각형마다 설명을 입력해 개체나 텍스트의 위치를 지정한다. 이 기능의 지원 모델은 Ideogram 4.6·4, MOSS Image, Flux 3이다. 이번에 추가된 Z-Image Turbo가 이 목록에도 포함된다는 뜻은 아니다.

## 원본을 남기는 로컬 편집

PxC는 선택 영역을 ComfyUI로 보내고 결과를 PhotoCraft에 새 레이어로 돌려준다. 지원 모델에서는 프롬프트 없이 선택 영역을 주변과 자연스럽게 이어 채우거나, 채우기·삭제 결과 세 가지 중 하나를 골라 적용할 수 있다. 생성 결과를 원본에 덮어쓰지 않고 비교할 수 있다는 점이 핵심이다.

macOS 지원은 베타다. 프로젝트 문서는 4MP 초과 생성이 실험적이며 GPU와 메모리에 따라 달라진다고 안내한다. PxC 코드는 MIT 또는 Apache 2.0이고, 가중치는 포함되지 않아 각 모델의 이용 조건을 별도로 확인해야 한다.

- [PxC 1.3.0 릴리스](https://github.com/phil-haderer/pxc/releases/tag/v1.3.0)
- [프로젝트 문서](https://github.com/phil-haderer/pxc)
