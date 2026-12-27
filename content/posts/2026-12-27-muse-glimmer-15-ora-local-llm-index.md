---
title: "Muse Glimmer 1.5 Ora: 10.74GB 양자화 모델의 독립 코딩 평가 75.65점"
summary: "Hugging Face OpenEvals의 12월 27일 확인 결과에서 Ora 3.1bpw는 7위, 2.5bpw는 13위다. 파일 용량, 평가 점수, 실제 추론 메모리를 구분했다."
date: "2026-12-27 21:30:00 +0900"
slug: "2026-12-27-muse-glimmer-15-ora-local-llm-index"
tags: ["Local LLM", "Quantization", "Muse Glimmer", "GGUF", "Benchmark"]
---

## 새 벤치마크에서 확인된 결과

Hugging Face의 OpenEvals Local LLM Leaderboard에 Muse Glimmer 1.5 30B의 Ora 양자화 모델 두 가지가 추가됐다. 12월 27일 확인한 공개 평가 데이터에는 두 항목 모두 공식 결과로 기록돼 있다.

| 체크포인트 | 가중치 파일 크기 | DeepSWE | Terminal-Bench 2.1 | Index / 순위 |
|---|---:|---:|---:|---:|
| Ora 3.1bpw | 10.74GB | 70.8 | 80.5 | 75.65 / 7위 |
| Ora 2.5bpw | 8.88GB | 68.1 | 80.7 | 74.4 / 13위 |

두 모델은 llama.cpp와 Pi 에이전트 환경에서 평가됐다. 3.1bpw의 DeepSWE는 113개 중 80개, Terminal-Bench는 채점된 87개 중 70개를 통과했다. 후자는 인프라 오류 1개가 제외됐다. 2.5bpw는 각각 113개 중 77개, 88개 중 71개를 통과했다.

## 얼마나 작은 모델인가?

Ora Computing의 모델 카드에 따르면 원본 언어 가중치는 BF16 기준 55.71GB다. 양자화된 파일은 각각 약 19.3%, 15.9% 크기다. 비전 인코더는 해당 용량에 포함되지 않는다. 또한 모델 카드의 자체 8개 평가 평균 유지율은 3.1bpw 100.1%, 2.5bpw 98.9%다. 제작사는 100%를 넘은 값도 통계적 잡음으로 설명하며, 모든 문제에서 품질 손실이 없다는 의미가 아니다.

## 순위가 곧 실제 사용성인가?

OpenEvals의 인덱스는 소프트웨어 개발과 터미널 작업 평가를 같은 비중으로 결합한다. 두 모델의 인덱스 신뢰구간은 각각 69.5–81.4와 68.2–80.2로 겹친다. 현재 두 결과의 인덱스 반복 횟수도 각각 1회이므로 순위 차이를 확정적인 품질 우위로 해석하기 어렵다.

가중치 파일 크기와 실행에 필요한 전체 메모리도 다르다. 문맥 길이, KV 캐시, 연산 버퍼와 비전 입력이 추가될 수 있기 때문에 10.74GB 파일이 12GB 또는 16GB GPU에서 모든 문맥 길이에 맞는다고 단정할 수 없다.

## 개발자 관점

로컬 에이전트용 체크포인트를 비교할 때는 같은 환경에서 정확한 모델 파일, 추론 엔진, 문맥 길이와 동시 실행 수를 고정해 평가하는 편이 좋다. 실제 개발 작업에서의 완료율, 응답 시간, 메모리 사용량과 실패한 작업의 재시도 비용까지 측정하면 단순한 점수표보다 도입에 유용한 판단을 내릴 수 있다.

## 출처

- [OpenEvals 공개 인덱스 원본](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard/raw/main/index.json)
- [평가 방법](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard/blob/main/methodology.html)
- [Ora Computing 공식 모델 카드](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF)
- [발견 경로: Niels Rogge의 공개 X 게시물](https://x.com/NielsRogge/status/2137122103123972319)
