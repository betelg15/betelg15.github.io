---
title: "Google Drive의 AI 생성 HTML을 비공개 Sites 초안으로 옮기기"
slug: google-drive-html-preview-private-sites-draft
date: 2026-12-11T08:20:00+09:00
draft: false
tags: ["Google Workspace","Gemini","HTML"]
summary: "Drive 안의 단일 파일 미리보기와 Sites 비공개 초안 생성을 구분했다."
---

Google이 12월 10일 [Workspace 공식 공지](https://workspaceupdates.googleblog.com/2026/12/)에서 Drive에 저장한 HTML을 Google Sites의 새 비공개 초안으로 여는 기능을 안내했다. Gemini 등으로 만든 대시보드나 프로토타입을 팀과 공유하려는 경우, HTML을 다운로드해 별도로 올리는 단계를 줄일 수 있다.

## 미리보기와 초안은 다른 동작

[Drive 미리보기](https://workspaceupdates.googleblog.com/2026/12/preview-html-files-natively-in-google-drive.html)는 웹에서 HTML을 격리된 환경에 렌더링한다. 스크립트·이미지·스타일은 단일 HTML 안에 포함해야 하며, 상대 경로 파일과 외부 리소스는 **Drive 미리보기**에서 불러오지 않는다. 반면 Edit with Google Sites를 선택하면 새 비공개 초안이 생성되며 Drive의 원본 파일은 바뀌지 않는다. 초안 생성은 공개 발행과도 별개다.

Sites가 활성화돼 있고 사이트 작성·편집 권한이 있어야 한다. 공식 공지는 12월 10일부터 최대 15일에 걸친 순차 노출을 안내했다. 팀에서 시험할 때는 샘플 데이터만 넣은 단일 HTML을 쓰고, 초안과 발행본 각각의 공유 범위를 확인하는 편이 좋다. 이 기능이 백엔드나 데이터베이스를 호스팅한다는 뜻은 아니다.
