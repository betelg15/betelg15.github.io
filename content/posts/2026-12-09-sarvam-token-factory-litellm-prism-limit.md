---
title: "Sarvam Token Factory의 LiteLLM 연동: 105B 채팅 지원, Prism은 별도"
date: 2026-12-09T13:52:16+09:00
slug: sarvam-token-factory-litellm-prism-limit
tags: ["Sarvam","LiteLLM","LLM API"]
draft: false
---

[Sarvam 공식 연동 문서](https://docs.sarvam.ai/api/integration/litellm)와 [LiteLLM 공급사 목록](https://docs.litellm.ai/docs/providers)에 Sarvam Token Factory가 추가됐습니다. LiteLLM 1.112.0 이상에서 Sarvam 105B와 여러 채팅 모델을 기존 호출 형식으로 사용할 수 있습니다. 모델 ID 앞의 공급사 접두어로 Sarvam을 선택하지만, 추론 요청은 LiteLLM 내부에서 실행되는 것이 아니라 Sarvam 서버로 전달됩니다.

## 공지와 문서가 다른 부분

소셜 공지에는 Prism도 언급되지만, Sarvam의 연동 문서는 **Prism의 Decisions API는 LiteLLM의 Sarvam 연동에서 지원하지 않는다**고 명시합니다. Prism은 정해진 선택지에서 판단하도록 만든 모델이며 일반 채팅 엔드포인트와 다릅니다. Prism이 필요하다면 [별도 Decisions API 문서](https://docs.sarvam.ai/api/token-factory/models/sarvam-prism)를 기준으로 설계해야 합니다.

또한 Qwen 3.8 27B는 기본 채팅과 스트리밍이 되지만, 문서상 일부 도구 호출 인자는 기본 설정으로 전달되지 않고 LiteLLM 내장 비용 집계도 아직 지원하지 않습니다. 공급사만 바꾸는 경우에도 운영 전에는 도구 호출, 구조화 출력, 비용 기록을 각각 확인하는 편이 좋습니다.
