---
title: "Kirinki-Global 공개: 한국어 포함 12개 언어의 135MB 모바일 음성 인식"
date: "2026-12-29 04:50:00 +0900"
slug: "2026-12-29-kirinki-global-on-device-multilingual-asr"
summary: "Feanor Labs가 Cohere Transcribe Nano 기반의 Apache 2.0 음성 인식 모델을 공개했다. 모바일 모델 파일 크기와 실제 메모리 사용량, 한국어 문자 오류율, 영어 받아쓰기 성능을 구분한다."
tags: ["ASR", "On-device AI", "Mobile", "Core ML", "Open Source"]
---

## 무엇이 공개됐나

Feanor Labs의 Kirinki-Global은 Cohere Transcribe 2.0 Nano를 기반으로 모바일 환경에 맞게 압축한 음성 인식 모델이다. 공개 모델 카드는 한국어, 일본어, 중국어와 영어 등 12개 언어를 지원하며 Apache 2.0 라이선스로 배포한다고 명시한다. 전화기, Mac, Python 환경에서 텍스트로 변환하며 일반 받아쓰기와 불필요한 간투사·즉각적인 반복을 줄이는 모드를 구분한다.

## 파일 크기와 메모리의 차이

| 배포 형식 | 파일 크기 |
| --- | ---: |
| Core ML | 135MB ZIP, 압축 해제 142MB |
| Android/portable | 133MB ZIP, 압축 해제 139MB |
| Transformers FP16 | 887MB |

제공사 측정에서 iPhone 15 Pro 메인 앱은 Neural Engine을 사용해 실시간 오디오 길이 대비 약 104배 처리 속도와 312MB 메모리를 기록했다. 키보드 확장에서는 CPU의 5초 분할 프로필로 약 34배, 56MB를 기록했다. Pixel 11은 키보드 프로필 약 29배, 수정된 메모리 페이지(dirty RAM) 33MB로 보고되지만 별도로 139MB 파일 캐시를 사용한다. Mac M3 Pro의 128배 속도 역시 앱 메모리 53MB 외에 Neural Engine 메모리까지 합하면 267MB다. 따라서 33MB 또는 56MB가 모든 환경의 전체 메모리라는 뜻은 아니다.

## 정확도 수치의 해석

FLEURS 8,897개 테스트 음성에서 제공사가 보고한 12개 언어 평균 오류율은 5.39%다. 중국어·일본어·한국어는 문자 오류율(CER), 나머지는 단어 오류율(WER)이므로 언어별 지표가 동일하지 않다.

| 한국어 FLEURS CER | 오류율 |
| --- | ---: |
| Cohere Nano 원본 | 2.67% |
| Kirinki-Global | 2.70% |
| Whisper large-v3 | 2.69% |
| Qwen3-ASR-0.6B | 3.28% |

영어 Open ASR 평가에서는 LibriSpeech를 포함한 구성에서 4.96%, 현재 7개 데이터세트(v1.18) 구성에서는 6.27%를 기록했다. 후자의 비교에서 Whisper large-v3는 7.84%, Cohere Nano 원본은 5.22%다. 12개 언어 평균에서는 Whisper 4.82%가 Kirinki보다 낮다. 즉 모든 언어에서 Whisper를 앞선다고 볼 수 없다. 공식 리더보드 검증 PR은 모델 카드 작성 시점에 아직 열려 있으며 자체 보고 수치다.

## 제품에 적용할 때

iOS Swift, Android Kotlin, Python SDK가 공개되어 있어 서버를 거치지 않는 받아쓰기 앱을 검토할 수 있다. 짧은 발화와 긴 녹음은 다른 실행 프로필을 사용하는 것이 제공사 권장 방식이다. Clean 모드는 간투사 제거에 유용할 수 있으나 긴 자기 정정 표현까지 해결하지는 못하며 숫자 포매터는 현재 영어 중심이다. 말 그대로 기록해야 하는 회의·인터뷰 등에서는 원문 유지 모드가 적합하다. 한국어 고유명사, 숫자, 생활 소음, 긴 휴대폰 녹음과 배터리 사용은 실제 기기에서 추가 검증이 필요하다. 여기서는 모델을 실행하지 않았다.

## 출처

- [Feanor Labs Kirinki-Global 모델 카드 및 평가](https://huggingface.co/FeanorLabs/Kirinki-Global)
- [공개 SDK](https://github.com/Feanor-Labs/kirinki)
