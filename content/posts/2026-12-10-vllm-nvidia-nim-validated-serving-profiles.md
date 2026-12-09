---
title: "vLLM·NVIDIA, 오픈 모델 추론 설정이 NIM 배포 프로필이 되는 과정 공개"
date: 2026-12-10T08:40:01+09:00
slug: vllm-nvidia-nim-validated-serving-profiles
tags: ["vLLM", "NVIDIA NIM", "추론"]
draft: false
---

vLLM과 NVIDIA가 **커뮤니티의 서빙 레시피를 모델·GPU 조합별로 검증된 NIM 배포 프로필로 만드는 과정**을 공동 글에서 설명했습니다. 새 모델 발표가 아니라 이미 운영 중인 추론 스택의 기술 공개입니다. vLLM 프로젝트는 오픈 모델 30종 이상과 GPU 제품 20종 이상을 대상으로 100개 넘는 구성을 검증했다고 밝혔습니다. 모든 모델이 모든 GPU에서 지원된다는 뜻은 아닙니다.

### 레시피와 NIM 프로필의 차이

vLLM 레시피는 특정 모델과 GPU에서 사용할 양자화 방식, 병렬 처리, 컨텍스트 길이 등을 정리한 실행 설정입니다. NIM은 이 레시피를 엔진 기본값·기존 프로필과 함께 출발점으로 삼아 조합을 튜닝한 뒤, 호환되는 모델과 GPU에서 바로 쓸 수 있는 검증된 프로필로 제공합니다. 이 과정에서 확인한 개선 사항은 vLLM에도 반영됩니다.

단일 서버와 여러 노드에 걸친 서빙은 배포 방식이 다릅니다. 여러 노드로 확장할 때는 NVIDIA Dynamo로 Kubernetes의 vLLM 작업자를 배치할 수 있습니다. 배포 전에는 [NIM 지원 매트릭스](https://docs.nvidia.com/nim/large-language-models/reference/support-matrix/)에서 모델과 GPU의 조합을 확인하고, 대화형 서비스라면 첫 토큰까지 걸리는 시간, 배치 작업이라면 처리량을 따로 측정하는 게 좋습니다.

출처: [vLLM·NVIDIA 공동 기술 글](https://vllm.ai/blog/2026-12-09-vllm-nvidia-nim-open-model-inference) · [vLLM Recipes](https://recipes.vllm.ai/)
