---
title: "mlx-learn 0.1.10: 애플 실리콘에서 결정 트리 학습을 가속"
date: 2026-12-10T00:00:00+09:00
slug: mlx-learn-0110-metal-decision-tree
tags: ["MLX","Apple Silicon","머신러닝"]
draft: false
---

Tabul이 12월 9일 공개한 mlx-learn 0.1.10에 scikit-learn 방식으로 사용할 수 있는 결정 트리 분류기가 추가됐다. 새로 지원되는 범위는 밀집 입력을 받는 단일 출력 Gini 분류다. 학습과 배치 예측에는 조건에 따라 CPU 또는 Metal 커널을 사용하며, 예측 확률이나 가지치기, 트리 구조 확인에도 익숙한 추정기 인터페이스를 제공한다.

## 39배는 GPU 자체의 속도가 아니다

개발팀이 Apple M4 Max에서 scikit-learn 1.9.1과 MNIST를 비교한 결과, 자동 모드로 학습하면 설정한 트리 깊이 세 가지에서 약 36.6~39.4배 빨랐다. 각 설정에서 테스트 이미지 1만 장의 예측 **라벨이 두 구현 사이에서 모두 일치했다**. 정확도가 100%였다는 뜻은 아니다. 또 깊이 8에서는 CPU 경로가 Metal 경로보다 빨랐다. scikit-learn 대비 전체 구현의 속도 차이를 GPU만의 효과로 읽으면 안 된다.

## 적용할 때 볼 것

Apple silicon용 CPython 3.10~3.13 휠이 제공된다. 아직 알파 버전이며 랜덤 포레스트 같은 트리 앙상블은 이번 지원에 포함되지 않는다. 다른 칩이나 데이터에서도 같은 배율이 나온다고 볼 수 없다. 작은 데이터라면 첫 실행과 반복 실행을 나누고, CPU와 Metal을 동일한 깊이와 데이터로 비교하는 편이 낫다.

- [GitHub 릴리스](https://github.com/tabulai/mlx-learn/releases/tag/v0.1.10)
- [PyPI 배포 및 벤치마크 표](https://pypi.org/project/mlx-learn/0.1.10/)
