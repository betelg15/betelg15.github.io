---
title: "Perplexity for Engineering: 모델과 실행 장치를 분리하는 코딩 에이전트"
summary: "12월 17일 발표된 코딩 환경은 모델 교체, 로컬·원격·클라우드 실행 및 리뷰를 지원한다. 클라우드 세션과 실행 장치의 가용성을 구분해야 한다."
date: "2026-12-22 17:40:00 +0900"
slug: "2026-12-22-perplexity-for-engineering-model-switch-devices"
tags: ["AI", "Perplexity", "코딩 에이전트", "개발 환경"]
---

## 모델보다 실행 환경에 주목할 점

Perplexity는 12월 17일 Engineering용 코딩 에이전트를 발표했다. 같은 작업의 대화와 이력을 유지하면서 서로 다른 공급자의 모델을 선택할 수 있으며, 코드 작성 모델과 검토 모델을 함께 사용하는 구성을 소개했다. 공식 도움말은 Mac 앱과 macOS·Linux CLI에서 작업을 시작하고 웹 및 모바일에서 후속 업무를 이어갈 수 있다고 안내한다. Enterprise 제공은 순차적으로 진행된다.

## 세션과 실행 장치의 구분

| 실행 위치 | 특징 |
| --- | --- |
| Mac | 로컬 저장소 및 설치된 개발 도구 이용 |
| 연결 장치 | 별도 Mac, Linux 개발기나 GPU 서버의 작업 환경 이용 |
| 클라우드 | Perplexity의 원격 실행 자원 이용 |

세션이 클라우드에 저장된다는 것은 꺼진 노트북에서 명령이 계속 실행된다는 뜻이 아니다. 클라우드나 계속 켜져 있는 연결 장치를 대상으로 한 실행은 노트북을 닫아도 진행할 수 있다. 장치를 변경할 때 파일과 실행 중인 프로세스가 자동으로 복제되지 않는다는 점도 공식 도움말에 명시돼 있다.

## 코딩 벤치마크를 해석할 때

공급사는 12월 17일자 Artificial Analysis Coding Agent Index v2.1에서 Perplexity CLI의 60.2점을 소개했다. 해당 구성은 Gemini 4 Carbon의 코드 작성과 Claude Opus 5.5의 검토를 결합한 것이다. 이는 단일 모델의 성능 평가가 아니라 코드 에이전트 전체 환경을 평가한 점수다. 이후 공개되는 모델이나 다른 추론 강도에서도 같은 순위를 보장하지 않는다.

유용한 적용 방식은 반복 가능한 테스트를 실행하고, 검토 모델이 지적한 문제와 실제로 재현된 문제를 구분하는 것이다. 마지막으로 사람이 테스트 결과와 변경 내용을 확인해야 한다. 이번 글은 공식 기능 설명 및 발표 수치를 정리한 것으로 독립 코딩 시험은 수행하지 않았다. 사용량은 플랜의 Computer 할당량에 포함된다.

## 출처

- [Perplexity 공식 발표](https://www.perplexity.ai/en-GB/hub/blog/introducing-perplexity-for-engineering)
- [Perplexity Engineering 도움말](https://www.perplexity.ai/help-center/en/articles/2026121702-what-is-perplexity-for-engineering)
