---
title: "GitHub Copilot 클라우드 샌드박스: PR을 기다리지 않고 실행 중인 앱 확인"
date: 2026-12-21 19:13:00 +0900
slug: "2026-12-21-github-copilot-cloud-sandbox-port-forwarding"
tags: ["GitHub Copilot", "코딩 에이전트", "개발 도구"]
summary: "GitHub의 12월 15일 공지와 17일 공식 데모를 바탕으로 터미널·파일 접근·포트 포워딩의 적용 범위를 짚었다."
---

GitHub는 [12월 15일 변경 공지](https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/)에서 Copilot 클라우드 샌드박스에 파일 브라우저와 터미널 접근, 포트 포워딩을 제공한다고 밝혔다. [12월 17일 공식 데모](https://www.youtube.com/watch?v=4CIaCuhVhyc)는 에이전트가 만든 앱을 실행하고 브라우저에서 확인하는 흐름을 보여줬다. 중요한 변화는 노트북을 닫을 수 있다는 것보다 **사용자가 같은 실행 환경에서 결과를 직접 확인할 수 있다**는 점이다.

### 테스트 링크는 누가 열 수 있나

샌드박스에서 웹 서버를 띄우고 포트를 전달하면 개인 브라우저에서 앱에 접속할 수 있다. GitHub는 전달된 주소가 비공개이며 생성한 사용자가 GitHub에 로그인해야 열 수 있다고 설명한다. **미리보기는 배포가 아니다.** QA 팀 전체가 공유하는 검수 주소가 필요하다면, 이 기능과 별도로 팀이 접근할 수 있는 환경을 마련해야 한다.

### 어느 세션에서 쓸 수 있나

[GitHub 사용 문서](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/inspecting-and-testing-copilots-work-in-a-cloud-sandbox)에 따르면 파일, 터미널, 포트 전달은 클라우드 샌드박스 세션용이며 GitHub Actions에서 실행되는 세션에는 해당하지 않는다. 포트 포워딩은 12월에 모든 Copilot 요금제로 순차 배포한다고 공지됐다. 공식 데모의 전용 데스크톱과 브라우저 시연을 모든 계정의 기능 활성화로 해석할 필요는 없다.

화면 수정이라면 에이전트가 실행한 앱에서 문제를 재현하고, 확인한 내용을 PR 검토에 남기는 방식이 유용하다. 운영 환경 권한이나 공용 배포를 추가하지 않고도, 구현 중인 화면이 기대와 맞는지 먼저 확인할 수 있다.
