---
title: "Color 음성 비서: 말이 끝났는지 판단하는 시간을 줄인 베타 설계"
date: 2026-12-11T15:50:00+09:00
draft: false
tags: ["음성 AI", "LiveKit", "vLLM", "Hugging Face"]
summary: "Smart Turn v3.2로 교체한 내부 실험에서 판단 대기 중앙값이 92ms에서 36ms로 줄었다."
---

Color와 Hugging Face가 공개한 베타 설계는 말하는 도중 잠깐 쉰 것인지 실제로 발화를 끝낸 것인지 구분하는 데 초점을 맞췄다. Silero VAD가 멈춤을 감지하면 Pipecat Smart Turn v3.2가 음성을 분석하고, 그동안 Qwen3-ASR은 전사를 마무리한다. LiveKit Agents는 두 결과와 대기 정책을 사용해 응답할 시점을 정한다.

## 같은 녹음으로 비교한 결과

Color의 내부 비교에서 검출기 호출을 기다린 중앙값은 92→36ms, 마지막 음성 샘플에서 에이전트가 턴을 넘겨받기까지는 585→529ms였다. 사용자가 말을 이어가는 사례에서 먼저 응답에 들어간 비율은 33%→25%였다. 36ms는 전체 응답 지연이나 첫 음성 출력 시간이 아니다. 8.68MB는 이 실험의 ONNX 턴 검출기 크기이지 전체 서비스 메모리가 아니다.

## 운영에서 참고할 점

Color는 자체 미세조정 Qwen3-TTS에 필요한 화자 임베딩과 참조 오디오 코드를 약 11KB 프로필로 따로 묶어, 음색을 유지하면서 기본 vLLM-Omni 이미지로 돌아갔다. 립싱크는 별도 Charsiu 정렬 단계로 둔다. 공개 프레임워크를 썼다고 베타 제품 전체나 맞춤 음성 체크포인트가 공개되거나 기기 내에서만 실행된다는 뜻은 아니다. 한국어 턴 판단의 독립 비교도 이 글에는 없다.

- [Color·Hugging Face 기술 공개](https://huggingface.co/blog/color-speech)
- [Hugging Face speech-to-speech](https://github.com/huggingface/speech-to-speech)
