---
title: "TinyASR Apache 2.0 전환 확인: Kirinki와 온디바이스 음성인식 비교에서 봐야 할 조건"
date: "2026-12-30 12:50:00 +0900"
slug: "2026-12-30-tinyasr-apache2-kirinki-comparison"
summary: "12월 29일 Telegram TinyASR 저장소의 라이선스 파일과 모델 카드가 갱신됐다. 30일 Kirinki 개발자의 비교 발표를 계기로 언어팩 크기, 평가 조건과 모바일 메모리를 구분했다."
tags: ["TinyASR", "Kirinki", "ASR", "On-device AI", "Open Source"]
---

## 새로 확인된 사실: 라이선스 변경

TelegramMessenger의 TinyASR 모델 저장소는 12월 29일 LICENSE와 README를 수정했다. 공개 커밋 기록에는 LICENSE 수정(044d057), 이전 예외 파일 삭제(06594b0), 후속 README 수정이 남아 있다. 현재 모델 카드의 라이선스 표기와 본문은 INT4 모델과 float32 체크포인트까지 Apache 2.0 대상으로 명시한다. 엔진의 GitHub 저장소도 Apache 2.0을 표시한다.

이전 TinyASR 공개 시점의 GPL 표기만으로 현재 상태를 판단하면 달라진 조건을 놓칠 수 있다. 앱에 배포할 때는 실제로 채택한 버전 및 모델 파일의 라이선스와 제3자 구성 요소의 표시 조건을 별도로 확인해야 한다.

## 12월 30일 Kirinki 개발자 비교

Feanor Labs 창업자 Max Grev가 X에서 TinyASR과 Kirinki의 실험을 발표했다. 영어에서는 Kirinki-110M v2 7.84%, Kirinki-Global 5.91%, TinyASR 14.72%의 오류율을 보고했다. 다국어에서는 공통 Open ASR 언어 7개 중 6개에서 Global이 앞섰으며, 8개 평가 트랙 평균은 6.36% 대 9.73%라고 설명했다. 이 수치는 경쟁 모델을 개발한 회사의 발표이며, 이번 비교의 전체 원시 로그나 동일 조건의 독립 재현은 확인하지 못했다.

12월 26일 공개한 Feanor Labs 자체 기술 자료에서도 평가 집합에 따라 점수가 달라진다. Open ASR v1.18에서는 Kirinki-Global 6.27%, 110M 계열 8.68%였고, LibriSpeech 포함 집합에서는 각각 4.96%, 6.72%였다. 새 소셜 게시물의 수치를 이전 표와 그대로 섞어 비교할 수 없는 이유다.

## 크기와 메모리 비교의 함정

- TinyASR은 언어팩 하나당 약 30–38 MiB이며 38개 팩으로 언어 및 문자 변형을 폭넓게 지원한다. Kirinki-Global은 12개 언어를 묶은 단일 135 MB Core ML 다운로드다. 여러 언어팩을 합산한 약 301 MiB와 단일 팩을 비교하면 설치 용량의 의미가 달라진다.
- TinyASR 공식 모델 카드에는 약 100 MiB RAM, 엔진 README에는 약 120 MiB라는 값이 보인다. 버전과 측정 범위를 확인해야 한다. Feanor Labs는 Kirinki-Global의 iOS 키보드 56 MB, iPhone 15 Pro 본앱 312 MB를 따로 보고했다. 동일한 모델이라도 실행 경로에 따라 메모리가 크게 다르다.
- X 게시물의 모바일 CPU 2배 속도 주장 역시 정확한 기기와 스레드, 언어, 디코딩 설정을 통제한 결과인지 검증하기 전에는 일반화하지 않는 편이 맞다.

## 제품에 적용할 때

한국어 단일 언어 중심이면 TinyASR의 개별 언어팩이 유리할 수 있고, 여러 언어를 자동 감지하는 앱이라면 Kirinki-Global도 비교할 후보가 된다. 실제 앱 환경에서 동일한 30–100개 녹음으로 문자 오류율, 첫 부분 인식 지연, 최종 인식 시간, 최고 메모리, 발열을 함께 측정하는 것이 좋다. 특히 한국어 CER과 영어 WER은 평가 단위가 다르므로 그대로 합산하지 않는다.

## 출처

- [Max Grev의 비교 발표 (12월 30일)](https://x.com/max_grev/status/2138001892412424659)
- [Feanor Labs Kirinki 기술 자료 (12월 26일)](https://auri.ai/research/kirinki/)
- [TelegramMessenger TinyASR 모델 카드](https://huggingface.co/TelegramMessenger/TinyASR)
- [TinyASR 커밋 이력](https://huggingface.co/TelegramMessenger/TinyASR/commits/main)
- [TinyASR 엔진 및 라이선스](https://github.com/dkaraush/tinyasr)
- [TinyASR 자체 공개 평가](https://dkaraush.github.io/tinyasr/benchmark.html)
