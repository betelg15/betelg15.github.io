---
title: "Databricks IR-2: 사내 메시지와 데이터 자산을 찾는 검색 전용 모델"
date: 2026-12-15 04:40:00 +0900
slug: 2026-12-15-databricks-ir2-wide-deep-enterprise-search
tags: [Databricks, Enterprise Search, RAG, Retrieval, AI Agents]
summary: "Databricks가 Instructed-Retriever-2를 발표했다. 여러 검색 경로를 병렬로 열고 결과에 따라 두 번째 검색을 하는 구성은 자체 평가에서 가장 높았지만, 지연과 비용은 검색 깊이에 따라 달라진다."
---

Databricks가 기업 검색용 Instructed-Retriever-2(IR-2)를 발표했다. 같은 모델이 Slack·Jira 같은 업무 앱, 워크스페이스의 테이블·대시보드, 문서 속 구절을 검색한다. 질문에 맞는 검색 질의를 만들고, 조회 결과가 질문에 실제로 답하는지 다시 순위를 매기는 두 역할을 맡는다. 회사는 Genie Agents와 Genie One의 여러 검색 기능에 이미 사용하고 있다고 밝혔다.

## 병렬 검색과 후속 검색을 따로 조정한다

첫 검색 결과만으로 답하기 어려운 질문은 다음 검색에 쓸 단서를 얻는 과정이 필요하다. Databricks는 검색 경로를 여러 개 병렬로 열고, 각 경로에서 필요한 만큼 후속 검색을 하는 Wide & Deep 설계를 비교했다. 공개한 구성 중 **5×2**는 병렬 경로 다섯 개에서 각각 최대 두 단계까지 검색하는 방식이다. 이 구성이 회사의 IR Search Index에서 가장 높은 종합 점수를 받았다. 다만 문서 내용 검색만 보면 58.8점으로, 일부 비교 모델보다 낮았다. 종합 점수와 개별 검색 영역의 순위가 같지는 않았다.

## 팀에서 적용한다면

검색 모델과 최종 답변 모델을 나누면 검색 쪽만 따로 바꿔볼 수 있다. 먼저 한 번 검색했을 때 정답 근거가 결과에 들어오는지 측정한 뒤, 여러 문서나 서비스에 근거가 흩어진 질문에서만 추가 검색을 여는 편이 좋다. 유형별 근거 회수율과 지연을 함께 보면 추가 호출에 비용을 쓸 곳을 구분할 수 있다. 접근 권한이 다른 자료를 연결한다면 검색과 재정렬 과정에서도 사용자별 권한이 유지되는지 별도로 검증해야 한다.

**한계:** IR Search Index에는 Databricks 내부 평가가 포함된다. 발표의 속도·비용 차이는 회사가 평가한 모델과 설정에 한정되며, 모델 한 번 호출의 속도와 질문 전체가 끝나는 시간은 별개다. Genie 제품 내 적용은 확인했지만, 동일한 모델을 독립 API나 가중치로 쓸 수 있는지는 이번 자료에서 확인하지 못했다.

### 출처

- [Databricks 공식 IR-2 발표와 평가](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)
