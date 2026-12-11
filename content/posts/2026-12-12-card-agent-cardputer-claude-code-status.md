---
title: "Card Agent, M5Stack Cardputer로 Claude Code 작업 상태 표시"
date: 2026-12-12T00:00:00+09:00
tags: ["Claude Code","Embedded"]
summary: "Claude Code 세션 상태를 책상 위의 Cardputer로 보내 작업 중인지, 응답을 기다리는지 표시하는 MIT 프로젝트입니다."
draft: false
---

## 무엇이 공개됐나

Card Agent는 Claude Code가 작업 중인지, 사용자 입력을 기다리는지, 끝났는지를 M5Stack Cardputer의 색과 표정으로 보여주는 개인 프로젝트입니다. 12월 11일 개발자가 공개했습니다. 저장소는 MIT 라이선스입니다.

Claude Code 훅이 세션마다 작은 상태 파일을 남기고, 별도 프로세스가 상태를 읽어 같은 네트워크에 있는 Cardputer로 전송합니다. 펌웨어가 LLM을 실행하거나 코드를 읽는 것은 아닙니다. 다른 도구는 상태가 바뀔 때 JSON 한 줄을 내보내는 입력으로 연결할 수 있지만, Claude Code 외 모든 도구의 통합을 기본 제공하는 것은 아닙니다.

## 설치 전 확인할 점

Cardputer는 2.4GHz Wi‑Fi가 필요합니다. 기본 연결은 작업 내용이 아닌 폴더 이름을 보내며, 펌웨어가 받는 상태 메시지에는 암호가 없습니다. 공유 네트워크에서 운영하거나 폴더 이름 자체가 민감한 작업에 쓰기 전에는 그 범위를 확인해야 합니다. 새 세션이나 입력 대기를 터미널 밖에서 보려는 개인 작업 공간에 더 잘 맞습니다.

- [Card Agent 저장소와 연결 방식](https://github.com/motionharvest/card-agent)
