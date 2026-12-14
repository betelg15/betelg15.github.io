---
title: "ATLAS-Finance-AA: 엑셀 모델에서 73.6점과 29.3% 통과율이 갈린 이유"
date: 2026-12-15 04:30:00 +0900
slug: 2026-12-15-atlas-finance-aa-critical-checks-vs-rubric
tags: [AI Agents, Benchmark, Spreadsheet, Evaluation]
summary: "Artificial Analysis와 Handshake AI가 금융 스프레드시트 업무 평가를 공개했다. 같은 모델에서도 부분 점수는 73.6%, 필수 검사를 모두 충족한 비율은 29.3%였다."
---

Artificial Analysis와 Handshake AI가 ATLAS-Finance-AA 평가를 공개했다. 에이전트는 모의 투자은행의 이메일, 채팅, 파일에서 의뢰와 자료를 찾고 Excel 모델을 만들어야 한다. 공개 과제 50개와 비공개 평가 과제 50개를 사용했고, 모델 17개를 과제당 세 번씩 실행했다.

## 그럴듯한 결과와 검사를 모두 통과한 결과는 다르다

평가표는 각 항목에 가중치를 부여한다. **부분 점수**는 맞힌 항목의 가중치를 합산하고 벌점을 빼지만, **통과**는 필수 항목을 모두 맞히고 벌점도 없어야 한다. 평가에서 GPT-6.3 Astra의 max 설정은 부분 점수 73.6%를 받았지만 통과율은 29.3%였다. 과제 100개 중 43개는 어느 모델도 한 번도 통과하지 못했다. 평가 대상 모델의 평균은 결과물 표현·전달 항목에서 94%였지만, 시나리오·민감도 항목에서는 43%였다.

## 제품 평가에 가져올 지점

엑셀 결과물의 서식이나 채운 셀 수만 검사하면, 핵심 계산이 틀려도 점수가 높게 보일 수 있다. 비용이나 금액을 담는 문서를 만드는 기능을 평가한다면, 원본 데이터와 대조해야 하는 숫자나 수식의 오류는 필수 검사로 분리하고, 서식·설명 품질은 별도 부분 점수로 남기는 편이 낫다. 세 번 중 우연히 한 번 성공한 결과와 매번 성공한 결과도 따로 볼 필요가 있다.

**한계:** 이 수치는 특정 모의 업무 환경에서 설정된 도구와 평가 기준으로 얻은 결과다. 실제 고객 자료에서의 오류율이나 일반적인 엑셀 작업의 통과율을 뜻하지 않는다. 비공개 과제 절반은 외부에서 같은 조건으로 재현할 수 없다.

### 출처

- [Artificial Analysis와 Handshake AI의 ATLAS-Finance-AA 평가 방법과 결과](https://artificialanalysis.ai/articles/atlas-finance-aa)
- [Artificial Analysis 공식 발표](https://x.com/ArtificialAnlys/status/2132551570894344620)
