---
title: "Gentle Shell Desktop 0.1.35가 코딩 에이전트 작업을 나누는 방법"
date: 2026-12-10T23:00:01+09:00
draft: false
slug: "gentle-shell-desktop-0135-rpc-worktrees"
tags: ["AI","개발도구"]
---

Gentle Shell Desktop은 Rust와 GPUI로 만든 코딩 에이전트 작업 화면입니다. 12월 8일 공개된 0.1.35에서는 기본 화면을 Expanded로 바꾸고, 초기 설정 로그 복사와 누락됐던 서버 구성요소를 복구했습니다. 여러 에이전트를 쓰는 기능 전체가 이번에 처음 생긴 것은 아닙니다. [공식 릴리스](https://github.com/Gentleman-Programming/gentle-shell-gpui/releases/tag/v0.1.35)

이 앱은 탭마다 Gentle Shell의 별도 프로세스를 띄우고 RPC로 통신합니다. 같은 프로젝트에서 에이전트와 터미널, 변경 내역을 한 화면에 놓고 작업별 Git worktree를 나눌 수 있습니다. 프로젝트 문서에는 변경 묶음별로 수락하거나 거절하는 리뷰 기능도 나옵니다. 이 구조는 여러 요청을 나란히 보는 데 도움이 되지만, 작업 디렉터리를 나누는 것이 보안 격리나 권한 제한을 대신하지는 않습니다.

써 본다면 첫 실험은 로직 수정과 문서 정리처럼 서로 다른 파일을 건드리는 작은 작업 두 개가 적당합니다. 각 작업의 디렉터리와 변경 범위를 먼저 정하고, 최종 합치기 전에 테스트와 변경 내역을 직접 확인하면 됩니다. 공식 프로젝트는 macOS·Windows·Linux 배포를 안내합니다. 다른 도구보다 메모리를 적게 쓴다는 주장이나 현재 모든 플랫폼에서의 안정성은 독립 확인하지 않았습니다.

[공식 프로젝트](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [공식 제품 설명](https://gentlemanprogramming.com/gentle-shell-desktop/) · [X에서 본 소개](https://x.com/brixtonpham/status/2130941082381025321)
