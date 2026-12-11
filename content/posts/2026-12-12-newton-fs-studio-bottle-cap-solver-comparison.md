---
title: "병뚜껑을 두 바퀴 돌리면 6 mm: FS Studio가 비교한 Newton 물리 솔버 4종"
date: 2026-12-12T04:52:00+09:00
tags: ["로보틱스", "시뮬레이션", "Newton"]
summary: "FS Studio 팀이 Omniverse에서 Steel·Kamino·MuJoCo·XPBD를 비교했다. 나사산의 이론 이동량을 기준으로 삼은 단일 접촉 과제다."
draft: false
---

FS Studio의 Jonathan Stephens가 Newton 물리 솔버 네 가지로 병뚜껑 나사산을 돌리는 비교 실험을 공개했다. 같은 과제에 Steel, Kamino, MuJoCo, XPBD를 적용했으며, 발표에 따르면 실험은 NVIDIA Omniverse에서 수행됐다. 새 Newton 릴리스가 아니라 팀이 공유한 시뮬레이션 사례다.

## 기준은 어떻게 잡았나

실험은 뚜껑을 720도, 즉 두 바퀴 돌린다. 나사산에서 한 바퀴당 축 방향 이동이 3 mm라면 이상적인 이동량은 **6 mm**다. 팀은 이 사례에서 Steel과 Kamino의 결과가 좋았다고 설명했다. 6 mm는 설계상 기준값이지 두 솔버에서 실측한 값이 아니다.

## 개발자가 가져갈 점

로봇의 나사산 조립을 평가할 때는 영상이 자연스러워 보이는지보다, 각도 변화에 맞춰 축 방향으로 얼마나 움직였는지 기준을 잡는 편이 유용하다. 별도 과제로 비교하려면 형상, 마찰, 타임스텝, 반복 횟수를 고정한 뒤 이동 오차와 계산 시간을 함께 보는 게 좋다. Newton 문서에서도 솔버마다 접촉·마찰 설정의 지원 범위가 다르다고 설명한다.

공개 글에서는 재현용 씬과 전체 수치표, 실제 로봇 대조 결과를 확인하지 못했다. 따라서 이 데모를 복잡한 조립 작업 전체나 실제 장비에서의 솔버 순위로 읽을 수는 없다.

- [실험팀 발표](https://x.com/jonstephens85/status/2131468790630396223)
- [Newton 공식 솔버 문서](https://newton-physics.github.io/newton/stable/solvers/index.html)
