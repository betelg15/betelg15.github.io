---
title: "Plugged In, 학습 가중치 없이 ROS 2에서 케이블 삽입을 푸는 정책을 공개했다"
date: 2026-12-11T14:40:00+09:00
draft: false
tags: ["로봇", "ROS 2", "시뮬레이션"]
summary: "Intrinsic 예선 시뮬레이터에서 손목 카메라와 힘 센서로 케이블 삽입을 실행하는 규칙 기반 비교 기준이다."
---

로봇 개발자 Yadunund는 12월 11일 Intrinsic AI for Industry Challenge용 Plugged In의 예선 실행 화면과 소스 코드를 공개했다. NumPy와 OpenCV로 만든 규칙 기반 정책으로, 학습 가중치는 사용하지 않는다. UR5e의 손목 RGB 카메라 세 대, 도구 끝의 위치·자세, 손목 힘·토크를 사용해 SFP와 SC 커넥터를 해당 포트에 삽입한다. 실행은 대회 도구의 ROS 2 Kilted 정책 인터페이스와 Gazebo 시뮬레이션을 전제로 한다.

작성자는 `eval_config`에서 최고 294.1/300을 기록했다고 보고했다. 공개 영상은 SFP 두 건과 SC 한 건을 보여준다. 이 점수는 작성자가 공개한 해당 설정의 결과로 전체 예선 최종 순위나 실제 로봇 성공률을 뜻하지 않는다. 소스는 Apache-2.0이다.

같은 환경의 학습 정책을 비교할 때, 이처럼 카메라 기반 접근과 접촉 피드백을 쓰는 규칙 기반 기준선을 두면 어떤 상황에서 학습이 실제로 도움 되는지 구분하기 쉽다. 실제 장비에서 센서 보정과 오차 허용 범위, 삽입 성공률이 어떻게 달라지는지는 공개 자료에서 확인하지 않았다.

출처: [Plugged In 소스와 실행 결과](https://github.com/Yadunund/plugged-in) · [Intrinsic 공식 대회 툴킷](https://github.com/intrinsic-dev/aic)
