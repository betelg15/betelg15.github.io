---
title: "Argent 출시 속도 측정 사례: 스플래시 대기 중 키보드 선로딩 찾기"
date: 2026-12-11T23:20:00+09:00
tags: ["Argent","모바일","프로파일링"]
summary: "공개 개발자 사례에서 앱 기동 중앙값이 3.31초에서 2.21초로 줄었다. 단일 앱 결과이며 기기별 효과는 미확인이다."
draft: false
---

Argent 개발자가 공개한 [12월 11일 기동 프로파일링 사례](https://x.com/blazejkustra_/status/2131373440158556622)에서 10회 기동 중앙값은 3.31초에서 2.21초로 줄었다. 개발자는 스플래시가 끝나기를 기다리는 동안 메인 스레드가 키보드를 미리 불러오는 구간이 트레이스에 잡혔다고 설명했다. 약 33% 단축은 이 앱의 사례이지 Argent 설치만으로 얻는 개선율이 아니다.

[Argent 코드와 문서](https://github.com/software-mansion/argent)는 에이전트가 앱을 실행하고 Xcode Instruments 또는 Perfetto 등으로 병목을 확인하는 작업 흐름을 제공한다. [공식 측정 가이드](https://argent.swmansion.com/blog/how-to-measure-react-native-performance-deterministically/)는 동일한 배포 빌드와 입력 조건에서 재현하는 것이 중요하다고 설명한다.

제품에서 적용한다면 시작 시간을 같은 기준으로 다시 잰 뒤, 기동에서 뺀 일을 첫 입력 시점으로 옮기면서 입력 반응이 느려지지는 않았는지도 확인할 만하다. 공개 사례만으로 실기기 종류·분산·다른 앱의 효과는 알 수 없다.
