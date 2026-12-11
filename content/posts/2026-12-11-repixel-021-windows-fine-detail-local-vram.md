---
title: "RePixel 0.2.1: Windows에서 로컬 생성형 디테일 복원 지원"
date: 2026-12-11T13:00:00+09:00
draft: false
tags: ["Image Restoration","Local AI","Windows"]
summary: "Windows 프리뷰에 Fine detail을 추가했습니다. RTX 3070 실측 조건과 모델이 새로 그린 디테일의 한계를 확인했습니다."
---

Rust 기반 이미지 복원 도구 RePixel 0.2.1은 Windows 프리뷰에 Fine detail을 추가했습니다. 일반 확대와 달리 이 모드는 흐릿한 부분에 그럴듯한 디테일을 새로 생성합니다. 사진이 선명해 보이더라도 모델이 만들어 낸 부분은 원본에서 복구한 정보가 아닙니다.

## 필요한 메모리와 시간

제작자 릴리스 노트는 Windows에서 전용 VRAM 8GB와 시스템 RAM 16GB를 요구합니다. 모델 다운로드는 약 8.1GB이고 설치 중 여유 공간은 약 13GB가 필요하다고 안내합니다. RTX 3070 8GB 한 대에서 1,024픽셀 정사각형 결과에 약 45초, 앱을 켠 뒤 첫 결과에 약 2분이 걸렸습니다. 작업 전에 GPU 메모리와 시스템 RAM을 표시하는 점검 화면도 추가했습니다.

## 어디까지 확인됐나

제작자가 검증한 Windows GPU는 RTX 3070 한 종류입니다. AMD·Intel GPU와 Windows ARM 실기 검증은 공지에서 확인되지 않았으며, Linux용 Fine detail은 제공하지 않습니다. Windows 설치 프로그램은 미서명 프리뷰입니다. 제품 사진이나 문서의 진위가 중요한 작업에서는 원본을 보존하고, 확대 결과의 글자나 숫자를 증거처럼 사용하지 않는 편이 좋습니다.

[공식 0.2.1 변경 사항과 실측 조건](https://github.com/juansebsol/re-pixel/releases/tag/v0.2.1) · [프로젝트 저장소](https://github.com/juansebsol/re-pixel)
