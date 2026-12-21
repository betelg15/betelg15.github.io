---
title: "DomoAI의 Seedance 2.6: 참조 영상 편집은 출력 길이만으로 과금되지 않는다"
date: 2026-12-21 22:55:00 +0900
slug: "2026-12-21-domoai-seedance-26-reference-video-billing"
tags: ["영상 생성", "Seedance", "DomoAI"]
summary: "DomoAI의 Seedance 2.6 통합에서 영상 참조 유무에 따른 크레딧 차이와 Flash 공개 상태를 구분한다."
---

DomoAI가 [공식 계정](https://x.com/DomoAI_/status/2134984623545614729)에서 ByteDance의 Seedance 2.6과 2.6 Flash를 자사 서비스에 추가했다고 알렸다. [DomoAI 안내](https://www.domoai.app/blog/seedance-2-6-whats-new)에 따르면 일반 2.6은 Omni Reference, InkoAI Agent와 MCP·CLI 경로를 지원한다. 4~30초 영상, 최대 4K, 참조 파일 최대 50개라는 사양은 일반 2.6 기준이다. Flash는 최대 1080p와 참조 20개다. 배포 공지와 달리 공개 가이드에는 Flash가 순차 제공 예정으로 남아 있어, 모든 계정에서 선택 가능하다고 확인되지는 않았다.

## 초당 단가가 낮아도 총액은 다를 수 있다

일반 2.6의 DomoAI 1080p 안내 단가는 영상 참조가 없을 때 출력 초당 87크레딧, 영상 참조를 쓰면 초당 52크레딧이다. 참조 영상이 있으면 입력 길이와 출력 길이를 합산한다. 이 단가로 계산하면 10초 입력을 10초 출력으로 편집하면 1,040크레딧이고, 영상 입력 없이 10초를 새로 만들면 870크레딧이다. 참조 영상을 쓰면 늘 더 싸다고 볼 수 없는 이유다. 이는 DomoAI 안내 단가를 적용한 계산으로 다른 제공업체에는 적용되지 않으며, 실제 생성 전 화면의 견적이 우선이다.

또한 DomoAI 가이드상 2.6은 별도 Frames to Video 메뉴에 올라 있지 않다. 첫 프레임과 끝 프레임을 모두 고정해야 하는 작업이라면 2.5도 함께 비교하는 편이 낫다.
