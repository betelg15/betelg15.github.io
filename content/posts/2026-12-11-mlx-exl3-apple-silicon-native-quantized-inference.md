---
title: "mlx-exl3, EXL3 양자화 모델을 Apple Silicon의 MLX·Metal로 가져왔다"
date: 2026-12-11T15:20:00+09:00
draft: false
tags: ["Apple Silicon", "양자화", "LLM 추론"]
summary: "EXL3 체크포인트를 Mac에서 쓰는 실험적 구현이다. 개발자 시연의 코드별 속도는 다른 Mac의 보장치가 아니다."
---

개발자 Weschera는 12월 11일 Apple Silicon에서 EXL3 양자화 체크포인트를 실행하는 mlx-exl3 프로젝트를 소개했다. MLX와 Metal 커널을 사용하며, 지원되는 체크포인트의 다중 토큰 예측 헤드를 이용하거나 일부 구성에서 N그램 초안으로 추측 디코딩을 적용한다. 사용 가능한 헤드와 모델별 커널에 따라 경로는 달라진다.

제작자가 공유한 Qwen4-35B-A3B의 단일 디코딩 결과는 93.3 tok/s, 피보나치·JSON 예제에서 다중 토큰 예측을 쓴 결과는 각각 156.8·157.8 tok/s였다. 같은 프롬프트나 동일 출력 조건의 비교가 아니므로 전 모델 평균이나 GPU 벤치마크로 보면 안 된다. 공개 README의 다른 비교는 M4 Max 128GB 조건이며, 작은 메모리의 MacBook이나 RTX 장비에서 같은 결과를 뜻하지 않는다. 엔진 코드는 MIT, 모델 가중치의 조건은 별도다.

출처: [공개 코드와 모델별 벤치마크](https://github.com/Weschera/mlx-exl3) · [개발자 측정 게시물](https://x.com/WescheNex1q/status/2131250345103769980)
