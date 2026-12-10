---
title: "LongCat-AudioDiT2: 두 단계 음성 합성의 속도와 정확도 비교"
slug: "longcat-audiodit2-two-step-tts-h800"
date: 2026-12-11T03:10:00+09:00
draft: false
tags: ["음성 합성","Meituan","확산 모델"]
summary: "Meituan의 NAR 3.5B·AR 2.5B 공개 가중치를 비교했다. H800 처리량과 첫 음성의 지연은 다른 수치다."
---

Meituan이 LongCat-AudioDiT2의 비자기회귀(NAR) 3.5B와 블록 자기회귀(AR) 2.5B 음성 합성 모델을 공개했다. 두 계열 모두 음성 보상으로 미세 조정한 NFT 체크포인트와, 생성 단계를 줄이는 증류를 함께 적용한 2단계 DMDR 체크포인트를 제공한다.

## 숫자는 어떤 조건에서 나왔나

모델 카드의 Seed-ZH 처리량 실험은 NVIDIA H800 한 장과 LoRA 어댑터를 사용했다. 2단계 NAR는 RTFx 33.62, AR은 11.46이었다. RTFx는 생성된 음성 길이를 계산 시간으로 나눈 값으로, 실제 앱에서 첫 음성이 들리기까지의 지연을 뜻하지 않는다.

2단계 버전의 영어 단어 오류율은 NAR 1.31%, AR 1.58%였지만 일반 중국어 문자 오류율은 NAR 1.29%, AR 1.13%로 순서가 반대였다. 어려운 중국어 하위집합에선 NAR 4.72%, AR 7.02%였다. 발음 오류율과 목소리 유사도는 다른 항목이고, 이 표에는 한국어 평가가 없다.

실제 적용에선 목표 언어의 발음, 첫 음성 시작 시간, 요청이 겹칠 때의 처리량을 따로 평가할 만하다. 모델 가중치는 MIT, 함께 묶인 UMT5 구성요소는 Apache 2.0이다. 사람의 목소리를 사용한 합성에는 별도로 권한과 동의가 필요하다.

출처: [Meituan NAR 모델 카드](https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-NAR-3.5B) · [AR 모델 카드](https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-AR-2.5B)
