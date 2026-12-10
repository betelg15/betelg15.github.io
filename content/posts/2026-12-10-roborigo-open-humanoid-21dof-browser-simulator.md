---
title: "Roborigo 공개 자료: 21자유도 휴머노이드의 강화학습을 브라우저에서 살펴보기"
date: 2026-12-10T18:32:36+09:00
slug: "roborigo-open-humanoid-21dof-browser-simulator"
tags: ["로봇","강화학습","MuJoCo"]
summary: "Roborigo가 로봇 모델·훈련 코드·브라우저 시뮬레이터를 공개했다. 실제 기체에 올리는 배포 저장소는 비공개다."
draft: false
---

Roborigo 팀이 21자유도 휴머노이드의 설계 자료와 강화학습 코드를 공개했다. 팀은 DDC 2026 해커톤 수상 소식과 함께 브라우저 시뮬레이터도 소개했다. 부품을 조립하지 않고 로봇 모델과 제어 정책의 움직임을 먼저 살펴볼 수 있다는 점이 유용하다.

## 어떤 자료가 열려 있나

프로젝트 목록에는 로봇의 관절 구조와 한계를 기록한 URDF·MJCF 모델, FDM 출력용 구조 자료, 사람의 동작을 로봇 관절 궤적으로 바꾸는 코드가 있다. 학습 환경은 mjlab 계열과 Isaac Lab 계열이 별도 저장소에 있다. 웹 시뮬레이터는 MuJoCo WASM으로 물리를 계산하고 ONNX Runtime Web으로 정책을 실행한다.

## 시뮬레이터와 실기 배포는 다르다

프로젝트 인덱스에는 Apache 2.0이 표시되지만, 사용할 부품·코드·모델의 조건은 각 저장소에서 확인해야 한다. 특히 실제 RDK X5 기체에서 정책을 실행하는 배포 저장소는 공개 목록에서 비공개로 표시된다. 따라서 브라우저에서 움직이는 것을 확인하는 것과 실기에서 같은 동작을 재현하는 것은 별개다. 처음에는 시뮬레이터에서 관절 구조와 정책 동작을 비교해 보는 편이 좋다.

출처: [공식 프로젝트 인덱스](https://github.com/ZerothRobot/roborigo) · [팀의 브라우저 시뮬레이터](https://huggingface.co/spaces/ZerothRobot/ZerothRobot-simulator) · [프로젝트 발표](https://x.com/Lain_Ego0/status/2130945555262251480)
