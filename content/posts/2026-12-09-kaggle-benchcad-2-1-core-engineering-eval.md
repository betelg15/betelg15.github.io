---
title: "Kaggle BenchCAD 2.1 Core, CAD와 회로 복원 결과를 실행해 채점한다"
date: 2026-12-09T04:22:57+09:00
slug: "kaggle-benchcad-2-1-core-engineering-eval"
tags: ["AI", "기술 소식"]
draft: false
---

Kaggle이 BenchCAD와 함께 [BenchCAD 2.1 Core](https://www.kaggle.com/benchmarks/benchcad-org/benchcad-2-1-core)를 공개했다. [공식 발표](https://x.com/kaggle/status/2130377268794913089)에 따르면 100개 비공개 시험 과제에서 2D 도면을 편집 가능한 3D 부품으로 바꾸거나, 부품을 조립하거나, 보드 사진에서 회로도를 복원하는 능력을 측정한다.

결과 이미지가 그럴듯한지 평가 모델에 묻지 않는다. 제출 파일을 격리된 오프라인 환경에서 실행하고, 참조 3D 형상 또는 배선과 비교한다. Kaggle은 같은 실행 예산 아래 과제별 독립 실행 세 번을 평균했다고 밝혔다.

이 방식은 형상과 연결 관계처럼 확인할 기준이 명확한 작업에 유용하다. 다만 점수가 실제 제조 적합성, 전기적 안전성, 발주 도면의 검토를 대신하지 않는다. 시험 문제가 비공개이므로 공개 순위와 세부 항목의 검증 가능 범위도 구분할 필요가 있다.
