---
title: "AMD Developer Cloud의 MI300X 192GB와 100달러 크레딧: 무료 이용의 조건"
summary: "AMD의 12월 18일 ModelScope 모델 배포 가이드와 공식 FAQ를 대조했다. 192GB GPU의 클라우드 이용과 장비 제공은 다르며, 크레딧 범위와 만료·과금 조건을 확인해야 한다."
date: "2026-12-28 18:10:00 +0900"
slug: "2026-12-28-amd-developer-cloud-mi300x-credit-conditions"
tags: ["AI", "AMD", "ROCm", "GPU", "Cloud"]
---

## 팩트 체크

[X에서 소개된 AMD 개발자 클라우드](https://x.com/nmyx888/status/2137454583030948053)의 192GB GPU와 100달러 혜택을 [AMD 공식 안내](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html)에서 확인했다. MI300X 한 장의 GPU 메모리는 192GB이며, 개발자가 클라우드에서 해당 가속기를 빌려 사용하는 서비스다. 물리 GPU를 무료로 받거나 집에 설치하는 프로그램은 아니다. 100달러 크레딧 역시 새로 출시된 이벤트가 아니라 기존 개발자 프로그램의 혜택이다.

## 크레딧의 주요 조건

- 자격을 충족한 신청자를 대상으로 사용 목적을 심사하고 승인 시 제공한다. 승인이나 지급은 보장되지 않는다.
- 특별히 다른 기한을 안내받지 않았다면 입금 시점부터 30일 뒤 만료된다.
- 무료 크레딧의 적용 대상은 MI300X 사용이며 별도 연결 볼륨, 객체 저장소, 백업은 포함하지 않는다.
- VM 전원을 끄는 것만으로 과금이 멈추지 않는다. 자원이 계속 할당되기 때문이다. 작업 파일을 보존한 뒤 더 이상 필요하지 않은 자원을 종료하는 절차와 비용을 확인해야 한다.
- 결제수단이 등록된 경우 크레딧 소진 뒤 자동 청구될 수 있다. 반대로 활성 결제수단이 없으면 크레딧 만료 후 VM과 데이터 접근을 잃을 수 있다.

출처: [공식 FAQ 및 이용 조건](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html). 실제 계정별 지원 여부·시간당 단가는 신청 전에 확인해야 한다.

## 최근 공개된 기술 활용 사례

AMD는 12월 18일 [ModelScope 모델을 vLLM과 SGLang으로 서빙하는 가이드](https://www.amd.com/en/developer/resources/technical-articles/2026/deploying-modelscope-models-on-amd.html)를 공개했다. MI300X 한 장에서 Qwen3.8-27B를 이용해 텍스트와 이미지 질의를 처리했다고 보고한다. 27.8B 파라미터의 BF16 가중치만 단순 계산하면 약 55.6GB다. 나머지 공간은 캐시와 실행 중 메모리에 활용할 수 있지만, 가중치 크기와 실제 전체 메모리는 다르다. 예시는 ROCm 10 계열 컨테이너, Ubuntu 24.04 환경을 사용했다. 공식 실행 사례이며 다른 GPU와의 성능 비교는 아니다.

## 개발자 관점

로컬 GPU 메모리로는 실행하기 어려운 모델이나 ROCm 호환성 테스트를 일정한 시간 동안 진행하는 데 의미가 있다. 실험을 시작하기 전에 데이터 저장 조건과 GPU 비용을 확인하고, 동일한 입력의 처리량·지연·메모리 사용량을 기록하는 것이 좋다. 크레딧이 있다는 이유로 무제한 무료 호스팅을 전제로 설계해서는 안 된다.

- [AMD Developer Cloud](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html)
- [12월 18일 AMD 기술 가이드](https://www.amd.com/en/developer/resources/technical-articles/2026/deploying-modelscope-models-on-amd.html)

*2026년 12월 28일 공개 안내 기준. 신규 신청이나 실제 과금·GPU 실행 검증은 하지 않았다.*
