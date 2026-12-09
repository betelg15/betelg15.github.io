---
title: "Modal의 Rubin 추론 분석: 가까운 HBM이 연산 속도에도 영향을 준 이유"
date: 2026-12-10T03:30:00+09:00
slug: modal-rubin-inference-hbm-tma
tags: ["AI", "기술"]
draft: false
---

Modal이 NVIDIA Rubin GPU에서 대형 언어 모델 Kimi K3.1 Pro의 추론 커널을 최적화한 결과를 공개했다. 같은 GPU 패키지 안에서도 어느 다이의 HBM에서 데이터를 읽는지에 따라 대역폭과 전력 소모가 달라진다는 분석이다.

## 메모리 배치가 연산에도 영향을 준다

Modal 표에서 Rubin VR200의 가까운 HBM 읽기 속도는 8.6TB/s, 다른 다이에 연결된 HBM은 3.6TB/s였다. 데이터를 절반씩 먼 쪽에서 읽은 별도 실험에서는 연산이 주로 병목인 커널도 처리량이 약 6% 낮아졌다. Modal은 다이 사이 전송에 드는 전력이 늘어 연산 클록이 낮아진 것으로 해석했다.

또 다른 개선은 GPU 내부 복사 결과가 유효한지를 하드웨어 신호로 확인해, 데이터를 넘겨받는 부분의 불필요한 대기를 줄이는 것이다. 두 결과 모두 특정 커널과 실험 설정에서 확인됐다. 일반적인 모델 응답 지연이나 Rubin의 전체 성능 향상 폭으로 그대로 적용할 수는 없다.

- [Modal 공식 기술 분석](https://modal.com/blog/reprogramming-rubin)
