---
title: "ViteHub 알파, Vite 앱의 저장소와 에이전트를 같은 서버 API로 연결"
date: 2026-12-12T04:10:00+09:00
tags: ["Vite","Nuxt","AI 에이전트"]
summary: "v0.10.0을 공개한 ViteHub는 같은 코드에서 저장·인증·에이전트를 쓰되 배포 환경에 맞는 저장 드라이버를 선택한다."
draft: false
---

ViteHub 제작진이 알파 출시 주간에 에이전트, AI 게이트웨이, MCP, 백그라운드 작업과 콘솔을 소개했다. Vite나 Nuxt 앱에서 서버 기능을 가져다 쓰는 라이브러리로, 에이전트와 일반 서버 라우트가 같은 애플리케이션 저장소를 사용할 수 있다. 저장소의 최신 공개 태그로 확인한 v0.10.0에는 필요한 기능을 vitehub 설정에서 켜도록 하는 변경이 포함됐다.

## 배포 대상을 바꿀 때

코드가 같아도 구성은 달라진다. 예를 들어 Cloudflare의 데이터베이스·파일 저장은 D1·R2로 연결할 수 있고, Vercel에서는 환경에 맞는 DB 연결과 Vercel Blob을 쓴다. Node 쪽은 SQLite·Postgres·파일 저장 등 별도 선택지가 있다. 브라우저와 샌드박스도 대상에 따라 다른 제공자를 쓰거나 지원하지 않는다. 사용하려는 기능별로 지원표와 테스트 상태를 같이 확인하는 편이 좋다.

코드는 Apache 2.0이며 0.x 알파라 API가 바뀔 수 있다. 여러 배포 환경에서 공통 동작이 필요하다면 작은 서버 라우트와 에이전트 상태 저장부터 옮겨 보는 것이 안전하다. 라이브러리의 라이선스와 각 호스팅·모델 제공사의 과금 및 이용 약관은 별개다.

- [ViteHub 공식 문서](https://vitehub.dev/)
- [배포 환경별 지원표](https://vitehub.dev/docs/frameworks-hosts/support-matrix)
- [공식 릴리스 v0.10.0](https://github.com/vite-hub/vitehub/releases/tag/v0.10.0)
