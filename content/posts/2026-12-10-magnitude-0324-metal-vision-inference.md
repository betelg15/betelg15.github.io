---
title: "Magnitude 0.3.24, 로컬 추론의 Metal 실행과 이미지 입력 지연 개선"
date: 2026-12-10T12:22:01+09:00
slug: magnitude-0324-metal-vision-inference
tags: ["로컬 AI", "Apple Silicon", "Metal", "GGUF"]
draft: false
---

로컬 AI 추론 엔진 [Magnitude](https://github.com/magnitudedev/magnitude)의 0.3.24가 공개됐습니다. Magnitude는 일부 모델의 가중치를 GPU 메모리·시스템 RAM·SSD에 나눠 배치하는 오픈소스 프로젝트입니다. 이번에 처음 추가된 것은 SSD 스트리밍이 아니라, **Metal에서 모델을 실행하는 방식과 양자화 모델의 이미지 요청 처리**가 바뀐 점입니다.

### Apple Silicon에서는 연산 그룹 사이의 비용을 줄였다

이전에는 작업 그룹이 바뀔 때마다 Metal 연산을 기록하는 인코더를 닫았다가 다시 열었습니다. 새 버전은 한 인코더를 유지하면서 그룹 사이에 버퍼 동기화를 넣습니다. 개발팀은 이 변경과 커널 결합으로 입력을 처리하는 프리필과 답변을 생성하는 디코드 성능이 개선됐다고 밝혔습니다. 릴리스에 나온 최대 70% 향상은 M1 Ultra에서의 프로젝트 측 측정치로, 모든 맥이나 모델에서 같은 향상 폭을 의미하지 않습니다.

### 이미지 요청에 GPU가 놀고 있던 이유

Qwen4-35B-A3B 같은 일부 GGUF 멀티모달 모델에서는 이미지 표현을 언어 모델에 맞게 변환하는 프로젝터의 가중치를 CPU가 단일 스레드로 풀었습니다. 그동안 GPU 사용률이 0%로 보이고 뒤에 들어온 텍스트 요청도 막힐 수 있었습니다. 0.3.24는 이 변환에 여러 스레드와 SIMD를 써서 해당 병목을 줄였습니다. Linux의 별도 NVIDIA GPU에서 다른 프로세스의 VRAM 사용량을 두 번 빼던 문제도 수정했습니다.

같은 장비에서 업데이트 효과를 비교하려면 **모델 파일과 양자화 방식, 입력 길이를 고정**하고 첫 토큰까지 걸린 시간과 이후 생성 속도를 따로 보세요. 이미지 요청은 텍스트 요청과 분리해서 재는 편이 이번 수정의 차이를 보기 좋습니다. GPU 메모리보다 큰 모델이 로드된다는 사실만으로 원하는 속도가 나온다는 뜻은 아닙니다.

출처: [Magnitude 0.3.24 공식 변경 내역](https://github.com/magnitudedev/magnitude/releases/tag/@magnitudedev%2Fcli@0.3.24) · [프로젝트 저장소](https://github.com/magnitudedev/magnitude) · [X에서 확인한 프로젝트 소개](https://x.com/trending_repos/status/2130635635426038087)
