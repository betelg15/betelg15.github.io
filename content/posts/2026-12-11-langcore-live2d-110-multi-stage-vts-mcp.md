---
title: "LangCore Live2D Studio 1.1.0, 최대 4인 무대와 VTube Studio용 PSD 추가"
date: 2026-12-11T21:40:00+09:00
tags: ["Live2D","MCP","WebGL2"]
summary: "여러 캐릭터를 한 화면에 배치하고, 로컬 에이전트가 캐릭터를 움직이며, 레이어를 PSD로 내보낼 수 있습니다."
draft: false
---

LangCore Live2D Studio가 12월 11일 v1.1.0을 공개했습니다. Nano Banana 3로 준비한 47개 파츠를 자체 WebGL2 엔진에서 움직이는 예제를 기반으로, 이번 버전은 여러 캐릭터를 한 화면에서 제어하고 결과를 다른 작업 도구로 넘기는 기능을 추가했습니다.

## 새로 들어간 기능

- **최대 4인 무대:** 캐릭터별 제어나 공통 제어를 선택할 수 있습니다. 앞뒤 순서, 좌우 반전, 합성 스냅샷도 지원합니다.
- **로컬 에이전트 제어:** Studio·OBS·데스크톱 펫에서 로컬 HTTP/WebSocket 또는 stdio JSON-RPC MCP로 캐릭터를 제어할 수 있습니다. 렌더링과 캐릭터 제어를 분리해, 같은 캐릭터에 사람의 입력과 에이전트의 동작을 연결할 수 있습니다.
- **VTube Studio용 내보내기:** 브라우저에서 레이어 PSD와 ZIP을 만듭니다. 기존 Cubism 리깅이 그대로 변환되거나, PSD만으로 완성된 추적 모델이 된다는 뜻은 아닙니다.

47개는 저장소 예제의 파츠 수입니다. 임의의 캐릭터 그림이 항상 그 수로 깨끗하게 분리된다고 볼 근거는 없습니다. 저장소는 코드에 AGPL-3.0, 제공 그림에 별도의 CC BY-NC-ND 4.0을 명시합니다. 특히 서비스로 열거나 상업용 방송에 예제 그림을 넣을 계획이라면 코드와 그림 조건을 따로 확인해야 합니다.

출처: [v1.1.0 릴리스](https://github.com/Misakago/langcore-live2d-studio/releases/tag/v1.1.0) · [버전 고정 저장소 및 라이선스](https://github.com/Misakago/langcore-live2d-studio/tree/v1.1.0)
