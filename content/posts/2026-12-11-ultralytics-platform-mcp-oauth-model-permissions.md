---
title: "Ultralytics Platform MCP: 모델 성능 조회와 배포 권한을 분리"
slug: "ultralytics-platform-mcp-oauth-model-permissions"
date: 2026-12-11T03:20:00+09:00
draft: false
tags: ["Ultralytics","MCP","MLOps","OAuth"]
summary: "OAuth로 연결하는 원격 서버다. 모델을 읽는 작업과 크레딧을 쓰거나 모델을 배포하는 작업은 같은 권한을 줄 필요가 없다."
---

Ultralytics가 Platform의 원격 MCP 서버를 공개했다. OAuth를 지원하는 AI 앱에서 모델·데이터셋·학습 상태 조회부터 내보내기·배포까지 도구로 연결할 수 있다. 앞서 공개된 로컬 에이전트 작업 공간 Lite의 업데이트와는 별개다.

## 처음에는 조회 권한으로 충분하다

공식 문서는 조회, 생성·편집, 학습·배포 권한을 구분한다. 실험별 mAP50-95를 비교하거나 모델 메타데이터를 읽는 작업이라면 조회만 먼저 연결하면 된다. 학습과 내보내기, 배포 등 오래 걸리는 요청은 접수 후 상태 조회로 결과를 확인하는 방식이다. 도구가 변경이나 과금 가능성을 표시해도 AI 앱이 매번 승인 창을 띄운다고 단정할 수는 없다.

클라우드 학습과 배포, 호스팅 추론은 작업 공간 크레딧을 사용한다. 자동 충전을 켜 놓았다면 저장된 결제수단에도 영향이 갈 수 있다. 또 이 서버의 도구 호출은 로컬 파일 첨부를 받지 않는다. 따라서 팀에서는 조회 전용 연결과 배포용 연결을 분리하고, 모델 교체 전에 사람이 대상과 예상 비용을 확인하는 편이 낫다.

출처: [Ultralytics Platform MCP 문서](https://docs.ultralytics.com/platform/mcp) · [공식 발표](https://x.com/ultralytics/status/2131082869950824777)
