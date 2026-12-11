---
title: "Seeed CodeCraft Hub: 엣지 앱을 찾고, XIAO 코드는 브라우저에서 먼저 검증"
date: 2026-12-11T16:10:00+09:00
draft: false
tags: ["엣지 AI", "임베디드", "오픈 하드웨어"]
summary: "엣지 앱 공유 서비스와 별도 Velxio 펌웨어 예제 7종을 공개했다. 시뮬레이터는 실제 센서 검증을 대체하지 않는다."
---

Seeed Studio가 오픈 하드웨어용 엣지 앱을 모은 CodeCraft Hub를 안내했다. XIAO ESP32S3 Sense, Wio Terminal 등 지원 보드별 앱을 찾아보고, 하드웨어용 AI 코딩 도구와 공개 흐름으로 이어지는 구조다. 공개 페이지에 검색과 예제가 보이지만, 개별 프로젝트의 소스·배포 방식·라이선스는 각각 확인해야 한다.

같은 날 발표한 별도 Seeed·Velxio 예제 7종은 Arduino 코드를 실제 코어와 라이브러리로 컴파일해 에뮬레이션한다. 조도·거리 같은 입력을 조절하면서 화면이나 상태 전환을 확인할 수 있고, 일부 XIAO 보드는 공개 저장소의 자체 호스팅 이미지가 아니라 Velxio 온라인 환경에서만 제공된다. Velxio 코어의 AGPLv3와 별도 상용 라이선스는 예제별 사용 조건과 별개다.

첫 실습은 값이 변할 때 화면과 알림이 제대로 바뀌는지 보는 정도가 적합하다. 시뮬레이션이 통과해도 실제 센서 오차·전력·프레임 속도·물리 배선은 실기기에서 검증해야 한다. 두 서비스가 하나의 실행 엔진을 쓴다는 근거는 확인되지 않았다.

- [Seeed CodeCraft Hub](https://codecraft.seeed.cc/hub/en)
- [Seeed·Velxio 공식 예제](https://www.seeedstudio.com/blog/2026/12/10/velxio-xiao-grove-browser-projects/)
- [Velxio 저장소](https://github.com/davidmonterocrespo24/velxio)
