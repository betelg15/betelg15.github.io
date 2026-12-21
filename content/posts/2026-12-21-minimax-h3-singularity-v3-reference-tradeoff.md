---
title: "MiniMax H3 Singularity V3: 동작 점수는 올랐지만 참조 일관성은 낮았다"
date: 2026-12-21 22:00:00 +0900
slug: "2026-12-21-minimax-h3-singularity-v3-reference-tradeoff"
tags: ["MiniMax H3", "영상 생성", "모델 평가"]
summary: "Dataify Research가 공개한 커뮤니티 체크포인트의 6쌍 비교에서 동작과 영상 미감은 개선됐지만 참조 일관성 점수는 떨어졌다."
---

Dataify Research가 [MiniMax H3 Singularity V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3)를 공개했다. MiniMax가 낸 새 공식 모델이 아니라, 이미지와 오디오를 참조해 영상을 만드는 H3 계열을 바탕으로 조정한 커뮤니티 체크포인트다. 제작자는 빠른 동작과 카메라 이동, 중·원거리 인물의 얼굴과 움직이는 윤곽을 개선 대상으로 삼았다.

## 무엇이 개선됐고 무엇이 떨어졌나

제작자가 준비한 6쌍을 Gemini 4 Hydrogen으로 평가한 결과, 기본 ref2va 대비 V3가 4쌍에서 앞섰고 2쌍에서 비겼다. 항목별로는 동작 품질이 0.58점 높았지만 참조 일관성은 3.42점에서 3.00점으로 떨어졌다. 원거리 얼굴 왜곡 개선을 독립적으로 입증한 시험은 아니다. 영상 쌍이 적고, 평가자도 단일 모델이어서 이 수치를 다른 영상과 프롬프트에 그대로 적용할 수 없다.

## 실제 제작에서 볼 것

같은 캐릭터를 여러 장면에 이어 쓰는 팀이라면, 화려한 카메라 동선보다 먼 화면에서 얼굴과 옷의 특징이 컷 사이에 얼마나 유지되는지 먼저 비교할 만하다. 짧은 단일 컷과 인물이 재등장하는 다중 컷을 나눠 같은 입력으로 기본 모델과 V3를 대조하면 움직임의 이득과 캐릭터 유지 비용을 분리해서 볼 수 있다. 제작자는 가중치 사용과 재배포에 [MiniMax H3 이용 조건](https://huggingface.co/MiniMaxAI/MiniMax-H3)이 적용된다고 명시했다.
