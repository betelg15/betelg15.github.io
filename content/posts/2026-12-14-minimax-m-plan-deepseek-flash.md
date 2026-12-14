---
title: "MiniMax Code의 DeepSeek V4.1 Flash: 구독 모델 목록과 API 지원을 구분해야 한다"
date: 2026-12-14 16:00:00 +0900
tags: ["MiniMax", "DeepSeek", "Coding Agents", "API"]
summary: "MiniMax 공식 요금표에 표시된 DeepSeek V4.1 Flash를 확인하고, 앱에서 쓰는 것과 외부 API에서 쓰는 것의 차이를 정리한다."
---

12월 14일 기준 MiniMax의 공식 Code 요금표에서 DeepSeek V4.1 Flash가 텍스트 모델로 확인된다. 이는 DeepSeek가 새 모델을 발표했다는 소식이 아니라, MiniMax 쪽에서 해당 모델을 선택할 수 있는 경로가 생겼다는 소식이다. 요금표에는 사용할 수 없는 열도 있어 앱에 가입했다고 모든 계정에서 바로 쓸 수 있는 것은 아니다.

## 5시간 제한 제외는 무제한과 다르다

MiniMax Code는 일부 요금제에서 DeepSeek Flash가 5시간 단위 사용량을 소모하지 않는다고 안내한다. 특정 시간 단위의 한도에서 제외된다는 말이지, 월간 총량·동시 요청·요청당 제한도 모두 없다는 뜻은 아니다. 구독 계정으로 실제 사용량 차감이나 한국 계정별 제공 여부까지 검증한 것은 아니다.

## 앱에 보이는 것과 API 호출 가능 여부

MiniMax Code의 모델 선택 화면, M Plan의 구독 기능표, API Platform의 토큰 요금제는 서로 다른 확인 지점이다. 앱 요금표에서 이름을 봤다고 기존 클라이언트의 모델 ID만 바꿔도 된다고 가정하면 안 된다. 외부 연동이 목적이라면 해당 API에 공개된 모델 ID와 키 종류, 사용량 차감 위치를 먼저 확인해야 한다. 기존 DeepSeek 직접 연동과 MiniMax 경유 연동이 같은 도구 호출 형식이나 제한을 가진다고 볼 근거도 없다.

기존 구독으로 시험한다면, 민감정보 없는 작은 코드 읽기나 테스트 설명 작업으로 시작해 모델 선택 가능 여부, 첫 응답 시간, 사용량 화면 변화부터 비교하는 편이 낫다. 앱에서 확인된 기능을 제품의 API 경로로 옮기는 작업은 그 다음이다.

- [MiniMax Code 공식 모델·요금표](https://agent.minimax.io/?open_pricing=1)
- [MiniMax M Plan 공식 안내](https://www.minimax.io/m-plan)
- [MiniMax API Platform 토큰 요금제](https://platform.minimax.io/subscribe/token-plan)
