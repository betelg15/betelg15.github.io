---
title: "ABB OmniCore RobotDriver: 산업용 로봇의 동작 데이터를 외부 개발 도구로 받는다"
date: 2026-12-21 22:47:00 +0900
slug: "2026-12-21-abb-omnicore-robotdriver-060-ros2"
tags: ["산업용 로봇", "ROS 2", "피지컬 AI"]
summary: "ABB가 공개한 OmniCore용 드라이버의 C++·Python·ROS 2 지원과 실제 적용 범위를 짚는다."
---

ABB Robotics가 [12월 15일 OmniCore RobotDriver를 발표](https://www.abb.com/global/en/news/141074/cstmr-abb-robotics-launches-omnicore-robotdriver-expanding-access-for-physical-ai-developers)했고, [제품 페이지](https://www.abb.com/global/en/areas/robotics/products/controllers/omnicore/omnicore-robotdriver)에 12월 18일자 Windows 0.6.0 패키지를 등록했다. ABB는 호환되는 OmniCore 산업용 로봇과 협동로봇에 네이티브 C++·Python 인터페이스와 공식 ROS 2 드라이버를 제공한다고 설명한다. Windows 패키지의 표기가 곧 모든 ROS 2 구성의 운영체제 지원 범위를 뜻하지는 않는다.

## 모델보다 데이터 연결에 의미가 있다

RobotDriver는 학습 모델이 아니라 로봇 컨트롤러와 외부 소프트웨어 사이의 연결 계층이다. ABB에 따르면 외부 소프트웨어가 동작 명령과 로봇 위치 피드백을 실시간으로 주고받을 수 있다. 작업을 기록할 때 명령만 남기면 의도했던 움직임만 알 수 있지만, 실제 위치도 따로 남기면 그 차이를 나중에 검토하거나 학습 데이터를 만들 때 활용할 수 있다.

이 발표는 모든 ABB 로봇이나 기존 컨트롤러에서 바로 작동한다는 뜻이 아니다. 보유 장비의 컨트롤러, RobotWare 버전과 필요 옵션은 공식 기술 문서에서 확인해야 한다. 드라이버가 연결됐다는 이유로 모델의 판단까지 검증되는 것은 아니므로, 실제 장비에 새 모델을 적용할 때는 기존 현장의 안전 검증을 별도로 거쳐야 한다.
