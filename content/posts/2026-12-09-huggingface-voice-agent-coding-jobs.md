---
title: "Hugging Face voice-agent, 코딩 작업을 말로 맡기고 진행 상황도 묻는다"
date: "2026-12-09T01:22:17+09:00"
slug: "huggingface-voice-agent-coding-jobs"
tags: [Hugging Face, 음성 AI, 코딩 에이전트]
summary: "데스크톱에서 대화하는 음성 앱과 백그라운드 코딩 작업을 연결한 Apache 2.0 프로젝트입니다."
---

Hugging Face가 데스크톱 음성 도구 voice-agent를 공개했습니다. 새 코딩 모델이 나온 것이 아니라, 음성 대화에서 기존 코딩 에이전트에 일을 맡기는 앱입니다. 대화는 작은 데스크톱 캐릭터를 통해 진행되고, 코딩 작업은 별도로 실행돼 결과를 기다리는 동안에도 진행 상황을 묻거나 후속 요청을 할 수 있습니다.

## 음성 대화와 코딩은 별도로 실행됩니다

공식 저장소는 Claude Code, Codex, OpenCode 등 여러 코딩 도구 연결을 안내합니다. 예를 들어 테스트 실행을 맡기고 완료 전에 진행 상황을 묻거나, 다음에 확인할 항목을 덧붙일 수 있습니다. macOS의 Codex·Claude 데스크톱 앱 연결은 실험 기능으로 표시돼 있습니다.

## 데스크톱 앱이지만 완전한 오프라인 도구는 아닙니다

기본 음성 연결은 Hugging Face가 호스팅하는 실시간 음성 서비스이며, 기본 설정에는 Hugging Face 계정과 이미 로그인한 코딩 도구가 필요합니다. 저장소는 코딩 작업 공간과 로컬 사용자 도구의 실행을 구분하며, 사용자 도구에는 별도 샌드박스가 없다고 명시합니다. 따라서 소스가 Apache 2.0으로 공개됐다는 사실과, 대화가 기기 안에서만 처리되거나 모든 작업이 격리된다는 주장은 다릅니다.

- [Hugging Face voice-agent 공식 저장소](https://github.com/huggingface/voice-agent)
- [공개 발표](https://x.com/lvwerra/status/2130330279835206053)
