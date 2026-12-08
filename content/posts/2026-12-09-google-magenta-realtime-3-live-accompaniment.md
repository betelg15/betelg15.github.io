---
title: "구글 Magenta RealTime 3 공개, 연주를 들으며 즉석 반주한다"
date: 2026-12-09T02:42:05+09:00
slug: "google-magenta-realtime-3-live-accompaniment"
description: "실제 악기나 목소리를 입력으로 받아 화성과 리듬을 따라가는 로컬 AI 반주 모델입니다."
tags: ["AI", "오디오", "모델 공개"]
draft: false
---

구글 Magenta 팀이 12월 8일 [Magenta RealTime 3(MRT3)](https://magenta.withgoogle.com/magenta-realtime-3)를 공개했다. 새 모델은 기타나 피아노를 치는 소리, 흥얼거리는 멜로디, 또는 음악 제작 프로그램(DAW)의 오디오를 계속 들으면서 그에 맞는 반주를 만든다. 모델 가중치와 macOS 앱은 공식 발표에서 제공된다.

## MIDI 없이 실제 연주 소리로 반주를 이끈다

[이전 버전 MRT2](https://magenta.withgoogle.com/magenta-realtime-2)도 실시간으로 음악을 생성했지만 음표를 제어할 때는 MIDI를 사용했다. MRT3의 변화는 실시간 오디오 자체가 제어 신호가 된다는 점이다. 피아노 템포를 조금씩 올리면 모델이 들어오는 박자의 변화를 따라가면서 반주를 출력한다. 연주자가 멈추고 결과 파일을 기다리는 방식이 아니라, 모델이 연주를 듣는 동시에 자기 파트를 내보내는 방식이다.

## 320밀리초는 실측 지연이 아니다

공식 설명에 따르면 23억 파라미터 모델은 40밀리초 단위로 오디오를 처리한다. 반주가 연주보다 늦지 않도록 최근 입력을 바탕으로 8프레임, 즉 320밀리초 앞에 맞는 출력을 생성하도록 학습했다. 그 시간은 오디오 수집·인코딩·추론·디코딩과 장치 입출력에 쓸 수 있는 여유이지, 모든 기기에서의 지연 측정값이 아니다. 마이크와 오디오 인터페이스가 달라지면 타이밍 보정도 달라질 수 있다.

[구글의 NeurIPS 데모 안내](https://research.google/conferences-and-events/google-at-neurips-2026-sydney/)는 MacBook에서 로컬로 동작한다고 설명한다. 공식 글은 Apple Silicon용 C++/MLX 엔진을 명시하지만 모든 맥의 성능을 보장하진 않는다. 또 곡 전체 구조를 미리 정하고 반주를 그에 맞추는 기능은 향후 연구 과제다. 지금 확인된 용도는 완곡 자동 제작보다는 즉흥 합주와 연습에 가깝다.
