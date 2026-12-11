---
title: "TensorFold iPhone 프리뷰, 8GB 기기에서 Qwen4 35B를 오프라인으로 실행했다"
date: 2026-12-11T15:40:00+09:00
draft: false
tags: ["iPhone", "온디바이스 AI", "TensorFold"]
summary: "iPhone 16 Pro Max에서 35B MoE를 실행한 개발 프리뷰다. 전부 RAM에 올리는 방식도, 앱스토어 출시도 아니다."
---

ThinkOff의 TensorFold iPhone 공개 프리뷰는 8GB iPhone 16 Pro Max에서 Qwen4-35B-A3B를 실행한다. 필요한 전문가 가중치를 저장장치에서 읽고, 사용 중인 일부를 캐시하는 방식이다. 프로젝트는 비행기 모드의 음성 대화 시연을 공개했다. 공식 README는 차가운 기기의 약 110토큰 짧은 답변을 6.0~6.1 tok/s, 연속 음성 대화를 4.2~5.8 tok/s로 보고한다. 이 수치는 일부 작업 트리 빌드의 결과이며, 공개 앱·엔진 커밋 조합을 사용한 발열 뒤 짧은 실측은 약 4 tok/s였다.

개발 빌드에는 메모리 한도 상향 권한을 포함한 서명과 모델 파일을 위한 약 47GB의 빈 저장공간이 필요하다. 문서의 약 2.1GiB는 iOS가 앱에 합산하는 값이지 모델이 쓰는 총 메모리가 아니다. 파일 매핑을 포함한 실사용은 약 4.3GiB라고 설명한다. 첫 실행의 개발자 서명 확인은 온라인이 필요하며 이후 오프라인 사용이 가능하다는 안내다. 앱스토어 앱은 출시 계획만 표시된다. 앱은 AGPL-3.0-only, 엔진은 Apache-2.0이고 별도 모델 파일도 자체 조건을 따른다.

출처: [iPhone 프리뷰와 측정 조건](https://github.com/ThinkOffApp/tensorfold-iphone)
