---
title: "Meta Surround: 사진에서 경로를 따르는 360도 영상 생성"
date: 2026-12-12T02:20:00+09:00
tags: ["Meta","360 Video","3D"]
summary: "360도 점군 렌더를 조건으로 사용하며 1440p 연구 체크포인트의 메모리 요구량이 크다."
draft: false
---

Meta 연구팀이 **Surround** 코드와 가중치를 공개했다. 한 장 이상 사진에서 추정한 3D 점군을 원하는 카메라 경로를 따라 파노라마로 렌더링하고, 이를 확산 모델의 조건으로 써서 360도 영상을 생성한다. 원본 사진은 외형을 맞추는 별도 입력으로 사용한다.

2880×1440 영상 생성과 1920×960 스트리밍은 다른 설정이다. 연구팀은 증류 모델로 B200 한 장에서 1920×960 출력을 초당 6.8프레임으로 측정했다. 저장소는 1440p 체크포인트의 81프레임 예제에 약 96GB GPU 메모리가 필요하다고 안내한다.

입력에 없는 영역은 생성 결과이지 실측 복원이 아니다. 프로젝트 대부분에 FAIR Noncommercial Research License가 적용되며, 일부 프레임워크 구성 요소의 조건은 별도다.

- [Surround 프로젝트](https://facebookresearch.github.io/surround/)
- [코드, 체크포인트 및 라이선스](https://github.com/facebookresearch/surround)
