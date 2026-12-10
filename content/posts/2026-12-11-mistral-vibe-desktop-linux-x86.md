---
title: "Mistral Vibe Desktop: 리눅스에서 Work와 Code 사용하기"
slug: "mistral-vibe-desktop-linux-x86"
date: 2026-12-11T01:50:00+09:00
draft: false
tags: ["Mistral","Linux","코딩 에이전트"]
summary: "x86-64용 AppImage와 Debian 패키지가 제공되며 ARM은 지원하지 않습니다."
---

Mistral Vibe Desktop을 리눅스에서도 사용할 수 있습니다. 기존 macOS·Windows 앱처럼 **Work와 Code**를 한 창에서 사용하는 버전입니다. Mistral의 공식 설치 문서는 **x86-64**용 AppImage와 Debian 패키지를 안내하며 ARM은 지원하지 않는다고 명시합니다.

## 우분투에선 패키지 선택이 보안에 영향을 줍니다

공식 요구사항은 Ubuntu 22.04·Debian 12 이상, 또는 glibc 2.35 이상을 제공하는 배포판입니다. 로그인 유지에는 GNOME Keyring이나 KDE Wallet 같은 키 저장소가 필요합니다. Mistral은 Ubuntu에서는 Debian 패키지를 권장합니다. Ubuntu 24.04 이상에서 AppImage는 Chromium 샌드박스에 필요한 사용자 네임스페이스 제약 때문에 동일한 보호를 유지하지 못한다고 설명합니다.

이번 소식은 데스크톱 설치 대상이 늘었다는 뜻입니다. 데스크톱 앱이 로컬에서 실행되는 것과, 연결된 모델까지 오프라인으로 추론하는 것은 별개입니다. 회사 저장소에 연결하기 전 작업이 로컬 세션인지 클라우드 세션인지와 어떤 파일이 전달되는지 확인하는 편이 좋습니다.

- [Mistral Linux 공식 문서](https://docs.mistral.ai/vibe/code/desktop/linux) · [Vibe 제품 페이지](https://mistral.ai/products/vibe)
