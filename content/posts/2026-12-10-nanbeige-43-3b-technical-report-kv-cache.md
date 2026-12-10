---
title: "Nanbeige4.3-3B 기술 보고서 공개: 모델 파일 크기와 KV 캐시는 별개"
date: 2026-12-10T16:42:05+09:00
slug: "nanbeige-43-3b-technical-report-kv-cache"
tags: ["Nanbeige", "로컬 AI", "GGUF", "KV 캐시"]
draft: false
---

Nanbeige가 12월 10일 **Nanbeige4.3-3B 기술 보고서**를 Hugging Face에 공개했다. 이번 공개물은 이미 배포한 3B 모델의 보고서이며 새 가중치 발표는 아니다. 모델 카드에는 CodeBuddy Code, DeepSeek Harness, Claude Code 등 에이전트가 도구를 사용하는 여러 실행 환경에서의 평가가 실렸다. 공개 점수는 각 테스트의 결과이지, 다른 도구 설정이나 한국어 업무에서도 같은 결과가 나온다는 보장은 아니다.

## 2.60 GiB는 가중치 파일 크기다

공식 GGUF 저장소에 따르면 Q4_K_M 가중치는 2.60 GiB, Q6_K는 3.47 GiB다. 그러나 실제 실행에는 가중치 외에 대화와 도구 응답을 이어 쓰기 위한 **KV 캐시**와 런타임 메모리가 더 필요하다. 기본 KV 캐시는 FP16이다. 저장소는 긴 문맥이나 메모리가 부족할 때 캐시 양자화를 별도 설정으로 제시하고, Q4_K_M에는 K와 V에 각각 q5_1, Q6_K에는 K에 q8_0, V에 q5_1 조합을 안내한다. 같은 4비트 가중치라도 캐시 설정과 문서 길이에 따라 필요한 메모리가 달라진다.

로컬에서 평가한다면 두 파일을 같은 프로그램과 프롬프트에서 비교하고, 짧은 입력과 여러 문서를 포함한 입력에서 메모리 최고치와 첫 응답 시간, 도구 호출 성공률을 함께 기록하는 편이 좋다. 개발팀은 후속 4.4에서 KV 캐시 문제를 다루고 비전 기능을 넣겠다고 예고했지만, 이번에 공개된 4.3 보고서나 모델에서 그 개선이 제공되는 것은 아니다.

- [Nanbeige4.3-3B 공식 기술 보고서](https://huggingface.co/Nanbeige/Nanbeige4.3-3B/blob/main/report.pdf)
- [공식 모델 카드와 실행 환경별 평가](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)
- [공식 GGUF 파일과 캐시 설정](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)
- [Nanbeige 보고서 공개 및 후속 모델 예고](https://x.com/nanbeige/status/2130917714227290186)
