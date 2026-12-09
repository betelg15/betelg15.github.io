---
title: "Hex 로컬 받아쓰기 교정: 문장 전체를 다시 쓰지 않고 군더더기를 표시"
date: 2026-12-10T05:10:26+09:00
slug: hex-local-dictation-cleanup-tagger
tags: [Hex, 온디바이스, 음성인식, 텍스트후처리]
draft: false
---

받아쓰기 앱 Hex의 개발자 [Kit Langton](https://x.com/kitlangton/status/2130751511529664765)이 머뭇거림, 반복, 말하다가 고친 구절을 정리하는 로컬 모델을 소개했다. 이메일 주소나 시간처럼 말로 읽은 항목의 형식을 다듬는 것도 예로 들었다. [모델 배포 페이지](https://github.com/anomalyco/hex/releases/tag/model-cleanup-tagger-3)에는 macOS용 INT8 Core ML과 Windows·Linux용 INT8 ONNX 빌드가 나와 있다. 모델 배포와 앱 버전 출시는 별개다.

## 음성을 글로 바꾸는 모델과 글을 정리하는 모델을 분리

이 모델은 녹음에서 처음부터 문장을 생성하는 음성인식 모델이 아니다. 이미 옮겨진 텍스트에서 지우거나 정리할 구간을 표시하는 태거다. 문장 전체를 새로 생성하는 방식보다 수정 범위가 좁지만, 잘못된 구간에 표시를 붙이면 도움이 되는 반복이나 중요한 단어도 빠질 수 있다. ‘환각이 없다’를 ‘원래 의미를 잃지 않는다’로 받아들이면 안 된다.

[Hex 릴리스 노트](https://github.com/anomalyco/hex/releases)에도 연도를 24시간제 시각으로 바꾸는 문제와 부정 의미를 보존하기 위한 수정이 기록돼 있다. 업무 메모에 적용하려면 사람 이름, 숫자, 부정 표현부터 원문과 대조하는 편이 좋다. 한국어 교정 품질과 지원 범위는 확인되지 않았다.
