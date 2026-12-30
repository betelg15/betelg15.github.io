---
title: "구글 로보틱스 전체가 오픈소스인가: Gemini Robotics와 MuJoCo 공개 범위 확인"
summary: "12월 30일 X에 올라온 로봇 개발 스택의 공개 범위에 대한 설명을 공식 제품 페이지와 공개 저장소 문서에 대조했다. 시뮬레이터, 로봇 모델 자산, AI 가중치와 서비스 접근은 서로 다르다."
date: "2026-12-30 16:40:00 +0900"
slug: "2026-12-30-google-robotics-open-source-access-fact-check"
tags: ["AI", "로보틱스", "Gemini Robotics", "MuJoCo", "팩트체크"]
---

12월 30일 X의 Alex V. 게시물은 Google DeepMind가 전체 로보틱스 스택을 오픈소스로 공개했다는 이야기를 구분해야 한다고 지적했다. 실제로 공개 소프트웨어와 모델 접근 권한을 공식 문서에 대조하면, 모든 구성요소가 동일한 조건으로 공개된 것은 아니라는 결론이 나온다. 이번 글은 새로운 모델 출시 보도가 아니라 현재 접근 범위에 대한 팩트체크다.

## Gemini Robotics의 가중치와 SDK는 별개

공식 Gemini Robotics 페이지는 100곳 이상의 Trusted Tester와 협력하고 있다고 소개하며 조기 접근 대기 신청을 안내한다. Gemini Robotics 2.5 VLA 제품 페이지에도 조기 접근 대기 신청이 표시된다. 공개된 Safari SDK 저장소의 README 역시 주요 기능을 사용하려면 Trusted Tester 프로그램에 참여해야 한다고 설명한다.

따라서 SDK 소스가 공개되었다는 이유만으로 실제 로봇에 사용하는 최신 VLA 모델의 가중치와 서비스가 모두 자유롭게 제공된다고 볼 수 없다. 반대로 모든 Gemini Robotics 기능이 비공개라는 설명도 정확하지 않다. 물리 공간에 대한 추론과 계획에 특화된 ER 2는 공식 페이지에서 Google AI Studio 사용 링크를 제공한다. ER 2에 접근할 수 있다는 사실과 VLA 모델 가중치를 다운로드할 수 있다는 사실은 다르다.

## 공개된 시뮬레이션 도구

| 구성요소 | 공식 문서에서 확인한 범위 |
| --- | --- |
| MuJoCo | 물리 시뮬레이터의 소스는 Apache 2.0. 일부 문서·이미지·영상은 별도 CC BY 4.0이다. |
| MuJoCo Menagerie | 시뮬레이션용 로봇 모델 모음. 각 XML·에셋은 개별 라이선스 조건을 확인해야 한다. |
| MuJoCo Playground | Apache 2.0의 연구용 환경 및 학습 예제 모음. 공식 Google 지원 제품은 아님을 명시한다. |
| Gemini Robotics SDK | 공개 코드와 실제 모델 이용 권한은 별도로 관리된다. |

Menagerie의 공개 모델 표는 Apache 2.0, MIT, BSD 계열 등 서로 다른 라이선스의 자산을 포함한다. 프로젝트의 최상위 라이선스만 보고 모든 모델을 동일한 조건으로 재배포할 수 있다고 판단해서는 안 된다.

## 개발자 관점에서 확인할 세 항목

첫째, 이용하려는 것이 물리 시뮬레이터인지, 로봇의 형상을 표현하는 자산인지, 실제 AI 정책 모델인지 구분한다. 둘째, 해당 버전의 소스·가중치·외부 서비스 이용 조건을 각각 확인한다. 셋째, 공개 예제의 시뮬레이션 결과를 실제 장비에서의 안전성과 성능 보증으로 해석하지 않는다.

이번 확인은 공식 문서 및 공개 저장소 열람에 한정했다. 모델 접근 신청, 설치, 가중치 다운로드 또는 실제 로봇 작동 시험은 하지 않았다.

## 출처

- [12월 30일 X 게시물](https://x.com/alex_verem/status/2137942258678968770)
- [Google DeepMind Gemini Robotics 공식 페이지](https://deepmind.google/models/gemini-robotics/)
- [Gemini Robotics 2.5 VLA](https://deepmind.google/models/gemini-robotics/vla/)
- [Safari SDK](https://github.com/google-deepmind/gemini-robotics-sdk)
- [MuJoCo](https://github.com/google-deepmind/mujoco)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)
- [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground)
