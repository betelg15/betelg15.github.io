---
title: "Open Cascade 공개: Gemma 4 31B와 별도 음성 모델을 묶은 로컬 대화 스택"
date: 2026-12-12T05:31:00+09:00
tags: ["음성 AI","Gemma","로컬 추론"]
summary: "GGUF Q4_K_M은 18.7GB지만, 대화 모델을 싣는 것과 음성까지 전부 로컬로 실행하는 것은 다르다."
draft: false
---

ego‑ai가 Gemma 4 31B Persona Voice 가중치와 대화용 Open Cascade를 공개했다. 단일 네이티브 음성 모델이 아니라 **LiveKit 세션, NVIDIA Parakeet 음성 인식, Gemma 텍스트 응답, Breeze TTS 2 음성 합성**을 연결한 구조다. GGUF는 가운데 대화 모델에 해당한다.

## 하드웨어와 라이선스

제작사 모델 카드의 Q4_K_M 파일은 **18.7GB**이며, llama.cpp에서 컨텍스트 16k로 대화 모델만 실행했을 때 GPU 메모리 피크는 **20.6GiB**였다. 24GB 카드에서 모든 음성 단계를 포함한 통화를 측정한 결과는 공개 자료에서 확인되지 않았다. 코드 저장소에는 A40 48GB 통화 측정과 Apple Silicon 경로가 따로 정리돼 있다.

저장소와 대화 모델은 Apache 2.0이지만 기본 음성 합성기 **Breeze TTS 2는 연구·비상업용**이라고 안내한다. 상업적 사용을 검토한다면 음성 합성기와 인식기 등 각 부품의 조건을 별도로 확인해야 한다. 특정 호스팅 기능을 켜면 음성이 기기 밖으로 나가는지도 별도로 확인해야 한다.

자체 서비스에서는 텍스트 첫 토큰뿐 아니라 사용자 발화 종료부터 첫 응답 음성까지의 지연과 중간 발화 끼어들기 처리를 함께 측정하는 편이 좋다. 이 공개는 GPT‑Live 가중치가 풀렸거나 같은 품질이라는 뜻이 아니다.

- [Open Cascade 공식 저장소](https://github.com/egotv/open-cascade)
- [Gemma 4 31B Persona Voice GGUF 모델 카드](https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF)
