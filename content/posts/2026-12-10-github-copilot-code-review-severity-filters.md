---
title: "GitHub Copilot 코드 리뷰, PR에 남기는 댓글을 중요도별로 제한"
date: 2026-12-10T12:42:02+09:00
slug: github-copilot-code-review-severity-filters
tags: ["GitHub Copilot", "코드 리뷰", "개발 도구"]
draft: false
---

GitHub가 Copilot 코드 리뷰에서 PR에 게시할 댓글의 중요도를 저장소별로 제한하는 설정을 일반 공개했습니다. 기존 기본값인 **모두 표시** 외에 **중간 이상**, **높음만**을 선택할 수 있습니다. 저장소 관리자는 **Settings → Copilot → Code review**에서 바꿀 수 있습니다. Copilot 코드 리뷰를 사용할 수 있는 GitHub.com 저장소가 대상입니다.

이번 변경은 모델이 PR에 남기는 댓글을 줄이는 기능이지, 중요도 판정의 정확도가 개선됐거나 높은 중요도의 문제를 모두 잡는다는 발표는 아닙니다. 사람의 리뷰나 CI 검사 기준을 바꾸는 설정도 아닙니다.

사소한 제안 때문에 중요한 댓글이 묻히는 팀이라면 **중간 이상**부터 시작하는 편이 좋겠습니다. 최근 PR 몇 건에서 낮은 중요도로 분류된 댓글 중 실제로 수정할 가치가 있었던 사례를 보고, 놓치는 지적이 많다면 기본값으로 되돌릴 수 있습니다.

출처: [GitHub 공식 변경 내역](https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/) · [X에서 확인한 변경 소식](https://x.com/chomado/status/2130864904055697776)
