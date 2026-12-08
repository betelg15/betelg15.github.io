---
title: "알리바바 HappyWan 공개: 최대 45초 영상과 입력 영상 과금"
date: 2026-12-08T12:50:00+09:00
slug: "alibaba-happywan-video-api"
tags: ["Alibaba", "영상 생성", "HappyWan"]
summary: "HappyWan은 최대 45초 영상 생성을 지원한다. Alibaba Cloud 싱가포르 표준 모델은 1080p 영상의 입력과 출력에 각각 초당 0.20달러를 과금한다."
---

알리바바의 영상 생성 모델 **HappyWan**이 Alibaba Cloud Model Studio와 fal에서 제공되기 시작했다. Model Studio의 표준 모델 문서에는 480p·720p·1080p와 최대 45초 생성이 명시돼 있다. 텍스트로 새 영상을 만들거나, 첫·끝 프레임을 이미지로 지정하거나, 이미지·영상·오디오를 참고 자료로 사용하고 기존 영상을 연장할 수 있다.

## 1080p 초당 0.20달러는 어느 가격인가

Alibaba Cloud **싱가포르 리전의 표준 모델 정가**다. 입력 영상과 출력 영상에 각각 초 단위로 과금한다. 영상 입력 없이 1080p 10초를 만들면 출력 요금은 2달러다. 과금 대상인 5초짜리 영상도 입력했다면 같은 단가에서 입력분 1달러가 더해진다. 리전과 서비스 제공처에 따라 가격이 달라질 수 있어, 다른 모델과 비교할 때도 해상도뿐 아니라 입력 영상 과금과 재시도 횟수를 맞춰야 한다.

개발팀에서 시범 적용한다면 길이부터 늘리기보다 첫·끝 프레임을 고정한 짧은 클립에서 장면 연속성을 보는 편이 낫다. 최대 45초는 규격상의 상한이며, 긴 구간에서도 인물이나 배경이 계속 일관적이라는 보장은 아니다.

[Alibaba Cloud 모델·요금 문서](https://www.alibabacloud.com/help/en/model-studio/happywan) · [fal의 HappyWan API](https://fal.ai/models/alibaba/happy-wan/text-to-video)
