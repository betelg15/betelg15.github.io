---
title: "Navier Prism의 CAD 작업 흐름: PDF 도면을 STEP 모델과 대조한다"
slug: "navier-prism-cad-pdf-drawing-to-step"
date: 2026-12-11T04:30:00+09:00
draft: false
tags: ["CAD","Navier Prism","AI 에이전트"]
summary: "제작사가 PDF 도면에서 STEP 모델을 만들고 대조하는 기능을 소개했다. 대조가 제조 적합성을 보증하지는 않는다."
---

Navier AI가 12월 10일 Prism에서 부품·조립품을 설명해 CAD 모델을 만들거나, PDF 도면을 입력해 도면과 대조한 STEP 파일을 얻는 작업 흐름을 소개했다. 자연어 기반 CAD 자체는 앞서 공개된 기능이다. 이번 발표의 구체적인 초점은 도면과 모델을 같이 다루고, 설계를 변경할 때 두 산출물을 함께 업데이트하는 데 있다.

도면을 자동으로 대조했다는 설명이 공차와 재료, 표면 처리까지 제조 기준을 모두 충족한다는 뜻은 아니다. 예를 들어 단순한 책상 브래킷으로 시험한다면 단위, 홀 중심 간 거리, 두께처럼 직접 확인할 수 있는 값을 정해 원본 도면과 다시 비교하는 게 좋다. PDF 수정 이력과 STEP 내보내기 버전도 함께 남겨야 이전 모델을 잘못 넘기는 일을 줄일 수 있다.

Prism은 데스크톱 엔지니어링 도구이고, 공개 문서는 프로젝트 파일에 모델 생성 스크립트를 남길 수 있다고 설명한다. 발표는 모든 형식의 스캔 도면 지원이나 치수 인식 정확도를 수치로 제시하지 않았다. 작업 결과는 초안과 검토 자료로 보는 게 적절하다.

출처: [Navier AI 이번 발표](https://x.com/NavierAI/status/2131096167111172330), [Prism 제품 페이지](https://navier.ai/prism), [Prism 에이전트 문서](https://docs.navier.ai/prism/agent/overview).
