---
title: "상하이 AI연구소 Sage-Evolve-35B 공개: 모델과 평가 문제를 함께 갱신하는 후학습"
date: 2026-12-10T16:52:20+09:00
slug: "sage-evolve-35b-adaptive-post-training"
tags: ["Sage Evolve","MoE","후학습","모델 평가"]
draft: false
---

상하이 AI연구소가 Sage-Evolve-35B 가중치와 Sage Evolve 1.0 후학습 프레임워크를 공개했다. 전체 350억 파라미터 중 토큰당 약 30억 개가 활성화되는 MoE 언어 모델이다. 토큰당 활성 파라미터 수는 연산량을 설명하는 숫자이지, 30억 파라미터 모델만큼의 메모리로 전체 가중치를 적재할 수 있다는 뜻은 아니다.

공개 자료에서 눈여겨볼 부분은 **평가를 훈련과 분리**한 점이다. 연구 에이전트가 부족한 능력을 진단하고 학습 자료를 만들어 후학습을 돌린다. 개선이 정체되면 별도 평가 쪽에서 과제 범위와 난도를 조정한다. 평가 문항과 채점 세부 사항은 학습 시스템에 노출하지 않는 방식이라고 연구소는 설명했다.

공식 모델 카드의 자체 평가에서 LongBench v2는 66.00점으로 Qwen3.5-35B-A3B의 58.05점보다 높았다. 한편 LiveCodeBench v6에서는 86.86점으로 GLM-5.3-Flash와 DeepSeek V4.1 Flash(각 88.00점)보다 낮았다. 전체 모델보다 우월하다고 볼 수 없고, 전체 기술 보고서도 아직 예고 상태다. 가중치 저장소는 MIT 라이선스를 표시한다. 도입 검토라면 업무 문서로 별도 홀드아웃을 만들고 긴 문맥에서의 정확도와 실제 메모리 비용을 같이 측정하는 편이 좋다.

- [공식 모델 카드·가중치](https://huggingface.co/internlm/Sage-Evolve-35B)
- [Sage Evolve 프로젝트](https://github.com/InternLM/Sage-Evolve)
- [연구팀 발표](https://x.com/sageai_official/status/2130905997782999334)
