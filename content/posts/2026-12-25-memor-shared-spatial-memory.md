---
title: "Meta·CMU Memor: 하나의 공간 메모리로 여러 3D 인식 작업을 수행하는 연구"
summary: "12월 23일 공개된 6B 모델 연구는 여러 시점의 이미지를 공유 장면 표현으로 인코딩해 3D 재구성과 추적, 새로운 시점 합성에 사용한다. 코드와 가중치는 현재 비상업 연구 라이선스다."
date: "2026-12-25 19:50:00 +0900"
slug: 2026-12-25-memor-shared-spatial-memory
tags: [AI, 3D, Computer Vision, Spatial Intelligence, Research]
---

## 핵심 요약

Meta와 Carnegie Mellon University 연구진이 12월 23일 arXiv에 Memor 논문을 공개했다. 여러 시점에서 촬영한 사진을 각 작업마다 다시 처리하지 않고, 공통의 장면 메모리를 만든 뒤 필요한 정보를 작업별로 읽는 연구다.

## 무엇이 달라졌나

기존의 3D 재구성, 시간에 따른 점의 변화 추적, 언어와 3D 공간을 연결하는 기능, 새로운 시점 이미지 합성은 서로 다른 모델을 사용하는 경우가 많다. Memor의 연구는 이미지와 공간 기하에 대한 사전학습으로 얻은 표현을 재사용할 수 있는지 확인한다.

- 여러 사진을 한꺼번에 처리하는 방식과 시간에 따라 새로 들어오는 사진을 처리하는 방식에 같은 백본 가중치를 사용한다.
- 장면 표현은 고정한 상태로 각 작업에 맞는 별도 디코더를 학습한다.
- 연구진은 60억 파라미터 백본에서 여러 작업 성능이 데이터 규모에 따라 개선됐다고 보고했다.

## 수치와 해석

논문은 최대 2,048개 시점의 재구성 실험에서 일부 전통적인 SfM(Structure from Motion) 비교 방법과 비슷하거나 높은 성능을, 별도의 번들 조정 없이 보고한다. 이는 논문의 특정 실험 조건에 대한 결과이며 임의의 환경에서 항상 더 정확하거나 빠르다는 뜻은 아니다. 여러 작업을 하나의 표현으로 연결한다는 구조 자체가 연구의 중요한 기여다.

## 공개 범위와 라이선스

GitHub README는 Memor v1.0을 알파 릴리스로 설명한다. 공식 프로젝트 페이지에는 코드와 Hugging Face 모델 페이지 링크가 있다. 현재 코드와 가중치에는 FAIR Noncommercial Research License가 적용된다. 코드의 MIT 라이선스 전환은 2027년 1분기 계획이며 가중치는 비상업 연구 조건을 유지할 예정이다. 상업용 제품에 지금 자유롭게 적용할 수 있다고 해석하면 안 된다.

공개 자료만 검토했으며 실제 모델 실행, GPU 메모리 사용량, 환경별 처리 성능은 독립적으로 확인하지 않았다.

## 출처

- [공식 논문 arXiv:2612.38632](https://arxiv.org/abs/2612.38632)
- [연구팀 프로젝트 페이지](https://facebookresearch.github.io/memor/)
- [공식 GitHub 저장소 및 라이선스](https://github.com/facebookresearch/memor)
- [Hugging Face 모델 페이지](https://huggingface.co/facebook/memor)
- [X 공개 게시물](https://x.com/Dadiefz/status/2136328081124032920)
