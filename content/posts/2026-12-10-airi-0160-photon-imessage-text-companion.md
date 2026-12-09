---
title: "AIRI 0.16.0과 Photon 연동: 데스크톱 AI 캐릭터가 iMessage로 답장"
date: 2026-12-10T04:40:24+09:00
slug: airi-0160-photon-imessage-text-companion
tags: [AIRI, Photon, iMessage, 오픈소스]
draft: false
---

오픈소스 AI 캐릭터 프로젝트 AIRI가 [v0.16.0 릴리스](https://github.com/moeru-ai/airi/releases/tag/v0.16.0)에 Photon을 통한 iMessage 연동을 추가했다. AIRI가 데스크톱에서 실행 중이면 iMessage로 받은 텍스트를 캐릭터가 처리하고 같은 채널로 답장할 수 있다. 버전은 12월 4일에 올라왔고, [Photon의 연동 안내](https://photon.codes/blog/project-airi-imessage)는 12월 8일 공개됐다.

## 실행 환경과 메시지 중계는 별개

Photon 문서에 따르면 보낸 사람별로 대화 세션을 구분하고 입력 중 표시를 지원한다. 외부에서 접속 가능한 로컬 주소를 공개하거나 Mac을 중계 서버로 따로 운영할 필요는 없지만, Photon 프로젝트와 API 인증이 필요하고 답장을 생성할 AIRI는 실행돼 있어야 한다.

이번 연동이 받는 것은 **1:1 일반 텍스트**다. 이미지, 스티커, 음성 메시지, 단체 채팅은 지원하지 않는다. AIRI를 직접 실행한다는 것과 메시지 처리 전체가 로컬에서 끝난다는 것은 다르다. 메시지는 Photon을 거치므로, 업무용으로 쓰기 전에는 메시지와 모델 입력이 어느 서비스에 전달되는지 확인해야 한다.
