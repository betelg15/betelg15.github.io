---
title: "Repo2RLEnv: 코드 변경과 작업 기록을 검증 가능한 코딩 과제로 변환"
date: 2026-12-10T01:20:05+09:00
slug: repo2rlenv-harbor-coding-task-release
tags: ["Hugging Face","학습 데이터","코딩 에이전트"]
draft: false
---

Repo2RLEnv 개발진이 코딩 에이전트용 검증 환경 1만 3천 개 이상을 공개했다고 발표했다. 저장소와 병합된 풀 리퀘스트, 에이전트 세션 기록 등이 재료다. 결과물은 Harbor 형식의 실행 가능한 과제이며, 격리된 실행 환경과 채점기, 참조 풀이가 포함된다.

일반 예제 모음과 달리 각 과제의 답을 테스트로 확인할 수 있다는 점이 핵심이다. 다만 테스트 통과와 수정이 실제로 올바르다는 것은 다르다. 채점기가 놓치는 경우가 있는지, 같은 원본 저장소의 비슷한 과제가 학습·평가 양쪽에 들어가지 않았는지 따로 확인해야 한다. 발표된 개수는 환경의 수이며 서로 다른 저장소 수나 독립 검증을 완료한 벤치마크 점수가 아니다.

- [개발진의 데이터 공개 발표](https://x.com/adithya_s_k/status/2130691571595309143)
- [Repo2RLEnv 문서](https://huggingface.github.io/Repo2RLEnv/introduction/)
