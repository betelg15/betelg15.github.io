---
title: "Phonon Nano 공개: 8.4 MB 영어 음성 인식과 디코딩별 정확도"
date: 2026-12-12T02:50:00+09:00
tags: ["음성 인식","로컬 AI","ASR"]
summary: "영어 7개 데이터셋 평균 WER은 빔 탐색 14.59%, 탐욕 디코딩 15.98%입니다."
draft: false
---

Fermion Research가 영어 전용 음성 인식 모델 Phonon Nano를 공개했습니다. 8.4 MB 가중치로 대소문자와 문장부호를 포함한 텍스트를 출력합니다. 별도로 공개된 다국어 음성 합성용 Gradium Phonon과는 다른 제품입니다.

공식 모델 카드의 영어 공개 데이터셋 7개 평균 단어 오류율은 빔 크기 5에서 14.59%, 탐욕 디코딩에서 15.98%입니다. 같은 자료에서 Whisper-tiny.en은 15.85%이므로, 더 빠른 탐욕 방식에서도 정확도 우위가 유지된다는 뜻은 아닙니다. AMI 회의 데이터에서만 보면 Phonon Nano가 Whisper-base.en보다 낮은 오류율을 보였지만, 일곱 데이터셋 전체 평균은 Whisper-base.en이 더 낮았습니다.

M5 MacBook에서 한 시간 분량을 1.8초에 처리했다는 수치는 제작사 네이티브 커널 측정입니다. 브라우저 데모와 다른 하드웨어, 실시간 마이크에서의 첫 자막 지연을 이 숫자로 추정하면 안 됩니다. 가중치는 Fermion Community License 1.0이며, 상업 배포 전에 업체의 매출·조달 조건과 제품 이용 조건을 확인해야 합니다. 한국어 정확도 수치는 해당 모델 카드에 없습니다.

- [Fermion 공식 기술 발표](https://fermionresearch.com/research/phonon-nano/)
- [공개 가중치와 평가표](https://huggingface.co/FermionResearch/Phonon-Nano)
