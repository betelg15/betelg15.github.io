---
title: "AIHubMix에 Qwen Audio 3.1 TTS Flash·Plus 추가"
date: 2026-12-11T16:00:00+09:00
draft: false
tags: ["음성 합성", "Qwen", "API"]
summary: "Flash와 Plus는 서로 다른 API 모델이다. 응답 시간과 표현 품질은 실제 한국어 문장으로 확인할 필요가 있다."
---

AIHubMix가 Qwen Audio 3.1 TTS의 Flash와 Plus를 모델 카탈로그에 올렸다. Alibaba Cloud 원문에서 Flash는 실시간 응답과 스트리밍 합성, Plus는 더 정교한 표현을 요구하는 콘텐츠 제작에 초점을 둔다. Plus도 스트리밍을 지원하므로 배치 전용이라는 뜻은 아니다. 두 모델 페이지에서 지시문과 태그에 따른 표현 조절을 안내한다.

대화형 앱은 생성 완료 시간보다 첫 재생 가능 오디오와 끼어들었을 때의 중단 시간을 보는 편이 낫다. 더빙에서는 수치·고유명사의 오독, 긴 화자의 톤 유지, 무음 구간 제어를 따로 평가할 수 있다. 한국어 발음이나 소음 조건에서의 개선 폭은 독립 확인되지 않았다. 복제용 음성은 당사자의 동의를 전제로 해야 한다.

이번 변경은 AIHubMix에서 두 API를 노출한 것이며, 가중치 공개나 기기 내 실행을 뜻하지 않는다. 호출 자격·한도·리전·요금과 캐릭터 입력 제약은 사용하는 제공자의 문서를 확인해야 한다.

- [AIHubMix Flash](https://aihubmix.com/model/qwen-audio-3.1-tts-flash) / [Plus](https://aihubmix.com/model/qwen-audio-3.1-tts-plus)
- [Alibaba Cloud Flash](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-tts-flash) / [Plus](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-tts-plus)
