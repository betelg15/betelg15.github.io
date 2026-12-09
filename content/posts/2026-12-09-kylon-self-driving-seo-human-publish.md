---
title: "Kylon, 사람 승인과 배포 후 14일 점검을 묶은 SEO 에이전트 공개"
date: 2026-12-09T09:01:45+09:00
slug: "kylon-self-driving-seo-human-publish"
tags: ["Kylon","AI 에이전트","SEO"]
draft: false
---

Kylon이 12월 8일 **Self-Driving SEO**를 MIT 라이선스로 공개했습니다. 에이전트가 Search Console에서 브랜드 검색어와 그 외 검색어를 나누고 개선 후보를 찾은 뒤, 제목·메타 설명·canonical·내부 링크 같은 변경을 하나의 검토용 초안으로 모읍니다. 이름과 달리 운영 사이트에 반영하려면 사람이 미리보기를 확인하고 발행해야 합니다. [Kylon 발표](https://kylon.io/use-cases/seo-geo-audit?utm_campaign=self-driving-seo) · [공개 저장소](https://github.com/KylonAI/self-driving-seo)

### 발행으로 끝나지 않는다

저장소의 점검 스크립트는 배포한 페이지를 14일 동안 확인하도록 설계됐습니다. 응답이 HTTP 200인지, 제목·메타 설명·canonical·구조화 데이터가 실제 페이지에 있는지 살피고, Search Console의 클릭·노출 지표를 이전 기준과 비교합니다. 이상이 감지되면 롤백을 검토하라는 알림을 내는 방식입니다. 자동 복구를 보장한다는 뜻은 아닙니다. [저장소 README](https://github.com/KylonAI/self-driving-seo#readme)

Kylon이 발표한 비브랜드 클릭 8배는 11월 9일부터 12월 6일까지 **자사 사이트 한 곳**에서 관측한 수치입니다. 이 기간 클릭을 가져온 비브랜드 검색어 종류는 9개에서 51개로 늘었다고 합니다. 클릭 배수와 검색어 종류 수는 다른 지표이며, 이 사례만으로 에이전트가 증가분을 만들었다거나 다른 사이트에서도 같은 성과가 나온다고 볼 수는 없습니다. 공개 코드의 실용적인 지점은 성과 수치보다 변경을 승인하고, 운영 반영 뒤 결과를 다시 확인하는 절차에 있습니다.
