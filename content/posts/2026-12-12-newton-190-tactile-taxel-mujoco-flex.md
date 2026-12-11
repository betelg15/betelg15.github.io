---
title: "Newton 1.9, 로봇 손의 촉각과 변형체를 시뮬레이션한다"
date: 2026-12-12T03:50:00+09:00
tags: ["로보틱스","Newton","MuJoCo"]
summary: "실험적 SensorTactile이 촉각 셀의 변형을 읽고 MuJoCo 4.1에서는 강체와 변형체를 함께 다룬다."
draft: false
---

로봇 물리 엔진 Newton 1.9.0이 12월 10일 공개됐다. 실험적 SensorTactile은 변형 가능한 접촉 표면에서 촉각 셀별 피부 변형의 지도를 읽는다. 릴리스 예제는 손가락으로 핀을 삽입할 때 나타나는 촉각을 보여 준다. 이는 실제 센서 신호를 모든 상황에서 재현했다는 뜻은 아니다. 실물에 정책을 올리려면 센서 응답과 접촉 물성 차이를 따로 검증해야 한다.

## 기존 프로젝트의 변경점

SolverMuJoCo가 MuJoCo 4.1과 연동해 스프링·삼각형·사면체 변형체를 강체 옆에서 함께 계산한다. ViewerGL은 시뮬레이션을 실행하면서 상태와 접촉을 살피는 도킹형 작업 공간을 기본값으로 바꿨다. 기존 화면은 legacy_gui로 유지할 수 있고 헤드리스 렌더링은 영향을 받지 않는다.

업그레이드할 때는 접촉 힘을 읽는 코드도 확인해야 한다. 기존 Contacts.force 필드가 빠졌으므로 필요한 값을 솔버의 Observables로 요청하는 경로로 옮겨야 한다. OptiX 센서 렌더링은 별도의 실험 기능으로, 공식 추가 패키지는 Linux·Windows의 Python 3.12를 대상으로 한다. 이 조건과 촉각 센서 지원을 혼동하면 안 된다.

- [Newton v1.9.0 공식 릴리스·이전 가이드](https://github.com/newton-physics/newton/releases/tag/v1.9.0)
