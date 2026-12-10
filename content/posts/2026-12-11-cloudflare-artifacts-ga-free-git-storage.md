---
title: "Cloudflare Artifacts 정식 제공: 작은 에이전트 작업물은 무료 Git 저장소에"
slug: "cloudflare-artifacts-ga-free-git-storage"
date: 2026-12-11T01:00:00+09:00
draft: false
tags: ["Cloudflare","Git","AI Infrastructure"]
---

Cloudflare가 12월 10일 Git으로 접근하는 버전 저장소 Artifacts를 정식 제공하고 Workers Free에도 열었다. 에이전트가 만든 프로젝트를 다시 열거나, 템플릿에서 작업 공간을 만드는 데 쓸 수 있는 저장 계층이다.

## 복제 범위와 무료 한도를 먼저 본다

Shallow fork는 한 커밋의 파일을 빈 저장소로 복사한다. 이전 커밋, 다른 브랜치, 태그는 복사하지 않는다. 전체 이력을 보존해야 하는 백업에는 맞지 않지만, 템플릿에서 작업용 저장소를 시작하기에는 유용하다. 로컬 개발에서는 저장소를 만든 뒤 Git 동작과 관련 이벤트를 운영 데이터와 분리해 시험할 수 있다.

발표 당시 무료 한도는 하루 1,000 작업, 전체 저장 100MB, 저장소당 최대 32MB다. 무료 플랜 표의 저장소 개수 항목은 제공 예정으로 표기돼 있다. 소형 소스나 문서는 적합하지만 모델 가중치·영상처럼 큰 산출물은 별도 저장 계층을 두는 편이 낫다. 한도와 비용은 운영에 넣기 전 공식 표를 다시 확인해야 한다.

[Cloudflare 정식 제공 안내](https://developers.cloudflare.com/changelog/post/2026-12-10-artifacts-ga/) · [기술 발표](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/)
