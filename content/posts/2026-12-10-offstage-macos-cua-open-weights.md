---
title: "Offstage, macOS 화면 조작용 모델 3종의 가중치 공개"
date: 2026-12-10T11:00:15+09:00
slug: offstage-macos-cua-open-weights
tags: ["Offstage","macOS","MLX"]
draft: false
---

Offstage가 macOS 화면을 보고 클릭할 위치를 찾는 모델 3종의 가중치를 공개했다. [개발팀 설명](https://offstage.cloud/blog/open-weight-macos-cua-2026)에 따르면 9.4B 모델은 Offstage의 클라우드 GUI 샌드박스에 적용됐고, 나머지 두 모델은 화면 요소의 위치를 찾는 데 초점을 맞췄다.

## 모델별로 무엇이 다른가

[9.4B 모델 카드](https://huggingface.co/exla-ai/offstage-macos-agent-9b-mlx-8bit)는 Apache 2.0 라이선스와 10.4GB의 8비트 MLX 가중치를 명시한다. Retina 화면에서 클릭할 위치를 찾는 데 특화한 4.4B 모델은 약 4.8GB이며, 5K 화면의 전문 앱에 초점을 맞춘 8.8B 모델은 약 9.2GB다. 개발팀 문서에는 두 모델 모두 MIT로 표기돼 있다. 이 숫자는 가중치 용량이지 앱·화면·컨텍스트까지 포함한 전체 메모리 사용량은 아니다.

## 672ms는 작업 전체 시간이 아니다

개발팀은 M5 Max 36GB에서 9.4B 모델이 macOS-Ground-27 클릭 위치 평가에서 95.89%를 기록하고, 위치를 찾는 데 672ms가 걸렸다고 보고했다. 정해진 화면에서 대상 위치를 찾는 성적이지 여러 앱을 오가는 업무 전체의 성공률이나 소요 시간은 아니다. 기존 에이전트에 붙인다면 화면 위치를 찾는 모델과 작업 순서를 정하는 모델을 나눠 각각의 지연과 실패를 측정하는 편이 유용하다.
