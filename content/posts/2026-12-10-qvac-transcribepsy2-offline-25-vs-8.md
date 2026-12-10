---
title: "QVAC TranscribePsy2: 오프라인 음성 인식 25개 언어와 8개 언어의 차이"
date: 2026-12-10T23:52:00+09:00
slug: "qvac-transcribepsy2-offline-25-vs-8"
description: "Tether AI Research의 두 오프라인 음성 인식 모델에서 언어 범위와 배치 처리 조건을 확인합니다."
tags: ["음성인식","온디바이스","GGUF"]
---

Tether AI Research가 12월 10일 TranscribePsy2 가중치를 공개했습니다. 같은 제품군이지만 **25개 유럽 언어는 0.6B 모델**, **8개 언어는 254M 모델**의 지원 범위입니다. 두 모델 모두 한국어는 지원 목록에 없습니다.

## 휴대폰에서 돌릴 때 무엇이 달라지나

GGUF 형식은 휴대폰과 노트북에서, NeMo 체크포인트와 예제 TensorRT 빌드는 GPU에서 사용하는 경로입니다. 공개된 4비트 파일은 0.6B 버전 411 MiB, 254M 버전 180 MiB입니다. 파일 크기는 모델 실행에 필요한 전체 메모리와 같지 않습니다. 이번 버전은 완성된 발화를 받아 처리하는 배치 전사이며 **실시간 스트리밍은 아닙니다**. 0.6B 모델에서 선택할 수 있는 정리 모드는 전사 문구를 편집하므로 정확한 발언 기록이 필요하면 기본 상태로 두는 편이 맞습니다.

제작진의 12월 2일 기준 비교에서 0.6B 모델은 Parakeet-TDT-0.6B-v3보다 영어 오류가 상대적으로 19%, 다국어 트랙 오류가 17% 적었습니다. 이 수치는 동일 평가 방식에서의 비교이며, 휴대폰 속도나 모든 언어·소음 조건에서의 개선을 뜻하지 않습니다. 공개 자료는 Apache 2.0 가중치와 연구·교육 목적을 안내합니다.

출처: [Tether AI Research 기술 공개 및 모델 링크](https://huggingface.co/blog/qvac/transcribepsy2) · [회사 발표](https://tether.io/news/tether-introduces-transcribepsy2-for-offline-speech-recognition-across-25-european-languages/) · [QVAC X 발표](https://x.com/qvac/status/2131026433921429766)
