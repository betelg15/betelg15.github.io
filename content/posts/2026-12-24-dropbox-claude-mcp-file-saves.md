---
title: "Dropbox와 Claude의 파일 직접 저장: MCP 파일 전송 초안과 실제 기능"
summary: "PDF와 이미지의 직접 저장이 지원되는 환경이 생겼다. MCP 파일 업로드 확장 초안과 대용량 재개 전송 제안은 현재 기능과 별개다."
date: "2026-12-24 06:11:00 +0900"
slug: 2026-12-24-dropbox-claude-mcp-file-saves
tags: [MCP, AI Agent, Dropbox]
---

Dropbox는 12월 23일 Claude에서 파일을 직접 저장하는 기능과 MCP 업로드 표준화 작업에 관해 소개했다. 공식 도움말에서도 파일 전송이 활성화된 환경에서 PDF와 이미지 같은 지원 형식의 직접 저장이 가능하다고 확인된다. 이전에는 생성 텍스트 저장 위주였던 기능의 확장이다.

## 지금 가능한 것

지원되는 파일을 Dropbox에서 Claude로 가져오거나, 생성한 파일을 Dropbox에 저장할 수 있다. 원본 파일에 대한 편집 권한이 있다면 수정된 내용을 원본에 반영하는 기능도 있다. 사용 중인 Claude 환경의 파일 전송 기능이 켜져 있어야 하며, 조직의 정책과 기존 Dropbox 접근 권한이 계속 적용된다.

## 표준화가 필요한 이유

MCP의 실험적 파일 전송 확장은 대용량 파일 자체를 모델의 문맥에 넣지 않고 앱과 저장 서비스 사이에서 전달하는 것을 목표로 한다. 모델의 요청이 파일을 실제로 저장했다는 뜻은 아니다. 서버의 검증과 완료 응답이 필요하다.

Dropbox의 발표는 대용량 전송 중 연결이 끊기면 이미 받은 부분을 확인하고 이어서 전송하는 방식에 대한 향후 표준화 제안을 포함한다. 이것은 현재 모든 MCP 클라이언트가 재개 전송을 지원한다는 의미가 아니다. 확장 자체가 실험 단계이며, 구체적인 최대 파일 크기와 지원 환경은 각 제품의 최신 문서를 확인해야 한다.

## 제품 개발 관점

AI가 만든 결과물을 팀의 기존 저장소에서 검토·수정할 수 있게 되면 수동 다운로드와 재업로드를 줄일 가능성이 있다. 실제 도입에서는 파일의 저장 완료 여부, 버전, 수정 권한, 실패 시 사용자에게 보여주는 상태를 먼저 검증해야 한다. 연결된 계정이나 권한 없이 모든 문서를 저장할 수 있는 기능은 아니다.

## 출처

- [Dropbox 공식 발표](https://x.com/Dropbox/status/2135827799294308740)
- [Dropbox 공식 Claude 연동 도움말](https://help.dropbox.com/integrations/connect-dropbox-to-claude)
- [MCP 파일 전송 확장 공식 설명](https://blog.modelcontextprotocol.io/posts/exploring-file-uploads-and-downloads-in-mcp/)
- [MCP 파일 전송 작업반 12월 회의](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/3648)
