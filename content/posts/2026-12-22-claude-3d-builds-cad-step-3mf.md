---
title: "Claude 3D Builds 베타: 3D 모델을 바로 수정하고 STL·3MF·STEP으로 내보내기"
date: "2026-12-22 05:24:00 +0900"
slug: "2026-12-22-claude-3d-builds-cad-step-3mf"
tags: ["AI","Claude","CAD","3D 프린팅"]
summary: "3D Builds의 CAD 파일 호환 범위와 Unity 시연의 차이를 정리했다."
---

Anthropic이 [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds)를 Pro·Max·Ultra용 베타로 공개했다. 대화에서 치수나 스케치, 기존 CAD 파일을 주고 물건의 형태를 만든 뒤, 디자인에 직접 의견을 달거나 대화로 치수를 바꿀 수 있다. Unity가 공개한 [몬트리올 사무실 데모](https://x.com/unitygames/status/2135103153339056189)는 Opus 5.6을 Unity에서 시험한 별도 사례다. 3D Builds 자체가 Unity 씬을 내보낸다는 뜻은 아니다.

## 제작 도구로 이어지지만 편집 내용이 전부 전달되지는 않는다

[공식 도움말](https://support.claude.com/en/articles/19151300)에 따르면 STL·3MF·STEP을 내보낼 수 있다. STEP으로 내보내도 원래 설계의 피처 히스토리는 따라가지 않는다. 스캔이나 조각 모델 같은 메시도 STEP으로 변환해 내보낼 수 없다고 안내한다. 기존 CAD 프로젝트로 가져가서 작업한다면 외형만 넘기면 되는지, 만들어진 설계의 수정 이력과 제약까지 필요한지부터 구분하는 편이 좋다.

처음 검토할 예제로는 책상 위 케이블 클립처럼 치수와 맞물림을 쉽게 확인할 수 있는 부품이 적합하다. 화면에 맞아 보여도 출력 전에는 내보낸 파일을 슬라이서나 CAD에서 열어 단위와 크기를 확인해야 한다. 설계 한 건이 일반 대화보다 사용량을 더 소비하며, 이번 확인은 공식 베타 안내와 문서에 한정했다.
