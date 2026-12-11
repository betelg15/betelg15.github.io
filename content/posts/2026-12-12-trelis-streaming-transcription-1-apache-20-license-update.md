---
title: "Trelis Streaming Transcription 1, 모델 라이선스를 Apache 2.0으로 변경"
date: 2026-12-12T05:30:00+09:00
tags: ["ASR","Trelis","라이선스"]
summary: "이전 PolyForm Small Business 표기와 달리 현재 공식 가중치에는 Apache 2.0이 명시돼 있다."
draft: false
---

Trelis가 **Streaming Transcription 1**의 라이선스를 Apache 2.0으로 변경했다고 공개했다. 현재 Hugging Face 모델 카드와 저장소의 LICENSE도 이 변경을 반영한다. [앞서 쓴 480ms 스트리밍 모델 글](https://betelg15.github.io/posts/2026-12-12-trelis-streaming-transcription-1-480ms/index.html)의 PolyForm Small Business 1.0.0 표기는 당시 상태이며, 현재 배포본에는 더 이상 적용되지 않는다.

## 무엇에 적용되나

변경은 새로 공개된 라이선스가 붙은 모델 가중치에 관한 것이다. 상용 배포를 검토할 때는 가져온 **모델 리비전과 동봉된 라이선스**를 함께 기록하는 편이 좋다. Apache 2.0은 조건을 지키면 상업적 이용과 재배포를 허용하지만, 외부 런타임·별도 모델·호스팅 API 약관까지 바꾸지는 않는다.

개발자는 고정 지연이 중요한 전사 파이프라인에서 계속 480ms 청크를 기준으로 볼 수 있다. 이번 소식은 라이선스 변경이고, 한국어 인식 품질이나 실제 마이크부터 텍스트까지의 지연이 나아졌다는 발표는 아니다.

- [제작자 변경 공지](https://x.com/TrelisResearch/status/2131479138343235753)
- [공식 모델 카드](https://huggingface.co/Trelis/streaming-transcription-1)
- [모델 라이선스 파일](https://huggingface.co/Trelis/streaming-transcription-1/blob/main/LICENSE)
