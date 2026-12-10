---
title: "Tarkh 1.3.0: 라즈베리 파이 5에서 양자화한 Qwen4 35B 실행"
date: 2026-12-10T19:20:00+09:00
slug: "tarkh-130-raspberry-pi5-qwen4-local"
draft: false
tags: ["로컬 AI","Raspberry Pi","Qwen"]
summary: "Tarkh가 라즈베리 파이 5용 추론 엔진과 데스크톱 앱을 공개했습니다. 속도는 개발자가 측정한 특정 구성에서의 값입니다."
---

Tarkh 1.3.0이 라즈베리 파이 5용 로컬 추론 엔진을 공개했습니다. 개발자는 **16GB 파이 5**에서 Qwen4-35B-A3B를 전문가 256개를 유지한 양자화 구성으로 실행해, CLI에서 초당 13.30토큰, 데스크톱 시연에서 10.59토큰을 기록했다고 밝혔습니다. 전문가를 가지치기하지 않았다는 설명은 가중치를 원래 정밀도로 실행했다는 뜻이 아닙니다.

### 개발자가 볼 점

이번 버전에는 Rust 데스크톱 앱, KV 캐시 사용량 표시, 로컬 기기 접속 옵션도 포함됐습니다. 저전력 장비에서 추론을 분리해 보려는 경우 참고할 만하지만, 실서비스에서는 짧은 생성 속도뿐 아니라 긴 입력 처리와 메모리 사용량도 비교해야 합니다.

개발자 X 게시물의 더 높은 속도는 별도 데모 수치입니다. 이 글은 공개 릴리스 노트에서 확인 가능한 1.3.0 수치를 기준으로 삼았으며, 성능을 독립 재현하지 않았습니다. Apple Silicon은 프로젝트 기준 실험적입니다.

출처: [Tarkh 1.3.0 릴리스](https://github.com/RubenTorney/tarkh/releases/tag/v1.3.0), [GGUF 모델 카드](https://huggingface.co/RTorney/Qwen4-35B-A3B-Tarkh-Mobile-GGUF), [개발자 시연](https://x.com/RubenTorney/status/2130949818017104009).
