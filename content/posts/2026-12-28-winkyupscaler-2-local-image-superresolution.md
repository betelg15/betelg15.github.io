---
title: "WinkyUpscaler 2: 3MiB급 로컬 이미지 확대 모델, 23배 속도 주장의 조건"
summary: "Winky 1.1.0에 적용된 Apache-2.0 이미지 초해상도 모델을 분석한다. GTX 1660 Ti의 타일 추론과 전체 사진 처리, 실제 카메라 사진의 품질 차이를 구분했다."
date: "2026-12-28 13:20:00 +0900"
slug: "2026-12-28-winkyupscaler-2-local-image-superresolution"
tags: ["Image AI", "Super Resolution", "Local AI", "ONNX"]
---

12월 25일 공개된 Windows 이미지 도구 Winky 1.1.0은 자체 훈련한 WinkyUpscaler 2의 Fast와 Detailed 모델을 탑재했다. X에서 소개된 0.6초 처리와 23배 속도 주장은 서로 다른 실험에서 나온 수치다.

## 가벼운 모델 두 가지

개발자는 소비자 GPU에서 효율적으로 동작하는 이중 스케일 구조 WinkyNet을 개발했다. 공식 저장소에는 코드, FP32 가중치, ONNX 모델, 평가 결과가 공개돼 있다.

| 모델 | 매개변수 | 앱 내 FP16 ONNX 크기 | 448×448 타일 |
|---|---:|---:|---:|
| Fast | 162만 | 3.14 MiB | 67.7 ms |
| Detailed | 1,021만 | 19.63 MiB | 313.2 ms |
| Real-ESRGAN x4plus | 1,670만 | 비교 자료 없음 | 1,593.1 ms |

타일 시간은 GTX 1660 Ti 6GB에서 PyTorch CUDA FP32, 예열 후 중앙값이다. 따라서 Fast가 약 23.5배 빠르다는 수치는 Winky 앱의 FP16 파일 크기와 동일한 조건의 결과가 아니다. 앱 릴리스에서는 별도로 1600×1068 전체 사진을 가로·세로 4배 확대할 때 Fast 1.0→0.6초, Detailed 5.8→2.6초를 보고했다.

## 합성 축소 이미지와 실제 사진은 다르다

공개 평가에서는 Set14·BSD100·Urban100의 세 품질 지표를 조합한 아홉 항목 중 일곱에서 Winky 모델이 최고 수치를 기록했다. 이런 벤치마크는 원본 사진을 축소해 입력을 만든다. 실제 카메라 촬영 저해상도 사진을 사용한 DRealSR에서는 LPIPS가 Real-ESRGAN 0.286, Fast 0.306, Detailed 0.320으로 기존 모델이 앞섰다(낮을수록 좋음). 총 193장의 RealSR·DRealSR 평가와 작은 글자 오류, 반복 무늬 변형 등 한계도 개발자가 공개했다.

## 실제 제품에 적용한다면

이미지 확대는 원본에 존재하지 않는 정보를 추정할 수 있다. 문서 속 금액과 이름처럼 사실이 중요한 작업은 확대 결과만 신뢰하지 않고 원본과 대조해야 한다. 사진·일러스트·작은 한글 글자처럼 목표별 데이터에서 화질과 처리 시간, 메모리를 따로 측정하는 편이 좋다.

모델 코드와 가중치는 Apache-2.0, Windows 앱은 MIT로 공개됐다. 다른 구성 요소는 별도 라이선스를 확인해야 한다. 앱은 파일 처리가 로컬이라고 설명하지만 기본 활성화된 익명 사용 통계와 업데이트 확인에 네트워크가 쓰인다. 배포 설치 프로그램은 아직 서명되지 않았다고 릴리스에 명시되어 있으므로 보안 경고를 무시해서는 안 된다.

## 출처

- [X 소개](https://x.com/mapte_fireball/status/2137362810833354962)
- [Winky 1.1.0 공식 릴리스](https://github.com/zyromay/Winky/releases/tag/v1.1.0)
- [Winky 앱 저장소](https://github.com/zyromay/Winky)
- [WinkyUpscaler 2 모델 및 라이선스](https://github.com/zyromay/WinkyUpscaler-2)
- [상세 벤치마크와 한계](https://github.com/zyromay/WinkyUpscaler-2/blob/main/BENCHMARKS.md)
