---
title: "Fuser에 Happy Wan 노드 추가: 영상·이미지·오디오를 한 캔버스에서 연결"
slug: "fuser-happy-wan-video-reference-node"
date: 2026-12-11T03:40:00+09:00
draft: false
tags: ["Fuser","Happy Wan","영상 생성"]
summary: "Happy Wan 모델 발표가 아니라 Fuser 통합 소식이다. 출력 45초와 입력 영상 길이 제한을 구분해야 한다."
---

Fuser가 12월 10일 캔버스에 Happy Wan Video 노드를 추가했다고 발표했다. Alibaba의 모델을 fal을 통해 연결하는 통합이다. 텍스트, 시작·끝 프레임, 이미지·영상·오디오 참조를 한 노드에서 조합해 생성하거나 기존 클립을 편집·연장하는 데 쓸 수 있다.

## 45초가 두 번 나온다

공식 문서는 출력 2~45초, 해상도 480p·720p·1080p, 네이티브 음성 옵션을 안내한다. 참조는 이미지 최대 50장, 영상과 오디오는 각각 최대 10개다. 별도로 입력 측 제한도 있다. **참조 영상과 원본 영상의 합계**가 최대 45초다. 참조 영상 10개에 각각 최대 길이를 넣을 수 있다는 의미는 아니다.

캐릭터 외형은 이미지, 동작은 짧은 영상, 음향은 별도 참조로 나눠 한 요소씩 바꿔보면 결과가 왜 달라졌는지 비교하기 쉽다. 길이와 해상도, Standard·Prime 중 무엇을 고르는지까지 기록해 둘 만하다. 최대 길이는 지원 범위이며, 전체에서 일관된 연기·형태가 유지된다는 보증은 아니다.

출처: [Fuser 노드 공식 문서](https://docs.fuser.studio/docs/nodes/video/happy-wan-video) · [Fuser 발표](https://x.com/fuserstudio/status/2131056414332485692)
