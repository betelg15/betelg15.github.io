---
title: "AMD 로컬 AI 강좌: Lemonade 모델 서버에서 GAIA 에이전트까지"
slug: amd-ai-academy-local-agents-lemonade-gaia-series
date: 2026-12-11T08:30:00+09:00
draft: false
tags: ["Local AI","AMD","Lemonade","GAIA"]
summary: "세 실습이 다루는 모델 실행·도구 호출을 정리하고 로컬 추론과 오프라인 사용을 구분했다."
---

AMD가 12월 9일 [AI Academy 로컬 AI 시리즈](https://www.amd.com/en/developer/resources/technical-articles/2026/new-local-ai-learning-series.html)를 공개했다. 15~20분 분량으로 안내된 실습 세 편은 로컬 모델로 코딩 도구 구동, 모델 서버 구성, 도구를 호출하는 에이전트 제작 순서로 이어진다.

첫 편은 Claude Code가 Lemonade의 로컬 모델에 요청을 보내는 구성, 두 번째는 Lemonade로 텍스트·이미지·음성 모델을 제공하는 방식이다. 세 번째는 GAIA에서 Python 함수를 도구로 연결해 이메일이나 문서 검색에 쓰는 흐름을 보여준다. 강좌 접속에는 AMD Developer Program 가입 또는 로그인이 안내돼 있다.

**추론이 로컬이라는 말과 전체 작업이 오프라인이라는 말은 다르다.** 모델 파일을 처음 받거나 에이전트가 웹 검색·메일에 접근하면 해당 동작에는 네트워크가 필요하다. 외부 서비스에 접근하지 않는 실습을 원하면 모델을 내려받은 뒤 샘플 문서와 읽기 전용 로컬 함수만 연결하는 편이 낫다. AMD가 예로 든 Ryzen AI 구성의 속도나 CPU·GPU·NPU 지원 범위를 다른 장비에 그대로 적용할 수는 없다.
