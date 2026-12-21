---
title: "ComfyUI MeRiTA: 캐릭터는 한 번 만들고 영상에서 동작만 다시 추출한다"
date: 2026-12-21 21:50:00 +0900
slug: "2026-12-21-comfyui-merita-character-motion-glb"
tags: ["ComfyUI", "3D", "애니메이션"]
summary: "MeRiTA는 캐릭터 생성과 영상 동작 적용을 분리해, 같은 캐릭터를 여러 모션에 재사용하는 ComfyUI 작업 흐름이다."
---

Burgstall Labs가 캐릭터 시트와 단일 카메라의 움직임 영상을 텍스처·뼈대·애니메이션이 들어 있는 GLB로 바꾸는 ComfyUI 노드 모음 [MeRiTA](https://github.com/Burgstall-labs/ComfyUI-MeRiTA)를 공개했다. 새 범용 모델이 아니라, 여러 모델의 출력이 서로 다른 크기와 자세를 쓰는 문제를 조정하는 13개 노드의 조합이다.

## 캐릭터와 동작을 별도로 관리한다

Generate는 앞·오른쪽·뒤·왼쪽 전신이 담긴 캐릭터 시트를 재사용 가능한 폴더로 저장한다. Animate는 이 폴더와 전신·발이 보이는 한 사람의 영상으로 애니메이션이 포함된 GLB를 만든다. 두 단계를 함께 실행하는 Full도 있지만, 같은 캐릭터에 다른 동작을 입힐 때는 메시와 텍스처를 다시 생성할 필요가 없다. 영상 프리뷰가 아니라 엔진이나 뷰어에서 별도로 열어볼 수 있는 3D 파일이 출력된다.

## 하드웨어와 라이선스는 단계별로 확인해야 한다

27GB와 12GB는 제작진의 서로 다른 단계별 측정치다. 제작진이 테스트한 환경은 Linux와 RTX 5090 32GB다. Generate와 Full은 최대 VRAM 27GB와 시스템 메모리 약 50GB, Animate는 VRAM 12GB와 시스템 메모리 17GB를 사용했다. Animate 수치만으로 16GB GPU에서 전체 작업이 된다고 볼 수 없다. Generate와 Full에는 OpenGL 3.3을 지원하는 데스크톱 세션도 필요하다.

얼굴 애니메이션과 옷감 시뮬레이션은 지원하지 않는다. 저장소 코드의 AGPL-3.0과 별도로, 제작진은 텍스처 단계의 FLUX.2 Klein base 9B에 비상업 조건이 있다고 명시한다. 유료 게임에 넣으려면 결과를 만들기 전 사용 모델별 조건부터 확인하는 게 좋다.

출처: [프로젝트 README와 제한 사항](https://github.com/Burgstall-labs/ComfyUI-MeRiTA#known-limits) · [제작진 공개 글](https://www.reddit.com/r/comfyui/comments/1ypk5n1/automatic_meshrigtexturizeautomate_pipeline_for/)
