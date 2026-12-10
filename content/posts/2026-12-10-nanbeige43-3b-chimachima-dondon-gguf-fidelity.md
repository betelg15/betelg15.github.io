---
title: "Nanbeige4.3-3B 양자화 공개: 2.5GB 파일과 긴 문맥 메모리는 별개"
date: 2026-12-10T19:30:00+09:00
slug: "nanbeige43-3b-chimachima-dondon-gguf-fidelity"
draft: false
tags: ["로컬 AI", "양자화", "GGUF"]
summary: "Kaitchup이 Nanbeige4.3-3B의 두 양자화 계열을 공개했습니다. 일부 파일은 더 큰 공식 GGUF보다 원본 출력 분포에 근접했지만 모델 파일 크기로 긴 문맥의 메모리를 알 수는 없습니다."
---

Kaitchup이 Nanbeige4.3-3B용 **chimachima**와 **dondon** 양자화 파일을 공개했습니다. 앞서 나온 kaiLLM 실행 엔진의 속도 비교와는 달리, 이번에는 **가중치 파일 크기를 줄였을 때 원본 모델의 다음 토큰 예측을 얼마나 잘 보존하는지**를 비교했습니다.

### 2.5GB 파일이 앞선 항목

모델 카드의 미사용 평가 데이터에서 2.49GB chimachima Q4_K_S와 2.50GB dondon Q4_K_S는 비교 대상인 2.79GB 공식 Q4_K_M보다 KL@10이 낮고 EAR@10이 높았습니다. 이 두 지표는 원본과 예측이 얼마나 가까운지를 보여줍니다. 같은 설정에서 원본과 비슷했다는 의미이지, 코딩·한국어 품질이나 실제 처리 속도까지 더 좋다는 뜻은 아닙니다.

### 로컬에선 파일 외에 캐시도 봐야 합니다

모델 카드에 따르면 dondon은 표준 GGUF라 llama.cpp와 kaiLLM을 지원합니다. chimachima는 프로젝트가 문서화한 kaiLLM 호환 조건을 따로 확인해야 합니다. 또한 가중치 파일이 2.5GB라고 해서 필요한 실행 메모리도 2.5GB인 것은 아닙니다. 특히 대화가 길어지면 과거 토큰 정보를 저장하는 KV 캐시가 커집니다. 짧은 요청이 잘 돌아가더라도 실제로 사용할 문맥 길이에서 메모리와 지연을 따로 확인하는 편이 안전합니다.

출처: [chimachima 모델 카드와 비교표](https://huggingface.co/kaitchup/Nanbeige4.3-3B-chimachima-kaiPTQ), [dondon 모델 카드](https://huggingface.co/kaitchup/Nanbeige4.3-3B-dondon-GGUF).
