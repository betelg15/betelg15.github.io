---
title: "MCP Python SDK 2.4.0: OAuth 클라이언트 내장, Python 3.10 지원 종료"
date: 2026-12-22 01:12:00 +0900
slug: "2026-12-22-mcp-python-sdk-240-oauth-skills-middleware"
tags: ["MCP","Python","OAuth","개발 도구"]
summary: "MCP Python SDK가 사용자·서비스별 OAuth와 Skills·미들웨어 확장점을 추가했다. 기존 배포 환경에서 먼저 확인할 호환성을 짚었다."
---

MCP 공식 Python SDK 2.4.0이 12월 18일 공개됐다. 원격 MCP 서버에 접속하는 클라이언트용 OAuth를 표준 SDK에 추가하고, Skills 배포와 미들웨어 연결 지점을 제공한다. [공식 2.4.0 릴리스](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0)

## 실행 주체에 맞춰 인증 방식을 고른다

데스크톱이나 CLI는 브라우저 로그인, 여러 사용자가 접속하는 웹 앱은 사용자별 OAuth, 백그라운드 서비스는 클라이언트 자격 증명 방식으로 나뉜다. 이미 발급된 토큰을 쓰는 방식도 별도로 있다. 토큰 저장·갱신이 들어왔지만, 어느 사용자가 어떤 권한으로 어떤 서버를 호출할 수 있는지는 서비스 쪽에서 여전히 관리해야 한다. 기존 OAuthClientProvider는 폐기 예정이다.

Skills 확장은 서버가 에이전트용 파일을 제공하는 기능이고, 미들웨어는 도구 호출 등을 앱에서 검사하거나 거부할 수 있는 연결 지점이다. 둘 다 릴리스에서 잠정 기능으로 분류된다. 따라서 배포 이후의 호환성이 필요하면 기존 클라이언트와 함께 통합 테스트를 돌려야 한다. [확장 문서](https://py.sdk.modelcontextprotocol.io/advanced/extensions/)

## 배포 이미지부터 확인할 것

Python 3.10 환경에서는 새 버전이 아니라 2.3.0이 계속 설치된다. 2.4.0은 Python 3.11 이상이 필요하고 3.15를 지원한다. 배포 이미지가 3.10이면 개발자 PC만 올려서 끝낼 수 없다. 먼저 실행 버전을 확인한 뒤, 개발 환경에서 사용자별 재로그인·토큰 갱신과 기존 도구 응답 형태를 시험하는 편이 좋다. [릴리스 소개 게시물](https://x.com/devtoolboxnews/status/2134829100959211946)
