---
title: "Runway CLI 0.1.1 공개: 생성 API의 명령줄 관리 기능"
summary: "공식 GitHub에서 Apache-2.0 CLI와 12월 21일 0.1.1 릴리스를 확인했다. API 작업 상태, 모델·비용 조회, JSON 출력 등 자동화 범위를 살펴본다."
date: "2026-12-24 16:10:00 +0900"
slug: "2026-12-24-runway-cli-01-public-api"
tags: [AI, Runway, CLI, Developer Tools]
---

Runway의 공식 명령줄 인터페이스가 GitHub에 공개됐다. [릴리스 목록](https://github.com/runwayml/cli/releases)에는 12월 21일 v0.1.0과 v0.1.1 배포가 기록되어 있으며, 현재 저장소는 Apache-2.0 라이선스를 표기한다.

## 무엇을 지원하나

새로운 생성 모델이 아니라 Runway Public API를 터미널에서 다룰 수 있게 만든 도구다. 개발자는 워크스페이스에서 제공되는 모델과 가격 및 파라미터를 조회하고, 이미지·영상·3D 메시 등의 생성 요청 상태를 확인하며 결과를 관리할 수 있다. JSON 형식의 결과를 제공하기 때문에 다른 프로그램과 연계하기 쉽다는 점이 특징이다.

공식 저장소는 macOS와 Linux의 Homebrew, Node.js 기반 npm 배포, 일부 운영체제용 독립 실행 파일을 안내한다.

## 오픈소스와 무료 서비스는 다르다

CLI 코드의 Apache-2.0 라이선스는 Runway의 생성 모델과 호스팅 비용까지 무료라는 의미가 아니다. [공식 Quickstart](https://docs.dev.runwayml.com/guides/quickstart/)는 Runway API 계정과 인증, 크레딧을 전제로 한다. 로컬 미디어가 요청에 포함되면 자동 업로드될 수 있으므로 파일의 사용 권한과 외부 전송 범위도 고려해야 한다.

## 자동화 관점

서비스를 연동할 때는 작업 상태, 실패 처리, 크레딧 비용, 결과물의 검수 기록을 함께 관리하는 것이 중요하다. CLI의 JSON 응답과 상태 조회 기능은 이런 운영 흐름에 연결할 수 있지만, 도구가 결과의 품질이나 비용 절감을 자동으로 보장하지는 않는다. 실제 생성 작업을 실행하거나 계정에 연결해 가격을 측정한 것은 아니다.

## 출처

- [Runway 공식 CLI 저장소](https://github.com/runwayml/cli)
- [Runway CLI 릴리스 목록](https://github.com/runwayml/cli/releases)
- [Runway Dev 공식 Quickstart](https://docs.dev.runwayml.com/guides/quickstart/)
