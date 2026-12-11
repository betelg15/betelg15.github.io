---
title: "Viggle의 HappyWan·Prime, 최대 45초 영상과 참조 영상 크레딧 차이"
date: 2026-12-12T03:10:00+09:00
tags: ["Viggle","HappyWan","영상 생성"]
summary: "일반과 Prime 모두 2~45초를 지원하지만, 1080p에서 참조 영상의 과금 방식이 다릅니다."
draft: false
---

Viggle이 HappyWan과 Mix V5를 함께 쓰는 작업 흐름을 소개했습니다. 모델 문서에서 HappyWan과 Prime은 모두 2~45초 영상을 한 번에 생성하며, 480p·720p·1080p를 지원합니다. 네이티브 오디오는 영상 생성의 일부입니다.

Viggle 표 기준 1080p 일반 HappyWan은 출력과 참조 영상이 각각 초당 5 크레딧입니다. Prime은 출력 초당 7, 참조 영상 초당 4.2 크레딧으로 분리돼 있습니다. 참조 영상 길이가 길면 출력 길이만으로 견적을 낼 수 없으므로 제출 전 버튼에 표시되는 총액을 확인하는 편이 낫습니다.

Viggle은 Alibaba 직접 API의 타임스탬프 편집과 클립 연장이 자사 Video 탭에는 아직 연결되지 않았다고 설명합니다. Mix V5의 인물 교체 흐름은 별도 도구이며, 생성 영상 최대 길이가 그 도구의 입력 한도와 같다는 뜻은 아닙니다.

- [Viggle 공식 모델 사양과 과금표](https://viggle.ai/models/happywan)
- [Viggle의 통합 소개](https://x.com/ViggleAI/status/2131443649301131289)
