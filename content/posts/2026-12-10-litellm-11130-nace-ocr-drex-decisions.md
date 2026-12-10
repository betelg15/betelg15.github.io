---
title: 'LiteLLM 1.113.0에서 Nace OCR 추가: 문서 추출과 판단을 나누는 법'
date: 2026-12-10T22:11:00+09:00
draft: false
slug: litellm-11130-nace-ocr-drex-decisions
tags: [AI, 개발도구]
---

Nace는 12월 10일 Drex 판단 모델과 문서 파싱을 LiteLLM에서 쓸 수 있다고 알렸습니다. 두 기능이 같은 날 처음 들어온 것은 아닙니다. LiteLLM은 이미 1.109.0에서 Drex를 추가했고, 이번 1.113.0에서 새로 확인되는 변경은 `/v1/ocr`에 Nace 문서 파싱과 비용 추적이 붙은 것입니다. [LiteLLM 릴리스](https://docs.litellm.ai/release_notes/v1.113.0/v1-113-0) · [이전 버전 안내](https://docs.litellm.ai/blog/december-townhall-updates)

## 하나의 게이트웨이, 서로 다른 두 단계

1. **문서 추출:** `nace/parse-low`, `nace/parse-medium`, `nace/parse-high` 중 하나로 PDF·이미지·Office 파일을 Markdown으로 바꿉니다. Nace에서는 문서가 비동기 작업으로 처리되고, LiteLLM은 페이지 표기를 읽을 수 있을 때 페이지별로 결과를 나눕니다. 공식 문서의 모드별 가격은 페이지당 0.0035·0.005·0.007달러입니다.
2. **문서 판단:** 필요한 텍스트를 Drex의 `/v1/decisions`에 넘겨 예/아니오, 선택형, 점수 질문을 한 번에 묻습니다. 예를 들어 서류에 필수 항목이 있는지와 어느 팀이 검토할지를 별도 질문으로 보낼 수 있습니다.

두 단계를 분리하면 잘못된 결과가 추출에서 시작됐는지, 판단에서 시작됐는지 비교하기 쉽습니다. 반환 확률은 실제 정확도를 보장하지 않습니다. 한국어 스캔이나 표는 자체 샘플로 먼저 검증하고, 민감 문서는 Nace로 전송되기 전에 승인된 자료인지 확인해야 합니다. 이 글에서는 처리 품질·지연·실제 청구를 독립 측정하지 않았습니다.

[Nace OCR 문서](https://docs.litellm.ai/docs/providers/nace_ocr) · [Drex 연동 문서](https://docs.litellm.ai/docs/providers/nace) · [Nace X 발표](https://x.com/NaceAI/status/2130993196889162183)
