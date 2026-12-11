---
title: "InstaBox–Neon 연동, 에이전트와 CI 작업마다 분리된 PostgreSQL 브랜치 제공"
date: 2026-12-12T03:30:00+09:00
tags: ["InstaBox","Neon","PostgreSQL"]
summary: "코드 포크와 작업별 테스트 DB를 분리합니다. 포크 기능에는 유료 플랜이 필요합니다."
draft: false
---

InstaBox가 12월 11일 Neon 연동을 추가했습니다. 코드 포크, CI 작업, 에이전트 실행에 각각 별도의 Neon PostgreSQL 브랜치를 주는 구조입니다. 여러 자동화가 같은 테스트 데이터를 덮어쓰거나, 실수로 운영 DB에 쓰는 문제를 줄이려는 변경입니다.

코드 브랜치를 분리하는 것만으로 데이터베이스 연결까지 분리되지는 않습니다. 테스트와 마이그레이션이 실제로 어느 DB를 바라보는지 확인하고, 실행이 끝난 임시 브랜치의 정리 주기를 정해야 합니다. 운영 데이터를 기반으로 만든 브랜치라면 접근 권한과 민감정보는 별도로 검토해야 합니다.

InstaBox 변경 이력은 포크 사용에 유료 플랜이 필요하다고 명시합니다. 전체 사용 비용이나 브랜치 수 제한은 요금과 사용량에 따라 확인해야 합니다.

- [InstaBox Neon 연동 문서](https://instabox.sh/docs/integrations/neon)
- [공식 변경 이력](https://instabox.sh/changelog)
