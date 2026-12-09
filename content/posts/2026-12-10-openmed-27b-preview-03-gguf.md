---
title: "OpenMed 27B Preview 03, 13.7GB부터 시작하는 GGUF 파일 공개"
date: 2026-12-10T02:50:01+09:00
slug: openmed-27b-preview-03-gguf
tags: ["AI", "기술"]
draft: false
---

OpenMed가 실험용 모델 Medical 27B Preview 03의 GGUF 변환 파일을 공개했다. 새로운 의료 모델이 아니라 기존 체크포인트를 로컬 추론 도구에서 다룰 수 있는 형식으로 바꾼 것이다. 원본 모델 카드의 FP16 파일은 약 55.6GB이며, 이번 GGUF에는 언어 모델만 들어 있어 이미지 입력 구성 요소는 포함되지 않는다.

## 파일 크기와 실행 메모리는 다르다

공개 파일은 Q3_K_M 13.7GB, Q4_K_M 17.0GB, Q8_0 29.0GB다. 이 값은 다운로드 크기이며, 문맥을 저장하는 공간과 실행 중 메모리는 별도로 필요하다. 따라서 13.7GB 파일이 있다고 해서 16GB 그래픽카드에 모든 설정으로 들어간다는 뜻은 아니다.

개발사는 작은 파일에서 간혹 닫는 태그가 먼저 출력됐다고 기록했다. 영어 텍스트용 연구·프로토타이핑 프리뷰이며, 양자화 파일이 원본과 동일한 정확도를 낸다는 검증이나 한국어 성능은 확인되지 않았다. 진단, 치료 또는 환자 관련 의사결정에 사용할 수 있는 제품이 아니다.

- [OpenMed 공식 GGUF 모델 카드](https://huggingface.co/OpenMed/OpenMed-Medical-27B-Preview-03-GGUF)
- [원본 모델 카드](https://huggingface.co/OpenMed/OpenMed-Medical-27B-Preview-03)
