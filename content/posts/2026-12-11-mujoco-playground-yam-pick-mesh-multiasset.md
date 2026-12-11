---
title: "MuJoCo Playground, 110가지 물체를 바꿔 가며 집는 YAM 학습 예제를 공개했다"
date: 2026-12-11T14:50:00+09:00
draft: false
tags: ["로봇", "MuJoCo", "강화학습"]
summary: "병렬 시뮬레이션 환경마다 메시·질감·관성을 바꾸고, 장면 재컴파일 없이 물체를 다시 뽑는다."
---

Google DeepMind의 MuJoCo Playground 저장소에 12월 10일 `YamPickMeshVision` 예제 코드가 반영됐다. I2RT YAM 로봇팔이 32×32 손목 카메라로 장면을 보고, Aloha Sim에서 가져온 YCB·GSO 스캔 물체 110종을 집어 들어 올리는 환경이다. `MultiAssetDevice`가 병렬 GPU 월드마다 메시·질감·관성을 다르게 고르고, 리셋 때 장면을 재컴파일하지 않고 다시 샘플링한다.

공식 예제는 RSL-RL의 PPO를 사용해 GPU 월드 4,096개를 병렬 실행한다. 문서의 약 6분 수렴은 RTX PRO 6000 Blackwell과 OptiX 렌더링을 사용한 해당 예제 조건이다. 범용 GPU에서 동일한 시간이나 실물에서의 파지 성공률을 뜻하지 않는다. 프로젝트 코드는 Apache-2.0이며, 가져온 스캔 자산의 재배포 조건은 별도로 확인해야 한다.

개발자에게는 물체 종류를 늘릴 때 배치마다 장면을 다시 만드는 비용을 줄이는 패턴이다. 학습에 쓴 물체 변형과 처음 보는 물체의 결과를 나눠 비교하면, 단순히 더 오래 훈련한 효과와 물체를 다양화한 효과를 구분하기 쉽다.

출처: [예제·훈련 조건](https://github.com/google-deepmind/mujoco_playground/tree/main/mujoco_playground/tasks/manipulation/pick_mesh/yam) · [예제 반영 커밋](https://github.com/google-deepmind/mujoco_playground/commit/ea7bd254bc2112924f49dadb1a17d067db26180d)
