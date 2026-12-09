---
title: "LlamaParse Evaluate: 내 문서로 파싱 정확도와 비용을 비교하는 기능"
date: 2026-12-10T02:30:01+09:00
slug: llamaparse-evaluate-parse-extract-own-documents
tags: ["AI", "기술"]
draft: false
---

LlamaIndex가 LlamaParse 웹 앱의 Evaluate를 소개했다. 같은 문서 묶음에 여러 파싱 등급과 설정을 적용해 품질 점수와 사용 비용을 비교하는 기능이다. 공개 벤치마크 순위만 보기보다, 실제로 처리할 양식과 표에서 어떤 설정이 필요한지 판단하는 데 목적이 있다.

## 비교 방식

사용자가 문서와 검토한 정답을 평가 세트로 만들면 각 실행을 같은 기준으로 채점한다. 파싱은 문서의 텍스트와 구조를 얼마나 보존했는지를 보고, Extract는 정해진 스키마의 값을 얼마나 정확히 추출했는지를 비교한다. 따라서 전체 페이지를 얼마나 잘 읽는지, 특정 필드만큼은 놓치지 않는지 두 질문을 나눠 볼 수 있다.

비용이 낮은 설정을 고르더라도 검증에 넣지 않은 문서나 항목의 품질은 보장되지 않는다. 실제 적용 전에는 자주 오는 문서뿐 아니라 예외적인 레이아웃도 샘플에 넣고, 업로드가 허용된 자료만 사용해야 한다.

- [LlamaParse Evaluate 공식 문서](https://developers.llamaindex.ai/llamaparse/evaluate/)
- [LlamaIndex 발표](https://x.com/llama_index/status/2130711845593858452)
