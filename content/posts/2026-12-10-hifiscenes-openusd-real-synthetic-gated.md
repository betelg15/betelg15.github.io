---
title: "HiFiScenes: 실내 스캔을 편집 가능한 로봇 시뮬레이션 장면으로"
date: 2026-12-10T23:40:00+09:00
slug: "hifiscenes-openusd-real-synthetic-gated"
description: "HiFiScenes가 공개한 OpenUSD 장면 구성과 데이터 다운로드 조건을 살펴봅니다."
tags: ["로봇","OpenUSD","시뮬레이션"]
---

InSpatio와 Kosmo가 12월 10일 HiFiScenes를 발표했습니다. 둘러보는 데 그치는 3D 스캔과 달리, 실내 장면과 개별 물체를 나눠 표현해 로봇의 이동이나 물체 재배치 과제를 꾸릴 수 있게 만든 데이터입니다.

## 실제 촬영과 생성 장면은 어떻게 다른가

**HiFiScenes-Real**은 실제 실내에서 따로 모델링한 물체를 관측 위치에 다시 놓습니다. **HiFiScenes-Syn**은 배치와 물체 위치를 바꿀 수 있는 생성 장면으로, 주거·판매·물류·제조 등 여러 환경을 대상으로 합니다. 발표에서 언급한 실제 촬영 200개 이상과 생성 200개는 기술 보고서에서 분석한 범위입니다. 지금 내려받을 수 있는 파일 수를 뜻하지는 않습니다.

데이터 카드의 배포 단위는 장면별 ZIP입니다. OpenUSD 장면, 물체 위치 메타데이터, 텍스처 등을 담고, 실제 촬영 장면에는 원본 Gaussian Splatting 데이터도 포함하는 구조입니다. Isaac Sim에서 물체를 옮기는 과제를 만들려면 장면이 사실적으로 보이는지와 별개로 단위와 축, 물체별 충돌·물리 설정을 먼저 확인해야 합니다.

## 지금 접근할 수 있는 범위

공개 데이터 카드는 읽을 수 있지만 파일 다운로드는 접근 요청이 필요합니다. 소속·사용 목적을 제출하고 라이선스 및 이용 조건에 동의해야 하며, 카드에는 아직 데이터를 정리하고 업로드 중이라고 적혀 있습니다. 모든 장면을 즉시 받을 수 있거나 상업적으로 자유롭게 재사용할 수 있다고 보면 안 됩니다.

출처: [공식 프로젝트](https://dataset.inspatio.com/) · [기술 보고서](https://dataset.inspatio.com/paper.html) · [공식 데이터 카드와 접근 조건](https://huggingface.co/datasets/inspatio/HiFiScenes) · [공식 X 발표](https://x.com/InSpatio_AI/status/2131003501773758559)
