---
title: "Vercel AI Gateway, Kimi K3.2 Flash에 Audited ZDR 지원 추가: 모델과 제공 경로의 차이"
summary: "12월 30일 Vercel 변경 기록과 31일 공식 X 소식을 확인했다. 기존 Kimi 모델의 감사 기반 데이터 보존 제한 및 비용, 적용되지 않는 데이터 경로를 구분한다."
date: "2026-12-31 13:40:00 +0900"
slug: "2026-12-31-vercel-kimi-k32-flash-audited-zdr-routing"
tags: ["AI", "Vercel", "Kimi", "AI Gateway", "Data Governance"]
---

12월 31일 [Vercel Developers 공식 X](https://x.com/vercel_dev/status/2138463319568560413)는 Kimi K3.2 Flash를 AI Gateway의 Audited ZDR 등급에서 이용할 수 있다고 발표했다. [12월 30일 변경 기록](https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-audited-zdr-in-ai-gateway)도 이를 확인한다. 12월 25일 등록된 기존 모델에 제공 경로가 추가된 것이며, 새로운 가중치나 모델 버전이 출시된 것은 아니다.

## 같은 모델 ID라도 경로가 다르다

[모델 카탈로그](https://vercel.com/ai-gateway/models/moonshotai/kimi-k3.2-flash)에 나타난 제공사는 Moonshot AI와 Modal 두 곳이다. Moonshot AI의 해당 모델 경로는 Audited ZDR 및 제공사 자체 ZDR 미지원으로 표시된다. Modal은 Vercel의 공개 ZDR 문서에서 11월 26일 독립 감사 완료 제공사로 기재돼 있다. 이번 발표는 감사 대상 추론 제공 경로를 선택할 수 있다는 뜻이지 Moonshot AI의 자체 API까지 동일 조건을 갖췄다는 뜻은 아니다.

Vercel은 이 모델을 감사 모드로 요청하면 감사된 제공사로만 전달하고, 비-ZDR 경로로 실패 시 대체하지 않는다고 설명한다. 실제 요청 실행 및 경로 검증은 수행하지 않았다.

## ZDR과 독립 감사의 범위

[공식 Audited ZDR 문서](https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr)는 공급자의 선언 외에 독립된 감사 자료를 확인하는 계층을 안내한다. 일반적인 Standard 모드에는 감사 제공사 외에 일부 승인된 클라우드·모델 제공사도 포함될 수 있고, Strict 모드는 독립 감사 제공사만 허용한다. 따라서 특정 모델의 공급자 표와 각 감사 범위를 별도로 판단해야 한다.

[ZDR 문서](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr)에 따르면 Gateway는 요청 본문 대신 모델명, 처리 시간, 사용량 등 운영 메타데이터를 기록한다. 제공사에서 직접 실행하는 별도 도구에는 해당 정책이 자동으로 적용되지 않을 수 있으며, 단기 프롬프트 캐시도 보존 정책 정의에 포함되는지 확인해야 한다. 학습 데이터 사용 방지 역시 문서에서 별도의 제한 항목으로 구분한다. 민감한 정보를 보내도 된다는 허가로 해석하면 안 된다.

## 단가와 요청 수 비용

12월 30일 발표 모델 단가(100만 토큰 기준)는 입력 $0.30, 출력 $1.20, 캐시 입력 $0.006이다. 이와 별개로 팀 전체에 Audited ZDR를 적용하는 비용은 공식 문서상 과금 요청 1,000건당 $0.10이다.

예를 들어 캐시 없는 입력 10,000과 출력 2,000토큰의 동일한 요청을 1,000건 실행한다고 가정하면 입력료 $3.00, 출력료 $2.40, Audited ZDR $0.10으로 합계 $5.50이다. 세금, 다른 서비스 사용, 요청당 실제 토큰 수 변동은 반영하지 않은 예시다.

## 도입 시 확인할 사항

토큰 비용 외에도 승인된 제공사·모델·엔드포인트 범위, 요청 실패 처리, 운영 로그와 외부 도구에 대한 별도 데이터 정책을 함께 검토해야 한다. 감사 일자는 특정 시점의 적용 범위에 관한 정보이지 모든 후속 모델 버전과 도구가 자동으로 검증된다는 보장은 아니다. 이번 발표와 공개 문서를 바탕으로 정리한 것으로 별도의 독립 감사나 실제 계정 설정 변경은 하지 않았다.

출처: [12/30 Vercel 변경 기록](https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-audited-zdr-in-ai-gateway) · [모델 가격 및 제공사 표](https://vercel.com/ai-gateway/models/moonshotai/kimi-k3.2-flash) · [ZDR 공식 문서](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr)
