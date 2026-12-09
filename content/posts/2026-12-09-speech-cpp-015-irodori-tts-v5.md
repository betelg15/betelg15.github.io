---
title: "speech.cpp 0.15.0, 일본어 Irodori-TTS v5 지원"
date: 2026-12-09T12:20:00+09:00
slug: speech-cpp-015-irodori-tts-v5
tags: ["TTS","speech.cpp","로컬 AI"]
draft: false
---

로컬 음성 엔진 **speech.cpp 0.15.0**이 Aratako의 일본어 음성 합성 모델 **Irodori-TTS v5 Small**을 지원합니다. 새 음성 모델을 speech.cpp 팀이 학습한 것이 아니라, Aratako의 모델을 기존 C++ 엔진에서 사용할 수 있게 한 업데이트입니다.

이번 릴리스는 대본 속 태그로 웃음이나 속삭임 같은 표현을 지정하는 기능, 스타일 설명, 녹음에 이어지는 음성 생성 기능을 지원합니다. 배역별 말투가 필요한 일본어 오디오 콘텐츠에서는 표현을 대본에 직접 넣어 다룰 수 있다는 점이 실용적입니다. 실제 사람의 목소리를 참고하는 기능은 동의를 받은 녹음에만 사용하는 편이 안전합니다.

배포 바이너리는 macOS arm64(Metal), Windows x64(Vulkan), Linux x64(Vulkan·CPU)를 대상으로 합니다. 릴리스에 WebAssembly도 있지만 이 패키지는 Silero VAD용으로 안내되므로, 브라우저에서 Irodori v5도 실행된다는 뜻은 아닙니다. 모델 카드는 일본어와 MIT 라이선스를 명시하며, 한국어 품질이나 기기별 실시간 성능은 이번 확인에서 검증하지 않았습니다.

출처: [speech.cpp 0.15.0 릴리스](https://github.com/nyosegawa/speech.cpp/releases/tag/v0.15.0), [Irodori-TTS v5 Small 모델 카드](https://huggingface.co/Aratako/Irodori-TTS-v5-Small).
