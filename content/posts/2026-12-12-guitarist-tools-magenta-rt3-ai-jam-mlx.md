---
title: "Guitarist.tools에 Magenta RT3 실험 기능 병합: 기타 연주에 로컬 AI 반주를 붙인다"
date: 2026-12-12T05:40:00+09:00
tags: ["Magenta","Apple Silicon","음악 AI"]
summary: "Magenta 모델 공개와 달리 이번 변경은 기타 연습 앱에서 실제 반주로 연결하는 MLX 기반 실험 기능이다."
draft: false
---

기타 연습 앱 Guitarist.tools가 Google Magenta RealTime 3를 이용한 **AI Jam Mode**를 병합했다. 새 음악 모델을 배포한 것이 아니라 Apple Silicon에서 기타 연주에 반주를 붙이는 통합이다. 기본 동작이 아닌 설정에서 켜는 실험 기능이며, 12월 11일 GitHub PR에서 병합을 확인했다.

## Apple Silicon에서 선택하는 두 모델

개발팀 자료에는 빠른 **4비트 GPTQ 약 2.2GB**, 스튜디오용 **8비트 약 3.4GB**가 표시된다. 4비트의 약 36–37ms는 PR에서 보고한 프레임 처리 시간이다. 오디오 인터페이스의 입력 버퍼, 모델의 워밍업, 스피커 출력까지 합한 전체 지연은 아니다. 두 값은 모델 크기이며 앱 전체 메모리 사용량도 아니다.

연주 실시간성을 평가할 때는 작은 모델로 시작해, 기타 입력부터 반주가 들리기까지의 지연과 끊김, 템포 변경 적응을 따로 확인하는 게 좋다. 병합 사실과 모든 운영체제용 앱 배포는 별개다. 호스트별 패키지 제공 상태 및 모델과 생성 음원의 이용 조건은 별도로 확인해야 한다.

- [Guitarist.tools 병합 PR](https://github.com/Guitarist-Tools/guitarist.tools/pull/33)
- [개발자의 실시간 모델 구조 시각화](https://mgechev.github.io/visualizations/magenta_rt/)
