---
title: "LookAtMyQuant v4: Qwen4 35B의 3.5GB는 RAM이고 디스크는 별도다"
slug: lookatmyquant-v4-qwen4-35b-ram-disk-routing
date: 2026-12-11T08:10:00+09:00
draft: false
tags: ["Qwen4","Quantization","Local AI"]
summary: "3.5GB 분할판의 저장공간과 측정 조건, stock과 fast 모드의 품질 차이를 분리했다."
---

Qwen4-35B-A3B를 메모리 3.5GB에서 돌린다는 소개가 퍼졌지만, 이 수치는 전체 모델 파일 크기가 아니다. [LookAtMyQuant 프로젝트의 최신 표](https://raw.githubusercontent.com/ShinMegamiBoson/lookatmyquant/main/README.md)에서 3.5GB는 디스크 스트리밍 분할판의 최대 RAM이며, 현재 기본 Compact 판은 전체 19.93GB의 디스크 공간을 사용한다. 파일 세트 이름의 17.1GB도 전체 디스크 사용량과 혼용하면 안 된다.

## RAM 절약만큼 중요한 디스크 접근

자주 쓰이는 가중치는 메모리에 두고 나머지 전문가 가중치 및 일부 테이블은 저장장치에서 읽는 구성이다. 그래서 RAM이 맞아도 SSD·스토리지 경로와 라우터 모드에 따라 속도가 달라진다. 작성자 표에서 3.5GB Compact의 단일 스트림은 M5 Max에서 stock 9.8토큰/초와 fast 13.2토큰/초, H100에서 각각 2.4와 3.4토큰/초였다. 이 결과는 해당 스트리밍 경로에 한정되며 GPU 일반 성능 비교가 아니다.

## ‘2점 차이’는 모드와 시험에 묶인다

작성자의 1,419개 생성 결과를 사용한 AIME 2025·GPQA Diamond·LiveCodeBench v6 평가에서 3.5GB stock의 세 과제 평균은 83.50%, fast는 71.99%였다. 18.6GB판은 85.00%였다. 유통되는 이전 모델 카드의 수치를 이 표에 섞거나, 이 점수를 한국어 대화·업무 정확도로 해석할 수는 없다. [코드와 실행 환경](https://github.com/ShinMegamiBoson/lookatmyquant), [원본 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B), [분할판 가중치](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-17.1GB)의 조건을 따로 확인하고, 실제 프롬프트에서 첫 응답 시간과 출력 품질을 함께 비교하는 편이 낫다.
