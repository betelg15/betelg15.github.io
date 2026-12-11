---
title: "Gemini Notebook MCP에 파일 업로드 추가: 4MiB와 처리 상태 확인"
slug: gemini-notebook-mcp-upload-source-4mib
date: 2026-12-11T10:00:00+09:00
draft: false
tags: ["Gemini Notebook","MCP","Google","소스 업로드"]
summary: "에이전트가 MCP로 로컬 파일을 소스로 올릴 수 있습니다. 4MiB 제한과 REST 업로드의 200MiB 제한은 별개입니다."
---

Google의 [Gemini Notebook MCP 문서](https://developers.google.com/notebook/docs/mcp)에 파일을 직접 올리는 도구가 추가됐다. URL이나 텍스트를 소스로 등록하는 방식과 달리, 로컬 PDF 등의 파일도 노트북 소스로 전달할 수 있다. 원격 MCP 서버는 공개 프리뷰이며, 문서상 개인 Google 계정에 노트북 범위의 OAuth 권한이 필요하다.

### 4MiB가 모든 업로드 경로의 상한은 아니다

MCP의 upload_source는 원본 기준 최대 4MiB를 Base64로 전달한다. Google은 인코딩 뒤 도구 호출 크기까지 감안해 약 1MB 미만 파일을 권장한다. 더 큰 파일은 REST UploadSource 경로가 최대 200MiB를 지원한다. 두 경로의 사용자별 업로드 제한은 분당 20건으로 공유되므로, 도구를 바꿔 두 개의 할당량을 쓰는 방식은 아니다.

### 파일이 올라간 것과 읽을 수 있는 것은 다르다

소스를 등록한 뒤 get_source로 처리 상태를 구분할 수 있다. 등록 직후 처리 중이면 곧바로 답변에 포함됐다고 보고하지 말고, 사용 가능 상태인지 확인해야 한다. 운영 연동에서는 어떤 파일을 어느 노트북으로 보낼지 먼저 보여주고, 승인된 자료만 전달하는 편이 낫다. 이 글은 공식 문서를 확인한 것이며 실제 계정에서 업로드나 처리 속도를 테스트하지 않았다.
