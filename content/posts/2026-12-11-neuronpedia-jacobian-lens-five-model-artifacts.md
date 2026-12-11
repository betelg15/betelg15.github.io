---
title: "Neuronpedia, Mistral·Gemma·Qwen·Llama용 해석 렌즈를 추가했다"
date: 2026-12-11T14:50:00+09:00
draft: false
tags: ["LLM", "모델 해석", "Neuronpedia"]
summary: "모델의 중간 상태를 토큰 후보로 읽는 사전 계산 파일이다. 모델마다 제공하는 렌즈와 사용 조건이 다르다."
---

Neuronpedia의 Hugging Face 저장소에 12월 11일 공개 확인한 모델 해석 파일 5건이 병합됐다. Mistral Small 3.1 24B에는 Jacobian·J++·R-Lens 세 가지, Gemma 3 27B에는 J++, Qwen3.5 27B에는 J++와 R-Lens, Qwen3.5 9B와 Llama 3.3 70B에는 R-Lens가 추가됐다. 실행 성능을 높이는 양자화 가중치나 새 언어 모델이 아니라, 모델 내부 층의 활성값에서 어떤 다음 토큰 후보가 강하게 드러나는지 근사하는 분석 도구다.

모델과 층에 맞는 렌즈를 써야 한다. 병합 설명은 일부 64개 WikiText-103 프롬프트로 맞춘 파일과 Mistral의 1,000개 프롬프트 작업을 구분한다. 토큰 점수는 근사값이며 모델이 특정 답을 낸 실제 인과 경로나 모델 간 설명 정확도를 보장하지 않는다. 배포 파일의 라이선스는 혼합되어 있으며 Llama·Gemma 약관과 각 폴더의 공지를 확인해야 한다.

출처: [모델 카드](https://huggingface.co/neuronpedia/jacobian-lens) · [Mistral 변경](https://huggingface.co/neuronpedia/jacobian-lens/discussions/9) · [Gemma 변경](https://huggingface.co/neuronpedia/jacobian-lens/discussions/11) · [Qwen 변경](https://huggingface.co/neuronpedia/jacobian-lens/discussions/13) · [Llama 변경](https://huggingface.co/neuronpedia/jacobian-lens/discussions/14) · [Qwen 9B 변경](https://huggingface.co/neuronpedia/jacobian-lens/discussions/15)
