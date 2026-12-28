---
title: "Pi Roam Projects: 여러 코딩 에이전트의 작업을 프로젝트와 Git worktree로 관리하는 플러그인"
date: "2026-12-29 04:30:00 +0900"
slug: "2026-12-29-pi-roam-projects-parallel-agent-worktrees"
summary: "Pi Roam용 MIT 플러그인 Projects가 병렬 작업 스레드, 개별 Git worktree, 공유 문맥, 리뷰 상태와 사용자 결정을 프로젝트 패널에서 관리한다. 기존 Pi Roam 본체와 별도의 커뮤니티 프로젝트다."
tags: ["AI Agent", "Pi Roam", "Developer Tools", "Open Source", "Git"]
---

## 무엇이 공개됐나

Ben Vinegar가 Pi Roam용 Projects 플러그인을 소개했다. 공개 저장소와 변경 기록을 확인하면 기존 Pi Roam 알파 자체의 출시가 아니라, 그 위에 프로젝트 단위로 에이전트 작업을 배분하고 진행 상황을 정리하는 별도 MIT 프로젝트다. 변경 기록에는 0.7.0까지의 기능과 미출시 변경 사항이 구분되어 있다.

## 작동 구조

- 중앙 오케스트레이터는 사용자와 대화하면서 여러 작업 스레드에 일을 배분한다. 스레드 완료를 기다리는 호출은 플러그인이 거부하도록 설계되어 있다.
- 코드를 수정하는 스레드는 별도 브랜치와 Git worktree를 사용한다. 작업이 끝나거나 폐기되더라도 커밋되지 않은 변경이 있는 worktree는 삭제하지 않는다.
- 프로젝트 패널은 작업 중, 사용자 결정 대기, 검토 준비, 보류 등으로 작업을 구분한다. 공통 지침, 공유 메모, 핀으로 지정한 파일과 산출물을 별도 문맥에 보관할 수 있다.
- 지정한 머신에서 빌드와 테스트를 수행할 수 있다. Boxery VM 사용은 에이전트에 전달하는 지침이며 강제 격리 보장은 아니다.

## 리뷰를 다시 작업으로 연결하기

참조 문서에 따르면 GitHub CLI로 만든 PR은 Pi가 실행되는 동안 2분 간격으로 검사한다. 실패한 체크나 충돌이 발생하면 해당 스레드를 다시 깨우며, 동일 PR의 체크 실패·충돌에 대한 재실행은 최대 5회로 제한된다. 사용자 결정이 필요한 질문은 프로젝트 패널에서 따로 볼 수 있다. 이는 자동으로 코드를 병합한다는 뜻이 아니다.

## 개발자 관점

여러 에이전트가 동시에 다른 기능을 개발할 때 공유 문맥과 코드 변경의 격리를 함께 관리한다는 점이 핵심이다. 예를 들어 API, 화면, 테스트를 각각 독립 작업으로 나누고 최종 통합 검토는 사람이 맡는 방식에 활용할 수 있다. 작업 분해가 부정확하면 의존성이나 설계 충돌은 여전히 생긴다.

## 확인된 조건과 한계

Pi Roam 1.12 이상과 Git이 필요하고 PR 기능에는 GitHub CLI가 필요하다. 에이전트는 중앙 Pi 프로세스에 남아 있으므로 해당 호스트가 계속 실행되어야 한다. 스레드는 세션의 워커와 예산을 공유한다. README의 화면은 실제 플러그인에 가상 프로젝트와 스크립트로 만든 예시이며, 독립적인 생산성 벤치마크나 실서비스 성능 검증으로 볼 수 없다. 이번 확인은 공개 문서 기반이며 설치하거나 실행하지 않았다.

## 출처

- [Projects 공개 저장소](https://github.com/benvinegar/pi-roam-projects)
- [변경 기록](https://github.com/benvinegar/pi-roam-projects/blob/main/CHANGELOG.md)
- [동작 및 한계 문서](https://github.com/benvinegar/pi-roam-projects/blob/main/docs/reference.md)
- [Pi Roam 본체 문서](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/pi-roam.md)
