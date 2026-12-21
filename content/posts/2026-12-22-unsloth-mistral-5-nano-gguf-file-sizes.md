---
title: "Unsloth의 Mistral 5 Nano GGUF: 26.8GB와 53.4GB는 다운로드 크기"
date: 2026-12-22 01:00:00 +0900
slug: "2026-12-22-unsloth-mistral-5-nano-gguf-file-sizes"
tags: ["Unsloth", "Mistral", "GGUF", "로컬 AI"]
summary: "Mistral 5 Nano Preview의 Unsloth GGUF에서 양자화별 파일 크기와 선택형 MTP 파일을 구분했다."
---

Unsloth가 Mistral 5 Nano Preview의 GGUF 가중치를 배포했다. Mistral의 원본 모델 출시와 별개로, 가중치를 낮은 정밀도로 저장한 선택지가 생긴 것이다. [Unsloth 저장소](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) · [Mistral 원본 모델 카드](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)

| Unsloth 형식 | 저장소 표기 크기 |
|---|---:|
| UD-IQ2_XXS | 26.8GB |
| UD-Q2_K_XL | 38.3GB |
| UD-Q4_K_XL | 53.4GB |
| UD-Q8_K_XL | 58GB |

## 67억 활성 파라미터와 메모리는 다른 숫자

원본은 전체 952억 파라미터 중 토큰당 약 67억을 활성화한다. 매 토큰에 모든 전문가를 계산하지 않는다는 뜻이지, 필요한 가중치를 전부 버리고 67억 파라미터만 저장해도 된다는 뜻은 아니다. 가중치 파일 크기만으로 필요한 VRAM이나 실행 속도를 알 수 없다. 실행 엔진의 버퍼와 문맥에 비례하는 캐시도 필요하다. 가장 작은 26.8GB 파일조차 16GB VRAM에 통째로 올릴 수 없다. 일부를 시스템 메모리에 두는 구성은 지원 여부와 속도를 따로 봐야 한다.

저장소는 여러 토큰을 미리 예측하는 MTP용 파일도 Q8 3.53GB, BF16 5.11GB로 별도 표시한다. 기본 가중치와 구분해 용량을 계산하고, 실제 지원은 사용하는 엔진에서 확인하는 편이 좋다. 첫 로컬 비교라면 같은 짧은 프롬프트로 파일별 로딩, 첫 토큰 시간, 출력 품질을 확인한 뒤 최대 문맥을 늘리는 것이 합리적이다. 원본 체크포인트의 벤치마크 점수를 가장 작은 GGUF의 성능으로 옮겨 읽으면 안 된다.

[관련 공개 소식](https://x.com/devtoolboxnews/status/2134739127748698380)
