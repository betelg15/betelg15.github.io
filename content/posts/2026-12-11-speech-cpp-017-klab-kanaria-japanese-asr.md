---
title: "speech.cpp 0.17.0, 일본어 음성인식에 KLab과 Kanaria 추가"
date: 2026-12-11T22:30:00+09:00
tags: ["음성인식","speech.cpp","로컬 AI"]
summary: "두 모델은 문장부호, 디코딩 방식, 가중치 사용 조건이 다릅니다."
draft: false
---

speech.cpp 0.17.0이 일본어 음성인식 모델 두 개를 추가했습니다. KLab-ASR v1.0은 FastConformer의 CTC 출력을 사용하고, Kanaria v1.0은 ONNX에서 가져온 모델로 탐욕 디코딩과 여러 후보를 유지하는 빔 탐색을 지원합니다.

개발자의 asr-ja-bench 보고에서 KLab은 문자 오류율 6.07%, Kanaria는 기본 6.43%·빔 탐색 6.35%였습니다. KLab은 문장부호 없이 출력하고, Kanaria는 문장부호를 포함할 수 있습니다. M5에서 개발자가 보고한 지연 중앙값은 각각 35ms와 51ms지만, 긴 녹음 전체 처리나 사용자가 체감하는 자막 지연을 뜻하지는 않습니다.

런타임 코드의 MIT 라이선스와 모델 가중치 조건은 별개입니다. 특히 KLab 가중치는 CC BY-NC 4.0이므로 상업용 탑재 전에는 제외하거나 별도 권한을 확인해야 합니다. 일본어 벤치마크가 한국어 정확도를 보여주지는 않습니다.

출처: [0.17.0 릴리스](https://github.com/nyosegawa/speech.cpp/releases/tag/v0.17.0) · [개발자 벤치마크 설명](https://x.com/gyakuse/status/2131373499965157680)
