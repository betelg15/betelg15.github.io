---
title: "Seed-World 1.0 프리뷰: 조작에 반응하는 영상, 게임 엔진과는 다르다"
date: 2026-12-21 18:53:00 +0900
slug: "2026-12-21-seed-world-10-preview-interactive-video"
tags: ["월드 모델", "AI 영상", "ByteDance"]
summary: "Dreamina와 Volcano Engine의 공식 문서로 Seed-World 1.0 프리뷰의 인터랙션 방식과 실시간 API의 범위를 확인했다."
---

ByteDance의 **Seed-World 1.0 Preview**는 이미 정해진 영상을 재생하는 대신, 사용자가 카메라를 움직이거나 장면 안에서 조작하면 그 입력에 맞춰 다음 화면을 생성하는 월드 모델이다. [Dreamina 프리뷰 소개](https://dreamina.capcut.com/ai-model/seedworld)와 [Volcano Engine 개발자 문서](https://docs.volcengine.com/docs/ark/seed-world-1-0?lang=zh)가 공개돼 있다. 소개 페이지가 있다는 것과 모든 계정에서 같은 기능이나 API를 쓸 수 있다는 것은 별개다.

### 실시간 생성의 한계는 어디인가

개발자 문서는 키보드·마우스, 자연어 명령, 드래그로 지정하는 움직임 경로를 지원한다고 설명한다. **API의 실시간 세션은 한 번에 최대 60초다.** 세션이 끝난 뒤 녹화본은 최대 60초, 720p, 16:9, 24fps MP4로 명시돼 있다. Dreamina가 제품 소개에서 언급하는 최대 3분 영상은 이 API의 실시간 세션 시간이 아니다. [Volcano Engine 모델 목록](https://docs.volcengine.com/docs/ark/model-list?lang=en)은 API가 초대 테스트 단계라고 명시한다.

### 게임 제작에 어디까지 쓸 수 있나

장면 초안을 영상으로 탐색하거나 같은 공간에서 다른 카메라 움직임을 비교하는 데는 쓸모가 있다. 하지만 화면에 같은 물체가 다시 나타난다고 해서 저장 가능한 게임 오브젝트나 충돌 판정, 결과를 재현할 수 있는 상태가 제공된다는 뜻은 아니다. 제작팀이라면 카메라가 돌아왔을 때 소품이 유지되는지, 같은 입력을 반복했을 때 결과가 달라지는지, 실제 조작에서 화면 반응까지 얼마나 걸리는지를 따로 점검하겠다. 이번 공식 자료에서는 완성형 게임 프로젝트로 내보내는 기능을 확인하지 못했다.
