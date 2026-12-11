---
title: "The Curator 4.14.0, 답변이 읽은 문서를 3D 지식 지도에서 밝혀준다"
date: 2026-12-11T15:00:00+09:00
draft: false
tags: ["RAG", "지식 그래프", "데스크톱"]
summary: "답변에서 인용한 위키 문서를 번호와 연결 관계로 표시하고 시각화는 로컬에서 처리한다."
---

The Curator의 개발자는 12월 9일 v4.14.0에 Constellation을 추가했다고 밝혔다. Markdown 위키의 문서를 점, 문서 사이 링크를 선으로 배치한 3D 지도를 질문 창 옆에 표시한다. 답변에 사용된 문서가 출처 번호와 함께 강조되고 나머지는 흐려져, 출처 목록과 문서의 연결 관계를 함께 볼 수 있다.

지도는 기존 답변의 출처와 문서 링크를 사용해 별도 모델 호출 없이 로컬에서 그린다. 다만 앱 내 질문은 선택한 Gemini·Anthropic·OpenRouter 공급자로 보낼 수 있다. 로컬 모델로만 다루려면 별도 MCP 클라이언트의 로컬 모델 경로와 권한을 확인해야 한다. 시각화가 로컬이라는 것이 모든 데이터 처리가 오프라인임을 뜻하지 않으며, 강조된 문서는 답을 실제로 뒷받침하는지 직접 확인해야 한다.

macOS·Windows 앱이 있고 Linux는 개발자 안내상 로컬 서버 방식이다. 저장소는 일부 조직용 파일에 별도 조건을 두고 있어 전체를 일괄 MIT로 보면 안 된다.

출처: [개발자 기능 설명](https://talirezun.substack.com/p/constellation-an-answer-you-can-see) · [프로젝트와 라이선스](https://github.com/talirezun/the-curator)
