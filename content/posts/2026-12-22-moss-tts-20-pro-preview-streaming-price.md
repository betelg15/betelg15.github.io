---
title: "MOSS TTS 2.0 Pro Preview: 영어 선호도 상위권과 문자당 과금 범위"
date: 2026-12-22 00:52:00 +0900
slug: "2026-12-22-moss-tts-20-pro-preview-streaming-price"
tags: ["TTS","음성 AI","API"]
summary: "MOSS의 단일 화자 합성 모델을 공식 요금, 동시 요청 제한, 영어 음성 선호도 평가로 나눠 확인했다."
---

MOSS의 단일 화자 합성 모델 MOSS-TTS-2.0-Pro-Preview는 12월 15일자 스냅샷을 제공한다. [공식 API 문서](https://platform.moss.cn/en/docs/models/moss-tts-2.0-pro-preview) 기준으로 텍스트와 음성 ID를 받아 오디오를 출력하며, 입력 1만 자당 0.20위안 또는 4크레딧이다. 최종 차감은 크레딧 청구를 따른다.

## 영어 비교에서 상위권, 한국어는 별도 확인

[Artificial Analysis의 영어 Controlled Voice 평가](https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice?accent=en-us)에서 화면 표시 순위는 2위였고 순위 추정 범위는 1~2위였다. 같은 미국·영국 영어 기준 음성 8종을 조건으로 비교한 청취 선호도이며, 한국어 발음 정확도나 모든 음성 분야의 순위가 아니다. 평가 사이트의 100만 자당 2.99달러는 참고용 표기이며, 공급자 문서의 청구 단위와 구분해야 한다.

## 서비스에 붙일 때 볼 한계

음성 출력 스트리밍은 실시간 양방향 음성 대화와 다르다. 공식 모델 문서에는 동시 합성 요청이 사용자당 4개로 표시되며, 분당 70회 제한은 일부 예외 모델을 제외하고 다른 엔드포인트와 공유된다. 이 모델의 멀티 화자 대화 합성이나 WebRTC 실시간 대화는 지원 목록에 없다. 내레이션이나 짧은 답변에는 비교할 만하지만, 실시간 상담을 검토한다면 짧은 한국어 문장과 숫자 발음, 동시 요청에서의 첫 오디오 지연을 별도로 재는 편이 낫다.

[평가 방법](https://artificialanalysis.ai/methodology/text-to-speech) · [공개 소식](https://x.com/devtoolboxnews/status/2134768206954815895)
