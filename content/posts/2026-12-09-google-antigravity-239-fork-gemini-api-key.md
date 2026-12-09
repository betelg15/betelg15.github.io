---
title: "Google Antigravity 2.39: 로컬 대화 분기와 개인 Gemini API 키"
date: 2026-12-09T14:02:51+09:00
slug: google-antigravity-239-fork-gemini-api-key
tags: ["Google","Antigravity","Gemini"]
draft: false
---

[Google Antigravity App 2.39.0 릴리스](https://antigravity.google/docs/changelog/)에서 로컬 대화를 현재 폴더나 새 Git 워크트리에서 분기할 수 있게 됐습니다. 같은 대화 지점에서 두 가지 구현을 시도할 때 원본 대화를 보존하고 결과를 비교하는 용도입니다. 새 워크트리는 Git 저장소에서 선택할 수 있습니다.

[분기 문서](https://antigravity.google/docs/fork/)에 따르면 새 워크트리는 현재 커밋을 바탕으로 만들고, 커밋하지 않은 변경도 복사하려고 시도합니다. 복사가 실패하면 경고와 함께 커밋 상태만으로 생성될 수 있습니다. 작업 중인 변경이 새 워크트리에도 있다고 가정하기보다, 분기 직후 상태를 확인하는 편이 좋습니다.

## 개인 API 키는 구독 한도와 별도

[모델 설정 문서](https://antigravity.google/docs/models/)에는 개인 Google 계정 사용자가 Gemini API 키로 로컬 대화를 Gemini Developer API에 직접 보낼 수 있다고 안내합니다. 이때 요청은 Antigravity 구독 한도가 아닌 Gemini Developer API 계정에 청구됩니다. 설정 문서는 2.38.0 이상으로, 이번 릴리스 노트는 2.39.0에서 기능이 활성화됐다고 표기합니다. 배포는 순차적이며 기업 계정이나 원격 대화에도 같은 방식이 적용된다고 볼 수 없습니다.
