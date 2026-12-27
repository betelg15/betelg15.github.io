---
title: "OpenAI BSD 추측 후속 원고 8편: 증명 주장과 독립 검증의 범위"
summary: "12월 25일 OpenAI는 수체 위 아벨 다양체의 BSD 전체 공식을 다루는 원고군을 공개했다. 19일 약한 BSD에 대한 MIT의 48개 검증과 이번 주장의 인정 여부는 구분해야 한다."
date: "2026-12-27 19:50:00 +0900"
slug: "2026-12-27-openai-bsd-family-387-proof-verification"
tags: ["AI", "OpenAI", "수학", "Lean", "연구"]
---

## 무엇이 새로 공개됐나

12월 25일자 OpenAI의 공개 수학 연구 저장소 변경 기록에는 BSD(Birch and Swinnerton-Dyer) 추측에 관한 후속 연구군 387이 추가됐다. 12월 27일 X에서 화제가 된 주장을 이 공식 기록과 대조했다. 개발진은 수체 위 모든 아벨 다양체의 L함수에서 수학적으로 예상되는 선도 계수와 소멸 차수에 대한 공식을 증명했다고 주장한다. 타원곡선은 아벨 다양체의 한 종류다.

- 12월 19일 연구군 386: 유리수 위 타원곡선의 랭크와 L함수의 1에서의 소멸 차수가 같다는 약한 BSD에 관한 원고. 일반적인 선도 계수 공식은 남겨 두었다.
- 12월 25일 연구군 387: 수체 위 아벨 다양체를 대상으로 선도 계수까지 다루는 8편의 후속 원고. Artin holomorphy, 산술 코호몰로지 관련 연속 연구, 강한 BSD 등을 포함한다.

## 검증은 어디까지 진행됐나

MIT 수학자 Andrew Sutherland의 독립 검증 기록은 12월 19일 결과를 담은 커밋을 대상으로 한다. 약한 BSD 및 관련 6개 과제에 대해 8개씩, 총 48개 검증을 통과했다고 기록했다. 12월 24일에는 새로 구성한 분리된 기계에서도 동일한 48개 검증을 반복해 통과했다. 이는 Lean의 정리와 검증 조건에 관한 구체적인 성과지만, 12월 25일 공개된 8편 전체의 독립 검토를 의미하지는 않는다.

12월 27일 확인한 Clay Mathematics Institute의 목록에서 BSD는 아직 해결 완료가 아닌 Active problems에 속한다. 따라서 새로운 원고가 공개됐다는 사실, 이전 결과의 형식 검증 통과, 수학계의 최종 인정은 서로 다른 단계다.

## AI 연구의 의미

OpenAI는 저장소의 원고를 공개되지 않은 내부 모델이 생성한 연구 산출물로 설명한다. 모든 원고가 형식 검증을 마친 것은 아니며, 공개 모델의 기능이나 성능으로 곧바로 일반화할 수 없다. 결과를 발표하는 데서 끝나지 않고 정리의 정확한 명세, 사용한 공리, 독립적인 검증 기록을 비교할 수 있게 공개하는 방식이 특히 주목할 지점이다.

## 출처

- [OpenAI 수학 연구 변경 기록: 12월 25일 연구군 387](https://github.com/openai/math/blob/main/history.md)
- [OpenAI 연구 저장소의 검증 범위 및 모델 설명](https://github.com/openai/math)
- [MIT Andrew Sutherland: 약한 BSD 관련 독립 Lean 검증](https://math.mit.edu/~drew/openai-bsd/)
- [Clay Mathematics Institute: 밀레니엄 문제 공식 분류](https://www.claymath.org/millennium-problems/)
- [X에서 발견한 관련 게시물](https://x.com/wilming/status/2137117195016757442)
