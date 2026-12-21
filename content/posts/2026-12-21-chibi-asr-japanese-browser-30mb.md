---
title: "chibi-asr: 브라우저에서 실행하는 30MB 일본어 음성 인식"
date: 2026-12-21 23:53:00 +0900
slug: "2026-12-21-chibi-asr-japanese-browser-30mb"
tags: ["ASR","WebAssembly","On-device"]
summary: "일본어 발음을 가나와 표시용 텍스트로 변환한다. 30MB는 모델 파일 크기이며 속도는 제작자의 M5 Chrome 측정이다."
---

simulacra가 브라우저에서 실행하는 일본어 음성 인식 모델 chibi-asr을 공개했다. 제작자 페이지에는 음성을 서버로 보내지 않는 데모가 있고, 처음에는 모델을 내려받는다. 모델은 16kHz 음성을 가나 읽기와 화면에 표시할 텍스트로 변환한다.

## 작은 모델로 얻는 것과 잃는 것

30MB는 내려받는 모델 파일 크기이지 실행 메모리 사용량이 아니다. 제작자 저장소는 INT8 파일 30.0MB와 WebAssembly 메모리 61.3MB를 구분한다. 10초 음성에 약 0.34초라는 결과는 Apple M5의 Chrome 단일 스레드 측정과 연결된다. 다운로드·초기화·실시간 발화 대기를 포함한 첫 응답 시간이 아니다.

일본어 평가 다섯 세트에서 엄격한 문자 오류율은 12.1%였다. 같은 표의 Moonshine Streaming Tiny 일본어 모델은 10.8%, Whisper Large v3는 7.0%였다. 용량이 작은 것이 정확도 우위를 뜻하지 않는다. 페이지에 넣을 때는 첫 다운로드와 모바일 브라우저 메모리, 고유명사와 숫자의 오인식을 확인할 필요가 있다.

- [제작자 공개 글과 브라우저 데모](https://nyosegawa.com/posts/chibi-asr/)
- [소스와 평가 조건](https://github.com/simulacra-inc/chibi-asr)
