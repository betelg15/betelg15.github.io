---
title: "Hugging Face Tokenizers 1.0 RC6, 한국어 토큰 오류와 0.23 호환성 수정"
date: 2026-12-11T21:20:00+09:00
tags: ["Hugging Face","토크나이저","Python"]
summary: "기존 Hub 파일은 계속 읽지만 일부 이전 RC의 2.0 파일은 변환을 다시 해야 한다. 정식 1.0은 아니다."
draft: false
---

Hugging Face가 Tokenizers 1.0의 여섯 번째 릴리스 후보를 공개했다. 0.23과 인코딩 결과가 달랐던 Metaspace, BPE 앞 공백 설정, 기존 Oniguruma 정규식 처리 등을 수정했다. 예로 HyperCLOVAX에서는 일부 한글 한 음절에 대해 병합 규칙으로 도달할 수 없는 토큰이 반환되던 문제가 고쳐졌다.

## 업그레이드 전에 볼 점

Hub에서 내려받은 기존 1.0 형식 tokenizer.json은 계속 로드된다. 반면 이전 후보판이 만든 2.0 형식 파일은 정규식 문법 표기나 Metaspace 설정 위치가 바뀌어 불러오지 못할 수 있다. 이런 경우 기존 1.0 원본에서 다시 변환해야 한다. 병렬 처리 설정은 종전 TOKENIZERS_PARALLELISM 환경 변수 대신 바인딩의 스레드 한도 API로 옮겼다. Python 스트리밍 디코더도 생성할 때 토크나이저를 연결하는 형태로 바뀌었다.

토큰 수, 토큰 ID와 문자열 왕복 결과는 별도로 회귀 테스트하는 편이 좋다. 특히 한글·공백·추가 토큰으로 이뤄진 실제 입력을 포함해야 한다. 유지 관리자가 정식판 전 마지막 후보가 될 가능성을 언급했지만, 현재 배포는 사전 릴리스다.

- [공식 RC6 변경 내역](https://github.com/huggingface/tokenizers/releases/tag/v1.0.0-rc.6)
- [PyPI 패키지](https://pypi.org/project/tokenizers/1.0.0rc6/)
