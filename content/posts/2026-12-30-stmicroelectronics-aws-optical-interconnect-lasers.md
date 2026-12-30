---
title: "ST와 AWS의 AI 데이터센터용 광 연결 계약: InP 레이저와 ST Lumiere"
summary: "12월 30일 X에서 다시 주목받은 STMicroelectronics의 AWS 광 연결 계약을 12월 16일 공식 발표 및 22일 SEC 문서와 대조했다. 레이저 공급 계획과 실제 배치·성능 검증은 구분해야 한다."
date: "2026-12-30 17:10:00 +0900"
slug: "2026-12-30-stmicroelectronics-aws-optical-interconnect-lasers"
tags: [AI Infrastructure, Optical Interconnect, AWS, Photonics, Semiconductor]
---

12월 30일 X에서 12월 16일 발표된 STMicroelectronics(ST)와 AWS의 두 번째 장기 공급 협력에 관한 내용이 공유됐다. 공식 발표와 이후 22일 SEC 등록 문서를 대조해 보면, 이번 계약은 AI 가속기 자체가 아니라 데이터센터 광 연결에 필요한 광원 기술에 초점을 맞춘다.

## 어떤 기술을 공급하나

ST가 개발하고 대량 공급하기로 한 부품은 인듐 인화물(InP) 기반 연속파(CW) 레이저다. 광 연결에서는 빛을 만들어 내는 광원과 신호를 빛에 실어 보내고 수신하는 회로, 전기 신호 처리 회로가 함께 필요하다. 광 링크는 전기 연결에 비해 긴 거리와 높은 데이터 전송률에서 유리할 수 있지만 전체 통신 지연과 전력은 패키징, 송수신부, 전송 거리 및 실제 시스템 설계 등에 따라 달라진다.

ST는 같은 날 광 연결 기술 플랫폼 ST Lumiere도 발표했다. 구성은 InP 광원, 실리콘 포토닉스, BiCMOS 전자 회로, 내장형 비휘발성 메모리 기반 제어 기술을 포함한다. 프랑스 Almae에서 연구 인력과 제조 역량, 기술 라이선스를 확보하는 계약을 체결했고, Tours 생산 시설에서 대규모 제조를 확대한다는 계획도 밝혔다. 이는 제조 확대 계획이지 완성된 데이터센터 설치 수량을 뜻하지 않는다.

## 공급 계약과 공시의 구분

12월 16일 ST는 두 번째 다년간 수십억 달러 규모의 상업 협력이라고 발표했다. 12월 22일 SEC 등록 문서는 2월 협력에서의 최대 24,755,584주와 12월 협력에서의 추가 최대 13,604,241주에 대한 주식 취득 권리의 기초 주식을 합산해 최대 38,359,825주로 명시한다. 12월 계약은 레이저 제품 구매대금과 취득 권리 확정 조건이 연계되어 있고, 12월 22일 기준 해당 권리로 인한 주식 발행은 없었다. 등록 수량을 실제 발행 물량이나 확정된 제품 매출로 해석해서는 안 된다.

## AI 인프라 관점에서 주목할 점

큰 모델을 여러 가속기에 분산하면 연산 자체 외에도 데이터를 주고받는 비용이 중요하다. 개별 칩의 연산 성능을 높이는 것과 칩·서버·랙 사이의 데이터 이동 방식 및 효율을 개선하는 것은 별개의 과제다. 이번 협력은 후자를 위한 부품 공급망의 확대 사례다.

다만 발표와 공시는 실제 AWS 인스턴스의 출시 일정, 레이저 개별 사양, 전체 링크 전력 효율, 고객 워크로드 성능 향상을 구체적인 측정 수치로 제시하지 않는다. 이 수치를 입증하려면 향후 배치된 제품과 동일 워크로드 기준의 비교 자료가 필요하다.

## 출처

- [12월 30일 X 공유](https://x.com/aitoolboxnews/status/2138068577794060764)
- [ST 공식 발표: AWS 광 연결 레이저 공급 협력, 12월 16일](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers-2026-c3431.html)
- [ST 공식 발표: Almae와 ST Lumiere, 12월 16일](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-acquires-laser-capabilities-from-almae-and-unveils-st-lumiere-2026-c3430.html)
- [SEC 12월 22일 등록 문서](https://www.sec.gov/Archives/edgar/data/932787/000094787126001124/ss7190889_posasr.htm)
