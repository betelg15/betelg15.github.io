---
title: "Grok Build CLI, 터미널에서 Mac·Windows·Linux 클라우드 작업 시작"
date: "2026-12-22 07:54:00 +0900"
slug: "2026-12-22-grok-build-cli-cloud-agents-projects-vm"
tags: ["Grok Build", "CLI", "클라우드 에이전트", "개발 환경"]
summary: "기존 운영체제별 클라우드 에이전트와 Projects를 CLI에서 시작하는 방식 및 요금제·환경 제한을 정리한다."
---

Grok Build가 [공식 X 계정](https://x.com/build/status/2135142326679019936)을 통해 CLI에서 macOS·Windows·Linux 가상 머신으로 코딩 작업을 넘길 수 있다고 발표했다. 프롬프트 앞에 앰퍼샌드(&)를 붙이면 원격 실행을 요청하고, /project로는 여러 작업을 조정하는 Projects를 띄울 수 있다. Mac과 Windows VM이 이번에 처음 나온 것이 아니라, 기존 클라우드 실행과 프로젝트를 터미널에서도 시작할 수 있게 된 점이 새롭다.

## 로컬 터미널과 원격 개발 환경의 차이

터미널을 닫아도 원격 작업은 이어지지만, 로컬 컴퓨터의 작업 환경을 그대로 옮기는 것은 아니다. [클라우드 에이전트 문서](https://docs.grok.com/build/agents-window/cloud-agent)에 따르면 작업은 격리된 VM에서 실행하며, 그 환경에 연결된 저장소와 설치된 도구를 사용한다. 따라서 로컬의 커밋하지 않은 파일이나 설치된 앱을 원격에서 당연히 볼 수 있다고 가정하면 안 된다. [Projects 문서](https://docs.grok.com/build/agents-window/agent/projects)에 따르면 조정 에이전트가 계획을 세우고 필요한 작업을 나눠 결과를 모은다. 코드 변경을 실제 반영하기 전에는 각 결과와 테스트를 사람이 검토할 수 있다.

## 모든 플랜과 조직에서 되는 것은 아니다

Projects는 Cloud Agents가 포함된 요금제에서 제공된다. Free와 Plus에서는 제공되지 않으며, Enterprise는 해당 기능에 참여하도록 설정해야 한다. [macOS 문서](https://docs.grok.com/build/agents-window/cloud-agent/macos)와 [Windows 문서](https://docs.grok.com/build/agents-window/cloud-agent/windows)는 각각 베타로 표시한다. 특히 Mac 환경은 고객 관리 키를 사용하는 팀 등 일부 조직 설정에서 지원되지 않는다. 첫 시험은 비민감한 저장소에서 짧은 빌드와 테스트를 맡겨, 환경 구성이 재현되고 결과가 검토 가능한 형태로 돌아오는지 확인하는 것이 좋다.
