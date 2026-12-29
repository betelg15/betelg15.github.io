---
title: "Frore와 Broadcom, 3kW 이상 AI 가속기용 LiquidJet 냉각판 공동 설계"
summary: "12월 28~29일 발표에서 3kW 이상 XPU의 국부 열유속 대응 설계를 공개했다. 냉각판 열저항, 전력 효율 주장, 별도 GPU 시험의 차이를 구분한다."
date: "2026-12-30 00:40:00 +0900"
slug: "2026-12-30-frore-broadcom-liquidjet-xpu-cooling"
tags: ["AI", "데이터센터", "Broadcom", "냉각", "LiquidJet"]
---

AI 가속기의 소비전력이 수 kW 수준으로 올라가면서 연산 성능뿐 아니라 이를 지속적으로 유지할 수 있는 냉각이 중요해졌다. Frore Systems는 2026년 12월 28일자로 Broadcom의 차세대 3.5D XDSiP AI 가속기에 대응하는 LiquidJet 액체 냉각판을 공동 설계했다고 발표했다. 같은 회사의 배포 보도자료는 12월 29일자로 게시됐다.

## 발표에서 확인된 수치

| 항목 | 회사 발표 |
|---|---:|
| 대상 XPU 전력 | 3,000W 초과 |
| 연산 다이 핫스폿 열유속 | 400W/cm² 초과 |
| HBM 열유속 | 100W/cm² 초과 |
| 최대 냉각판 온도 기준 열저항 | 0.0079°C/W |

전력 W는 전체 전력 규모이고 W/cm²는 특정 면적에 집중되는 열의 크기다. 후자는 칩 전체를 일률적으로 식히는 것만으로는 부족할 수 있음을 보여준다. 열저항은 특정 조건에서 열 전달에 필요한 온도 차를 나타내는 지표로, 칩 접합부의 절대 온도나 데이터센터 전체 냉각 효율과 동일하지 않다.

## 칩별 맞춤형 열 설계

Frore는 금속에 반도체 제조 공정을 응용해 냉각판 내부의 입체 유로를 형성하고 칩의 열 분포에 맞춰 냉각을 집중하는 접근을 설명한다. 일반적인 냉각판 대비 칩 내부의 불균일한 열 분포에 대응하는 것이 설계 목표다. Broadcom의 AI 시스템 개발 책임자도 반도체 설계, 패키징, 전력 공급과 열 관리가 함께 고려돼야 한다고 설명했다.

## 성능 주장과 검증 범위

Frore는 자사 냉각판 기술이 와트당 AI 토큰 수를 최대 25% 개선할 수 있다고 주장한다. 이는 모든 Broadcom 가속기에서 확보된 수치로 확인된 것이 아니다. [CES 2027 혁신상 공식 페이지](https://www.ces.tech/ces-innovation-awards/2027/liquidjet-by-frore-systems/)에는 별도 NVIDIA Blackwell Ultra에서 Foxconn이 수행한 시험으로 기준 냉각판 대비 약 6°C의 온도 감소와 약 10%의 와트당 토큰 개선이 기재돼 있다. 다만 상세 원시 측정값이나 시험 조건은 해당 페이지에 공개돼 있지 않다. 두 수치를 같은 XPU의 결과로 혼동하지 않아야 한다.

## 인프라 운영에서 볼 지점

대규모 추론 시스템에서는 토큰 처리량뿐 아니라 전력, 냉각에 필요한 펌프 에너지, 장시간 성능 유지, 유지보수와 전체 랙 구성까지 함께 살펴야 한다. 새 냉각판은 그중 열 관리에 대한 기술적 접근이다. 공급 일정, 가격, 실제 대규모 설치 수량은 이번 공개 자료로 확인할 수 없다. Frore는 CES 2027(1월 6~9일)에 관련 제품 시연을 예고했다.

## 출처

- [Frore Systems 공식 발표 (12월 28일)](https://www.froresystems.com/cn/media-room/frore-systems-collaborates-with-broadcom-to-deliver-liquidjet-to-cool-next-generation-3-5d-ai-xpus)
- [회사 배포 보도자료 (12월 29일)](https://ces.vporoom.com/2026-12-29-Frore-Systems-Collaborates-with-Broadcom-to-Deliver-LiquidJet-to-Cool-Next-Generation-3-5D-AI-XPUs)
- [CES 2027 LiquidJet 혁신상](https://www.ces.tech/ces-innovation-awards/2027/liquidjet-by-frore-systems/)
- [X 소개 글](https://x.com/fulllleverage/status/2137897475902177607)
