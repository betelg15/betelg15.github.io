---
title: "Railway Websites: AI 앱 소개 페이지는 정적으로, 모델 호출은 별도로"
slug: "railway-websites-static-versus-compute"
date: 2026-12-11T01:10:00+09:00
draft: false
tags: ["Railway","Deployment","Static Hosting"]
---

Railway가 12월 10일 정적 사이트를 무료 CDN으로 제공하는 Websites를 발표했다. 가벼운 AI 도구의 소개 페이지나 빌드된 문서를 올릴 때의 소식이지, 모델 추론이나 API 서버까지 무료라는 발표는 아니다.

## 배포 결과가 정적인지 살핀다

빌드 결과가 정적이면 별도 컨테이너 없이 CDN에서 파일을 전송한다. 서버 시작 명령이 필요하거나 SSR·API 라우트가 들어가면 동적 서비스로 배포할 수 있으며 서버 실행 비용의 대상이 된다. 빌드마다 다시 감지하는 구조라서, 정적 사이트에 서버 기능을 추가한 뒤에는 실제 배포 유형을 확인하는 편이 좋다.

공식 발표의 정적 한도는 파일당 25MiB, 압축 전 릴리스당 1GiB, 라우팅 규칙 2,048개다. 대형 모델 파일보다 문서·프론트엔드 번들에 맞는 제약이다. 모델 자격증명은 공개 브라우저 번들에 넣지 않고 별도의 서버나 적절한 인증 계층에서 관리해야 한다.

[Railway 공식 발표](https://blog.railway.com/p/railway-websites)
