---
title: "terminal-markdown-render 0.2.0, 터미널의 Markdown 미리보기에 Neovim 양방향 스크롤을 추가했다"
date: 2026-12-11T14:30:00+09:00
draft: false
tags: ["개발도구", "Markdown", "WebGPU"]
summary: "백그라운드 Chromium이 렌더링한 HTML을 Kitty 그래픽으로 표시하며 Neovim과 스크롤을 동기화한다."
---

개발자 neg4n이 12월 10일 Markdown 미리보기 도구의 v0.2.0을 공개했다. 이번 버전의 변경은 저장소에 포함된 Neovim 플러그인을 통한 양방향 스크롤 동기화다. 로컬 Markdown을 HTML과 CSS로 바꾸고, `@zenbu-labs/pixel`로 화면 밖 Chromium에서 렌더링한 결과를 Kitty 그래픽 프로토콜로 터미널에 표시한다. 저장된 파일의 변경을 감지해 다시 그리며, 최상위 HTML 블록과 원본 줄의 대응을 이용해 스크롤 위치를 맞춘다.

AI 코딩 도구가 만든 계획이나 README를 Neovim에서 편집하면서 같은 터미널의 다른 창에서 결과를 확인하는 식으로 쓸 수 있다. 구문 강조는 gpu-lexer가 WebGPU에서 실행한다. WebGPU가 없어도 문서는 보이지만 코드에 색이 붙지 않는다. 실제 미리보기에는 Kitty 그래픽을 지원하는 터미널이 필요하며 README는 Rex·Ghostty·Kitty·WezTerm을 예로 든다. 모든 터미널의 분할 창 동작이나 특정 GPU의 처리량을 보장하진 않는다. 프로젝트 라이선스는 MIT다.

출처: [v0.2.0 릴리스](https://github.com/neg4n/terminal-markdown-render/releases/tag/v0.2.0) · [프로젝트 README](https://github.com/neg4n/terminal-markdown-render) · [gpu-lexer](https://github.com/vercel-labs/gpu-lexer)
