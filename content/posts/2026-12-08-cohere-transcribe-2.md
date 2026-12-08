---
title: "Cohere Transcribe 2 공개: 한국어 음성 인식과 단어별 타임스탬프"
date: 2026-12-08T11:00:00+09:00
slug: "cohere-transcribe-2"
tags: ["Cohere", "음성 인식", "오픈 웨이트", "자막"]
summary: "Cohere가 한국어를 포함한 14개 언어를 지원하는 음성 인식 모델 두 종을 공개했다. 두 모델 모두 단어별 시작·종료 시각을 반환한다."
---

Cohere가 12월 7일 음성을 텍스트로 바꾸는 **Transcribe 2**와 경량 모델 **Transcribe 2 Nano**를 공개했다. 각각 20억 개와 4억 5천만 개의 파라미터를 가지며, 두 모델의 가중치는 Apache 2.0 라이선스로 공개됐다. 한국어는 공식 지원 언어 14개에 포함된다.

## 자막을 만드는 과정에서 달라지는 점

두 모델 모두 단어별 시작·종료 시각을 반환한다. 받아쓴 텍스트와 원본 음성의 위치를 연결할 때 별도 정렬 모델을 쓰지 않아도 된다. 다만 읽기 좋은 자막을 만들려면 여전히 문장 단위로 묶고, 줄 길이와 표시 시간을 조정해야 한다. 원문 기록에는 반복이나 머뭇거림을 남기는 verbatim 모드를, 게시용 자막 초안에는 이를 정리하는 clean 모드를 써볼 만하다.

## Nano를 먼저 시험해 볼 만한 경우

Cohere 모델 카드의 공개 영어 평가 데이터셋 7개에서 단어 오류율은 Transcribe 2가 4.39%, Nano가 5.22%, 이전 모델이 6.26%였다. 이 수치는 한국어 녹음에서의 예상 오류율이 아니다. 한국어 자막에 적용한다면 실제 배포할 기기에서 고유명사, 한영 혼용, 배경음이 있는 녹음으로 정확도와 처리 시간을 함께 재는 게 좋다. 회의록에 화자별 이름이 필요하다면 별도의 화자 분리 단계도 고려해야 한다.

두 모델은 Cohere API로 사용할 수 있고, 공개 가중치를 내려받아 Transformers나 vLLM으로 직접 실행할 수도 있다. 민감한 녹음이라면 어디에서 처리하는지부터 정한 뒤 모델 크기를 고르는 편이 낫다.

## 출처

- [Cohere 공식 발표](https://cohere.com/blog/transcribe-2)
- [Cohere 릴리스 노트](https://docs.cohere.com/changelog/transcribe-2)
- [Transcribe 2 모델 카드](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) · [Nano 모델 카드](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
