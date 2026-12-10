---
title: "GitHub Desktop 4.0: 선택한 변경을 Copilot으로 커밋 분리"
slug: "github-desktop-4-copilot-split-commits-account-authorship"
date: 2026-12-11T05:00:00+09:00
draft: false
tags: ["GitHub Desktop","Copilot","Git"]
summary: "커밋 단위 제안과 계정별 작성자 정보를 구분하고 적용 전 확인할 점을 정리합니다."
---

[GitHub Desktop 4.0 공식 변경사항](https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga/)의 두 가지 변경은 커밋 분리와 계정별 작성자 설정입니다. 이전에는 Copilot으로 단일 커밋의 메시지를 작성하는 데 그쳤지만, 이제는 사용자가 선택한 변경을 여러 커밋으로 나누고 각 메시지를 생성할 수 있습니다.

## 어떤 변경을 포함할지는 사용자가 고릅니다

기능 추가와 리팩터링이 한 파일에 섞여 있다면 변경을 고른 뒤 Copilot에 묶음을 맡길 수 있습니다. 제안을 채택하더라도 각 커밋이 그 시점에 빌드되는지, 테스트만 다음 커밋으로 빠지지 않았는지 검토하는 것이 좋습니다. 이 기능은 모든 Copilot 요금제에서 쓸 수 있지만 Copilot 접근 권한이 필요합니다.

## 로그인과 커밋에 찍히는 이메일은 별개입니다

저장소에 연결된 계정에 맞춰 커밋 이름과 이메일을 관리할 수 있습니다. 터미널이나 다른 편집기에도 같은 작성자 기본값을 쓰는 기능은 선택 사항이며 기본으로 꺼져 있습니다. 개인·회사 계정을 함께 쓴다면 테스트 커밋에서 작성자 정보가 기대와 일치하는지 확인한 후 사용하는 편이 좋습니다.
