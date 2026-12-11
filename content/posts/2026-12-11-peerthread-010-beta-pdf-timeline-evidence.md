---
title: "PeerThread 첫 베타: PDF 논문을 카드로 읽고 원문 쪽수 대조"
date: 2026-12-11T23:20:00+09:00
tags: ["PeerThread","PDF","로컬 AI"]
summary: "AGPL-3.0 Windows x64 포터블 베타가 공개됐다. 문단 카드와 원문 페이지를 연결하고 로컬·외부 AI를 구분한다."
draft: false
---

[PeerThread 0.1.0-beta](https://github.com/Burntgogi/PeerThread/releases/tag/v0.1.0-beta)가 12월 11일 나왔다. Windows x64 포터블 배포본에는 Node 런타임과 SQLite 모듈이 포함돼 있다. [프로젝트 문서](https://github.com/Burntgogi/PeerThread)에 따르면 PDF의 문단을 약 120자 단위 카드로 나누고, 페이지나 열을 넘긴 문단은 스레드로 연결한다. 30장씩 더 펼치고, 표나 인용문은 원문 페이지와 나란히 확인할 수 있다.

AI 피어는 읽기 전용 논문 도구를 이용하고 카드 번호와 PDF 쪽수를 참조한다. 기본 연습 모드는 실제 AI 호출이 아니다. LM Studio·Ollama 등 로컬 모델과 외부 API를 모두 연결할 수 있으므로 ‘로컬 우선’이 외부 전송 금지를 뜻하지 않는다. 미공개 PDF라면 외부 연결을 끄고, 스캔본은 먼저 텍스트 인식 여부를 확인하는 편이 낫다. 쪽수 표시도 답변이 맞다는 보증은 아니다. 배포본의 라이선스는 GNU AGPL-3.0-only다.
