---
title: "WarpBuild Persistent Runners: 빌드 디스크를 재사용할 때의 득실"
slug: "warpbuild-persistent-runners-ci-disk"
date: 2026-12-11T02:00:00+09:00
draft: false
tags: ["CI","GitHub Actions","WarpBuild"]
summary: "빌드 디스크를 재사용해 준비 시간을 아끼지만 저장과 읽기 비용, 다음 작업에 남는 파일을 확인해야 합니다."
---

WarpBuild가 12월 10일 **Persistent Runners**를 발표했습니다. 지원하는 Ubuntu x64와 macOS 26 러너는 작업이 끝날 때 루트 디스크를 저장하고, 같은 저장소와 키를 쓰는 다음 작업에서 이어받을 수 있습니다. 의존성이나 특정 캐시 폴더만 남기는 방식과 달리 설치한 도구와 빌드 결과도 디스크에 남을 수 있습니다.

공급사의 Signal Android 예시에서는 새 커밋 뒤 Gradle 빌드가 GitHub 러너 8분 22초에서 이 기능을 켠 러너 1분 44초로 줄었습니다. 표는 최소 3회 실행 중앙값이며 서로 다른 러너 환경을 비교했습니다. 같은 WarpBuild의 일반 러너는 7분 5초였습니다. 따라서 최대 4.8배가 다른 저장소나 첫 빌드에도 적용된다는 뜻은 아닙니다.

러너 시간 외에 변경 디스크 저장과 쓰기, 캐시에서 제공되지 않는 읽기에 별도 요금이 붙습니다. 공급사가 알려진 자격 증명 파일을 지우더라도 모든 프로젝트 비밀 파일이 자동 제거되는 것은 아닙니다. 먼저 한 프로젝트에서 첫 실행과 반복 실행의 시간, 저장 비용, 어떤 파일이 다음 실행에 남는지를 함께 확인하는 게 좋습니다.

- [WarpBuild 기능 문서와 비교 표](https://www.warpbuild.com/docs/ci/features/persistent-runners)
