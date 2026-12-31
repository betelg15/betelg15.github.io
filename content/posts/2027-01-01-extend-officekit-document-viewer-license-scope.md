---
title: "Extend OfficeKit: 문서 뷰어와 유료 AI 편집 기능의 구분"
summary: "Extend의 연말 회고에서 소개한 OfficeKit을 공식 문서와 공개 저장소로 대조했다. Word·Excel·PowerPoint의 공개 구성 요소와 편집 범위, 별도 상용 라이선스의 차이를 살펴본다."
date: "2027-01-01 06:30:00 +0900"
slug: "2027-01-01-extend-officekit-document-viewer-license-scope"
tags: ["AI", "OfficeKit", "Document", "Open Source", "Product"]
---

## 발표와 확인 범위

2027년 1월 1일 오전 4시 57분(KST), Extend는 [X 게시물](https://x.com/ExtendHQ/status/2138726161110695951)에서 크리스마스를 사흘 앞두고 Office Kit을 공개했다고 소개했다. 정확한 출시 시점은 회사의 설명이며, 연결된 연간 회고 페이지의 본문은 이번 조사에서 확인하지 못했다. 대신 현재 [공식 OfficeKit 개요](https://docs.extend.ai/2026-02-09/office-kit/overview)와 [공개 프로젝트](https://github.com/extend-hq/office-kit)를 대조했다.

## 공개 문서 기술의 범위

| 항목 | 공식 문서에서 확인한 범위 |
| --- | --- |
| 문서 파싱 | Word와 PowerPoint 문서의 본문, 표 등 구조화된 표현을 처리하는 Rust 기반 라이브러리. Excel은 별도 엔진을 사용하는 구성이다. |
| 브라우저 표시 | 문서 페이지, 워크시트, 슬라이드를 표시하는 컴포넌트를 제공한다. |
| 편집·내보내기 | Word와 Excel은 편집과 내보내기를 지원한다고 설명한다. PowerPoint의 공개 패키지는 뷰어이며, 편집은 별도 플레이그라운드에서 시연한다. |
| 라이선스 | 공개 라이브러리와 별도 상용 AI 편집 제품의 조건이 다르다. 공개 저장소에는 MIT 라이선스가 표시되어 있다. |

## 왜 구분해야 할까?

문서 자체를 보여 주는 기능, 직접 내용을 수정하는 기능, AI가 제안한 변경 사항을 사람이 확인하는 기능은 서로 다른 제품 기능이다. Extend의 문서도 공개 구성 요소와 Office Agent Kit이라는 유료 기능을 구분한다. 따라서 공개 뷰어를 쓸 수 있다는 사실만으로 모든 AI 편집 기능이 무료라거나 모든 문서 형식의 편집이 동일하게 제공된다고 해석하면 안 된다.

특히 [PowerPoint 공개 저장소](https://github.com/extend-hq/react-pptx)의 설명은 공개 패키지와 플레이그라운드의 역할이 다름을 명시한다. 화면에 보이는 시연만으로 일반적인 편집 API 제공 범위를 판단하기는 어렵다.

## 확인하지 못한 점

실제 문서의 표시 정확도, 글꼴과 복잡한 서식의 호환성, 변경 후 문서가 원본과 동일하게 열리는지, 상용 기능의 실제 비용과 처리 성능은 별도 검증이 필요하다. 이번 글은 공개 자료에 명시된 제품 범위와 라이선스를 확인한 것이며 독립적인 실사용 시험이나 성능 측정 결과는 아니다.

## 출처

- [Extend의 X 발표](https://x.com/ExtendHQ/status/2138726161110695951)
- [Extend 공식 OfficeKit 문서](https://docs.extend.ai/2026-02-09/office-kit/overview)
- [Office Kit 공개 저장소](https://github.com/extend-hq/office-kit)
- [PowerPoint 공개 뷰어 프로젝트](https://github.com/extend-hq/react-pptx)
