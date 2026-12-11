---
title: "Live2D Studio 0.1.2: 캐릭터 무대와 로컬 Ollama를 한 작업대에서"
date: 2026-12-11T23:20:00+09:00
tags: ["Live2D","Ollama","Windows"]
summary: "별도 Live2D 도구의 Windows 릴리스다. 무대 장면·레이어 개선과 별개로 로컬 대화의 속도·이미지 입력은 선택한 모델에 달려 있다."
draft: false
---

[dijia9723의 Live2D Studio 0.1.2](https://github.com/dijia9723/live2d-studio/releases/tag/v0.1.2)는 12월 7일 한국시간에 Windows 실행 파일과 소스를 공개했다. [비교 기록](https://github.com/dijia9723/live2d-studio/compare/v0.1.1...v0.1.2)은 캔버스와 무대 효과 개편, 내장 장면과 레이어 제어를 담고 있다. 비슷한 이름을 가진 다른 Live2D 스튜디오와는 별개다.

[프로젝트 문서](https://github.com/dijia9723/live2d-studio)에 소개된 작업대는 캐릭터 에셋, 미리보기, 대화와 이력을 한 화면에서 다룬다. Ollama가 이미 설치돼 있으면 모델 목록을 읽어 연결할 수 있다. 캐릭터별 메모리는 최대 100개, 각 300자이고, 새 답변에는 최근 갱신된 8개를 참조한다. 전체 메모리를 매번 읽는 구조는 아니다.

앱이 Ollama나 모델을 자동 설치하지 않으며 이미지 입력과 속도는 선택한 모델과 장비에 따라 달라진다. 클라우드 모델도 선택할 수 있으므로 모든 대화가 무조건 오프라인이라고 볼 수 없다. 배포된 프로그램과 캐릭터·모델 자산의 이용 조건은 별도로 확인할 필요가 있다.
