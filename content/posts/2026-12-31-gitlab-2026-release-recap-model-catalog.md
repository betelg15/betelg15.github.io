---
title: "GitLab의 2026년 결산: 월간 릴리스 12회와 AI 모델 카탈로그 변화"
summary: "12월 31일 GitLab이 공개한 연간 릴리스·커뮤니티 기여 및 모델 추가 집계를 공식 제품 문서와 대조했다. 연간 추가 건수와 현재 실제 지원 범위, 제품 성과의 차이를 정리한다."
date: "2026-12-31 22:10:00 +0900"
slug: 2026-12-31-gitlab-2026-release-recap-model-catalog
tags: [AI, GitLab, DevTools, Release, FactCheck]
---

## 무엇이 발표됐나

GitLab은 2026년 12월 31일 공식 X 계정을 통해 한 해 동안 월간 릴리스 12회, 정식 제공(GA) 발표 26건, 커뮤니티 기여 4,000건 이상이 있었다고 밝혔다. 별도의 같은 날 게시물에서는 여러 공급자 및 공개 가중치 커뮤니티로부터 40개 이상의 신규 AI 모델을 GitLab에 추가했다고 집계했다.

- [연간 릴리스 결산 공식 발표](https://x.com/gitlab/status/2138383556544004586)
- [AI 모델 추가 결산 공식 발표](https://x.com/gitlab/status/2138599830410699038)

두 숫자 묶음은 GitLab이 자체적으로 공개한 연말 집계라는 점이 중요하다. 독립 감사로 검증된 사용자 성과나 현재 사용할 수 있는 모델 전체 수와 같은 의미는 아니다.

## 공식 제품 문서에서 확인되는 부분

[GitLab What's New](https://about.gitlab.com/whats-new/)와 [12월 17일 GitLab 19.7 발표](https://about.gitlab.com/press/releases/2026-12-17-gitlab-19-helps-teams-reduce-risk-as-agents-work-across-every-step-of-software-delivery/)는 모델뿐 아니라 일반적인 소프트웨어 개발 도구의 릴리스도 계속 이루어졌음을 보여준다. 19.7은 개발자별 일일 크레딧 한도를 포함한 제품 변경을 발표했다.

[공식 모델 문서](https://docs.gitlab.com/user/duo_agent_platform/model_selection/)에는 기능별 기본 모델과 지원 모델, 추가 및 제거 이력이 구분되어 있다. 일부 모델은 특정 기능에서만 제공되거나 구독 조건에 따라 이용 범위가 달라진다. 즉, 올해 40개 이상이 추가되었다고 해서 현재 모든 기능에서 40개 이상의 동일한 모델을 자유롭게 선택할 수 있다고 볼 수는 없다.

| 구분 | 자료에서 확인하는 의미 |
|---|---|
| 월간 릴리스 12회 | 회사가 공개한 연간 출시 횟수 |
| GA 발표 26건 | 회사의 집계이며 기능 전체 개수와 동일하지 않음 |
| 기여 4,000건 이상 | 커뮤니티 기여 건수이며 고유 기여자 수와는 별개 |
| 모델 추가 40개 이상 | 연간 추가 집계, 현재 이용 범위와는 별개 |

## 개발 플랫폼 관점에서의 의미

AI가 포함된 개발 서비스는 새 모델을 얼마나 많이 추가했는지뿐 아니라, 기존 제품의 유지보수와 지원 정책이 얼마나 명확한지도 중요하다. 정식 기능과 베타 기능을 구분하고, 이용 조건과 종료 예정 기능을 쉽게 찾아볼 수 있는 문서는 팀의 구매 검토와 제품 계획에 도움이 된다.

연말의 숫자를 평가할 때도 기능 출시 횟수와 고객이 실제 얻은 개선을 분리해야 한다. 예를 들어 릴리스 빈도가 높아도 개별 팀이 겪는 변경 부담, 사용자의 만족도, 검토에 걸리는 시간은 별도로 측정해야 한다. 모델의 추가 건수 역시 코드 품질 또는 비용 절감 성과를 보장하지 않는다.

## 확인 한계

- 연간 12회·26건·4,000건 이상 및 40개 이상은 GitLab의 공식 발표 수치다. 모든 원자료를 재집계하지 않았다.
- 현재 모델 문서는 출시 및 제거 이력이 반영되므로, 특정 시점과 기능의 지원 범위는 달라질 수 있다.
- 실제 사내 개발 프로젝트에 적용하거나 사용량, 품질, 비용을 실험하지 않았다.
- 개별 팀의 이용 조건과 법적·보안 요구 충족 여부는 이 공개 자료만으로 판단하지 않았다.

## 공개 출처

- [GitLab 공식 X: 연간 릴리스 결산](https://x.com/gitlab/status/2138383556544004586)
- [GitLab 공식 X: 2026년 AI 모델 추가 결산](https://x.com/gitlab/status/2138599830410699038)
- [GitLab 공식 업데이트 목록](https://about.gitlab.com/whats-new/)
- [GitLab 19.7 공식 제품 발표](https://about.gitlab.com/press/releases/2026-12-17-gitlab-19-helps-teams-reduce-risk-as-agents-work-across-every-step-of-software-delivery/)
- [GitLab 공식 모델 문서](https://docs.gitlab.com/user/duo_agent_platform/model_selection/)
