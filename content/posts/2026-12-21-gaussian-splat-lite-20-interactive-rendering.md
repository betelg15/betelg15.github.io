---
title: "Gaussian Splat Lite 2.0 공개: 움직이는 3D 스플랫도 화면에서 선택한다"
date: 2026-12-21 19:53:00 +0900
slug: "2026-12-21-gaussian-splat-lite-20-interactive-rendering"
tags: ["3DGS", "Three.js", "WebGPU"]
summary: "개발 중이던 데모와 정식 2.0 공개를 구분하고, 셰이더로 변형한 스플랫을 선택하는 기능이 실제 웹 3D 작업에 갖는 의미를 정리했다."
---

William Liu가 12월 21일 [Gaussian Splat Lite 2.0 공개를 발표](https://x.com/lyzzz97/status/2134907850631921868)했다. [12월 초 Bubble Portals 글](/posts/gaussian-splat-lite-bubble-portals/index.html)은 개발 중인 시연을 다뤘다. 이번에는 [저장소](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)와 [사용 문서](https://gaussian-splat-lite.vercel.app/docs/)가 제공되는 2.0 릴리스다.

### 움직이는 장면에서 보이는 곳을 선택한다

가우시안 스플랫은 위치·방향·크기·색 등을 갖는 작은 타원형 요소로 3D 장면을 표현한다. 새 버전은 셰이더에서 각 스플랫의 위치와 색 등을 바꾸고, GPU에서 **바뀐 위치**를 기준으로 표시 순서를 계산하거나 화면에서 선택할 수 있다. 불러온 스캔을 보여주는 것에서, 움직이거나 반응하는 장면을 만드는 쪽으로 활용 폭이 넓어졌다. JavaScript에서 절차적으로 스플랫을 만들어 쓰는 예제도 포함됐다.

### 무엇이 달라지지 않았나

**렌더러가 좋아진 것이지 3D 생성 모델이 나온 것은 아니다.** 사진에서 장면을 복원하는 처리나 게임 캐릭터에 사용할 메시·UV·리깅을 제공하는 기능과는 다르다. WebGPU와 WebGL2를 지원하지만 각 방식의 GPU 정렬 경로가 다르므로 같은 속도라고 볼 수 없다. 제일 먼저 볼 것은 실제 대상 기기에서 장면을 움직이면서 선택 위치가 어긋나지 않는지, 스플랫 수가 늘어날 때 화면 끊김이 얼마나 생기는지다.
