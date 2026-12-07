---
title: "코딩 에이전트에 도구를 덜 주면? Microsoft Freehand의 실험"
date: 2026-12-08
time: "08:33"
slug: microsoft-freehand-preview
tags: [AI, 코딩 에이전트, 오픈소스]
summary: "Microsoft Freehand 프리뷰는 같은 AI 모델에 더 적은 도구를 줬을 때 성능과 비용이 어떻게 달라지는지 비교한다."
---

Microsoft Research와 공동 연구진의 **Freehand**는 새 AI 모델이 아니라 기존 모델의 작업을 실행하고 기록하는 환경이다. 논문은 12월 1일 공개됐고, GitHub에는 12월 6일 v0.1.3 프리뷰가 올라왔다.

## 무엇이 달라졌나

Freehand는 Bash 도구 하나, 모델이 스스로 정리할 수 있는 작업 기록, 사용량·비용·시간 표시를 제공한다. 실행 환경이 작업 순서나 기록을 압축할 시점을 일률적으로 정하지 않는 것이 핵심이다.

## 팩트체크: 비용 49% 감소는 어떤 결과인가

연구진이 평가한 성능 상위 모델의 11개 비교 조건에서 Freehand는 같은 모델의 공식 실행 도구보다 평균 5.1점 높았고, 모델 정가로 계산한 과제당 비용은 평균 49% 낮았다. 별도로 시험한 성능 하위 모델에서는 공식 실행 도구의 점수가 더 높았다. 연구진이 보고한 평가 결과이며, 모든 모델에 일반화하거나 실제 운영 비용을 예측할 수는 없다.

## 개발자가 볼 점

도구를 추가하기 전에 어떤 작업 절차가 모델을 돕고 어떤 절차가 오히려 제약하는지 비교해 볼 만하다. 다만 벤치마크 성능과 권한 통제는 별개다. Freehand는 알파 버전이고 내장 샌드박스가 없으므로 운영 저장소나 자격증명에 접근하도록 맡길 단계는 아니다.

## 1차 출처

- [연구 논문](https://arxiv.org/abs/2612.02442)
- [프로젝트 설명과 벤치마크](https://microsoft.github.io/FreeHand/)
- [공식 저장소](https://github.com/microsoft/FreeHand) 및 [릴리스](https://github.com/microsoft/FreeHand/releases)
