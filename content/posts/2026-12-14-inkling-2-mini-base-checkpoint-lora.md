---
title: "Inkling 2 Mini Base 공개: 챗봇이 아닌 LoRA 실험용 체크포인트"
date: 2026-12-14 13:20:00 +0900
tags: ["오픈 가중치", "LoRA", "로컬 LLM"]
summary: "Thinking Machines Lab이 후학습 전 가중치를 Apache 2.0으로 공개했다. 기존 Mini와 입력 방식이 다르고, 로컬 추론은 VRAM 32GB 이상을 권장한다."
---

Thinking Machines Lab이 12월 11일 Inkling 2 Mini의 기반 체크포인트를 별도로 공개했다. 기존 Mini는 대화 형식으로 지시를 받아 답하는 모델이다. 이번 Base는 대화 템플릿 없이 입력 텍스트를 이어 쓴다. 예를 들어 질문만 주면 답변 대신 비슷한 질문을 더 생성할 수도 있다. 기존 챗봇의 모델 ID만 바꿔 끼울 새 버전은 아니다.

## Base에 남아 있는 학습

Base는 지도 미세조정이나 강화학습으로 챗봇의 응답 형식을 가르치기 전 체크포인트다. 그렇다고 사전학습 직후의 가중치를 그대로 공개한 것은 아니다. 개발사는 전문가 일부를 제거한 뒤 더 큰 내부 모델에서 지식을 증류해 성능을 회복하는 단계를 거쳤다고 밝혔다. 후학습이 행동을 어떻게 바꾸는지 비교할 때는 이 출발점을 함께 기록해야 한다.

## 로컬과 Tinker를 고르는 기준

Hugging Face에 공개된 가중치는 Apache 2.0이며, 배포 파일은 NVFP4와 MXFP8을 섞은 약 20GB 체크포인트다. 모델 카드는 DGX Spark를 지원 환경으로 들고, 다른 GPU에서는 VRAM 32GB 이상을 권장한다. 총 264억 파라미터 중 토큰당 활성 규모는 세 번의 반복 계산을 합쳐 54억이지만, 이 수치로 16GB GPU에 원본이 들어간다고 볼 수는 없다. 실행 메모리는 가중치 형식, 런타임, 문맥 길이에도 좌우된다.

로컬 배포 자체를 검증하려는 게 아니라면, Tinker에서 원시 텍스트 완성과 LoRA 미세조정을 시험할 수 있다. 예를 들어 같은 평가 문장으로 Base와 LoRA 적용본을 비교해 출력 형식과 실패 사례를 따로 기록하면, 모델 크기가 아닌 후학습의 효과를 관찰하기 좋다. 개발사 역시 이 Base를 별도 검증 없이 사용자용 챗봇에 배포하는 용도로 권하지 않는다.

출처: [Thinking Machines Lab 공식 발표](https://thinkingmachines.ai/news/inkling-2-mini-base/) · [공식 모델 카드 및 가중치](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)
