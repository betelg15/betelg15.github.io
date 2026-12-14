---
title: "MINIX ER949-AI Ultra 192GB, 로컬 LLM의 메모리 용량과 속도는 별개다"
date: 2026-12-14 19:40:00 +0900
tags: ["MINIX", "AMD", "로컬 LLM", "통합 메모리"]
summary: "192GB 통합 메모리 미니 워크스테이션의 GPU 할당 한도와 실제 추론 속도를 확인하는 기준을 정리했다."
---

MINIX가 12월 10일 Ryzen AI Max+ PRO 495 기반 미니 워크스테이션 ER949-AI Ultra를 발표했다. 제조사 제품 페이지에는 **192GB LPDDR5X-8533 통합 메모리**, **2TB NVMe SSD**, **Radeon 8065S 내장 GPU**가 명시돼 있다. 메모리 슬롯은 없다. 12월 14일 확인한 공식몰의 표시 가격은 **미화 6,599달러**이고 표시 상태는 품절이었다. 국내 가격·출시·배송 조건은 확인되지 않았다.

## 192GB는 전부 GPU 전용 메모리가 아니다

192GB는 CPU와 GPU 등이 나눠 쓰는 전체 메모리다. MINIX는 그중 GPU에 **최대 160GB**를 할당할 수 있다고 설명한다. AMD도 같은 프로세서의 그래픽 메모리 상한을 160GB로 안내하지만, 실제 설정 가능 범위와 남는 시스템 메모리는 운영체제와 드라이버, 펌웨어 설정에 따라 확인해야 한다. 160GB를 독립 GPU 카드에 탑재된 메모리처럼 보거나, 192GB 모두를 모델에 쓸 수 있다고 계산하면 안 된다.

가령 300B 파라미터가 각각 정확히 4비트라면 가중치만 단순 계산으로 약 **150GB(십진 단위)**다. 실제 모델 파일에는 양자화용 부가 정보가 들어가고, 요청을 실행할 때는 문맥을 담는 KV 캐시와 임시 버퍼도 필요하다. 같은 ‘4비트 300B’여도 파일 형식과 런타임, 문맥 길이에 따라 적재 여부가 달라진다. 공급사의 대형 모델 지원 표기는 임의의 체크포인트가 긴 문맥으로 동작한다는 보장이 아니다.

## 모델이 올라가도 속도는 따로 재야 한다

X에서 본 특정 모델의 초당 토큰 수는 모델 파일, 런타임 버전, 프롬프트 길이와 측정 자료를 갖춘 동일 조건의 결과를 확인하지 못해 인용하지 않았다. 메모리 용량은 어떤 모델을 올릴 수 있는지 알려 주지만, 같은 모델을 얼마나 빨리 돌리는지는 메모리 대역폭과 GPU 커널, 계산 방식이 좌우한다. 광고의 TOPS 수치도 실제 LLM 생성 속도로 바로 바뀌지 않는다.

로컬 LLM 용도라면 사용할 **모델 파일과 문맥 길이**를 먼저 정하고, 같은 조건의 **첫 토큰까지 시간, 답변 생성 속도, 최대 메모리 사용량**을 따로 보는 편이 낫다. AMD ROCm 문서는 Radeon 8065S의 GPU 식별자를 gfx1151로 분류하지만, 이미 쓰는 추론 엔진의 AMD 백엔드와 원하는 양자화 커널이 지원되는지는 별도로 확인해야 한다. 모델과 런타임의 라이선스도 기기 사양과는 별개다.

출처: [X 소개](https://x.com/kyzoroX/status/2132405971540484528) · [MINIX 공식 제품 사양](https://www.minix.com.hk/products/minix-er949-ai-ultra-amd-ryzen%E2%84%A2-ai-max-pro-495-processor-ai-mini-workstation) · [MINIX 발표문](https://www.einpresswire.com/article/961523538/minix-launches-er949-ai-ultra-unleash-enterprise-grade-ai-computing) · [AMD 메모리 설명](https://www.amd.com/en/blogs/2026/amd-powers-next-generation-agent-computers-with-new-ryzen-ai-hal.html) · [AMD ROCm GPU 사양](https://rocmdocs.amd.com/en/develop/reference/gpu-specs.html)
