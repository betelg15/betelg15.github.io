---
title: "LibreYOLO26 공개: 25종 모델의 COCO 정확도와 Apache 2.0 사용 조건"
summary: "LibreYOLO의 독립 모델 계열과 공개 성능표를 확인했다. COCO 검증 결과, NVIDIA T4 측정 시간, RF100-VL 전이 학습 평균 점수를 서로 구분하고 배포 형식과 라이선스의 범위를 정리한다."
date: "2026-12-30 03:10:00 +0900"
slug: "2026-12-30-libreyolo26-detection-benchmark-license"
tags: ["LibreYOLO26", "Computer Vision", "Object Detection", "Benchmark", "Apache 2.0"]
---

LibreYOLO 개발자 Xuban Ceccon은 LibreYOLO26 모델 계열의 공개를 발표했다. 공식 연구 소개, 모델 카드와 문서를 대조한 결과, 5가지 크기와 5가지 작업으로 구성된 25개 모델이 제공된다. 이는 이름이 비슷한 Ultralytics YOLO26의 구현이 아니라 독립적으로 개발된 모델이다.

## COCO 검증과 추론 속도

객체 검출 모델의 COCO val2017, 640픽셀 입력 기준 개발팀 공개 결과는 다음과 같다. mAP 50:95는 여러 IoU 기준의 평균 정밀도로, 단순히 정답을 맞힌 이미지 비율을 뜻하지 않는다.

| 크기 | mAP 50:95 | NVIDIA T4 지연 |
| --- | ---: | ---: |
| n | 41.78 | 1.80ms |
| s | 50.69 | 3.78ms |
| m | 52.38 | 4.70ms |
| l | 55.97 | 8.54ms |
| xl | 57.71 | 14.00ms |

가장 큰 모델의 57.7점과 가장 작은 모델의 1.8ms는 서로 다른 모델의 지표다. 속도 측정은 T4의 TensorRT 환경이며 카메라 입력부터 애플리케이션 화면 갱신까지 걸리는 시간은 아니다. 공식 비교 페이지는 선정한 43개 검출 모델 중 XL의 정확도가 가장 높다고 주장한다. 모든 모델 또는 모든 실제 데이터에서 최고 성능이 입증됐다는 해석은 피해야 한다.

## 새로운 데이터에 적응하는 성능

RF100-VL은 100개 데이터셋에 맞춰 학습한 결과를 평균한 벤치마크다. 개발팀 표에서 n 크기 LibreYOLO26은 57.7, YOLO26은 52.0, YOLO11은 55.3이었다. XL 크기의 LibreYOLO26은 61.3이다. COCO에서 XL이 얻은 57.7과 RF100-VL에서 n이 얻은 57.7은 숫자가 같지만 다른 평가다. 경쟁 모델은 각자 공개된 학습 설정에서 평가했으므로 완전히 동일한 실험 조건을 썼다고 단정할 수 없다.

## 제품 개발에서 확인할 제약

LibreYOLO26의 코드와 가중치는 Apache 2.0, 모델 실행을 지원하는 LibreYOLO 라이브러리는 MIT로 안내된다. 통합 구성요소마다 별도의 NOTICE와 라이선스가 있을 수 있으며 데이터셋의 사용 조건도 별개다. 프로젝트의 새로운 모델은 LibreYOLO 1.10.0부터 지원된다.

문서에는 ONNX, TensorRT 및 OpenVINO 등의 변환 지원을 명시했으나 모델별 변환 형식은 다르다. 예를 들어 현 버전 검출 모델의 CoreML은 지원 목록에 포함되지 않고 INT8은 아직 검증되지 않았다. 따라서 앱에 바로 탑재 가능한지 여부는 모델의 라이선스뿐 아니라 실제 대상 기기의 런타임, 전체 지연 및 필요한 정확도로 판단해야 한다.

정적인 제품 사진 분류나 재고 이미지 검수처럼 명확한 범위의 작업을 예로 들면, 검증 데이터에서 오탐·미탐을 별도로 기록해 작은 모델부터 평가하는 것이 합리적이다. 이번 조사는 공급사 공개 데이터 및 저장소 확인이며, 별도 다운로드나 독립적인 성능 측정은 하지 않았다. 공식 연구 페이지의 기술 보고서는 아직 공개 예정으로 표시되어 있다.

## 출처

- [개발자 X 발표](https://x.com/EHxuban11/status/2137954449670713640)
- [LibreYOLO26 공식 연구 소개](https://www.libreyolo.com/research/libreyolo26)
- [프로젝트 및 벤치마크 저장소](https://github.com/LibreYOLO/libreyolo26)
- [LibreYOLO26 모델 문서](https://www.libreyolo.com/docs/models/libreyolo26)
- [Hugging Face 모델 카드](https://huggingface.co/LibreYOLO/LibreYOLO26s)
