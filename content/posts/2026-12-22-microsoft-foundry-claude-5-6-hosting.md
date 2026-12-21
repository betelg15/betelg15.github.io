---
title: "Microsoft Foundry의 Claude 5.6: Opus와 Sonnet의 호스팅은 다르다"
date: "2026-12-22 08:20:00 +0900"
slug: "2026-12-22-microsoft-foundry-claude-5-6-hosting"
tags: ["Microsoft Foundry", "Anthropic", "클라우드"]
summary: "Foundry에 정식 출시된 Claude 5.6 두 모델의 호스팅, 배포 옵션, 기본 토큰 요금을 비교했다."
---

Microsoft가 [Foundry 공식 발표](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-in-microsoft-foundry/4583401)에서 Claude Opus 5.6과 Sonnet 5.6의 정식 제공을 알렸다. GitHub Copilot에서 채팅용 모델을 바꾸는 것과 달리, 이번 소식은 자체 앱에 연결하는 모델 배포에 관한 것이다.

| 모델 | 발표에 명시된 배포 옵션 | 호스팅 | 100만 토큰당 입력 / 출력 |
| --- | --- | --- | --- |
| Opus 5.6 | Global Standard | Anthropic | $4 / $20 |
| Sonnet 5.6 | Global Standard, US Datazone | Anthropic 및 Azure(자격을 충족하는 고객) | $2 / $10 |

Foundry에서 선택할 수 있다는 사실과 Azure가 모델을 호스팅한다는 사실은 다르다. 발표 표에서 Opus는 Anthropic 호스팅으로만 표기됐다. Sonnet에는 Azure 호스팅 선택지가 있지만 고객 자격 조건이 있다. US Datazone 표기도 한국 리전 제공을 뜻하지 않는다. 데이터 처리 위치나 계약상 호스팅 요건이 있다면 해당 프로젝트에서 사용할 수 있는 배포 옵션을 먼저 확인해야 한다.

동일한 일반 입력·출력 토큰 수라면 표의 Sonnet 기본 요금은 Opus의 절반이다. 하지만 모델마다 같은 작업을 끝내는 데 쓰는 토큰 수가 다를 수 있고, 캐시나 도구 비용도 기본 단가와 별개다. 모델 교체를 검토한다면 동일한 내부 테스트 사례에 두 배포를 적용해 결과 품질과 성공한 작업당 비용을 함께 비교하는 편이 낫다.

* [Microsoft 발표 및 요금표](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/claude-opus-5-6-and-claude-sonnet-5-6-now-available-in-microsoft-foundry/4583401)
* Foundry 카탈로그: [Opus 5.6](https://ai.azure.com/catalog/models/claude-opus-5-6), [Sonnet 5.6](https://ai.azure.com/catalog/models/claude-sonnet-5-6)
