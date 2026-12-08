---
title: "Magenta RealTime 3, 커뮤니티 PyTorch 포트와 변환 가중치 공개"
date: 2026-12-09T05:02:11+09:00
slug: magenta-realtime-3-community-pytorch-port
tags: ["Magenta", "PyTorch", "오디오 생성"]
draft: false
---

Google의 실시간 반주 모델 Magenta RealTime 3를 PyTorch에서 실행할 수 있는 커뮤니티 구현이 나왔다. 개발자 multimodalart가 [코드](https://github.com/multimodalart/magenta-realtime-torch)와 [변환 가중치](https://huggingface.co/magenta-community/magenta-realtime-3), [브라우저 데모](https://huggingface.co/spaces/magenta-community/magenta-rt3)를 공개했다. Google이 발표한 별도 모델이 아니라 기존 JAX 모델의 추론 경로를 PyTorch로 옮긴 것이다.

### 무엇이 공개됐나

PyTorch 엔진은 입력 오디오를 SpectroStream으로 인코딩하고 Depthformer로 다음 토큰을 예측한 뒤 반주 오디오를 스트리밍으로 디코딩한다. 저장소의 CUDA 예제는 48kHz 스테레오 입력을 40ms 프레임 단위로 처리한다. 변환 가중치는 Depthformer와 SpectroStream 파일로 나뉜다. 모델 카드에 따르면 가중치는 원본의 CC BY 4.0을 유지하고, 포트 코드는 Apache 2.0이다.

### 검증 결과를 읽는 법

개발자는 가장 확률이 높은 토큰을 고르는 그리디 설정에서 일반 모드와 배치 크기 2의 Mirror 모드가 JAX 참조 구현과 같은 토큰을 냈다고 보고했다. 이는 특정 설정에서의 비교로, 임의 샘플링이나 모든 입력에서 똑같은 오디오를 보장한다는 의미는 아니다. 모델 카드의 약 31ms는 ZeroGPU에서 측정한 프레임 처리 시간이며, 브라우저부터 스피커까지의 전체 지연 시간은 아니다.

PyTorch 기반 음악 프로토타입이라면 기존 코드에 실시간 오디오 입력을 붙여 비교할 수 있는 선택지가 생겼다. 배포를 검토한다면 먼저 대상 GPU에서 장시간 반주를 돌려 프레임 누락과 전체 지연을 따로 측정할 필요가 있다.

출처: [개발자 발표](https://x.com/multimodalart/status/2130389313149890925) · [코드와 재현 범위](https://github.com/multimodalart/magenta-realtime-torch) · [변환 가중치와 라이선스](https://huggingface.co/magenta-community/magenta-realtime-3) · [Google 원본 모델 소개](/posts/google-magenta-realtime-3-live-accompaniment/)
