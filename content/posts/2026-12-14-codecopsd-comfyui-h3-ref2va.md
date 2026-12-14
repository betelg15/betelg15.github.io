---
title: "CodecOPSD의 MiniMax H3 영상 가속: ComfyUI에서 초안과 최종본을 나눠 쓰는 법"
date: 2026-12-14 15:10:00 +0900
tags: ["ComfyUI", "MiniMax", "Video Generation", "Inference"]
summary: "참조 토큰을 줄이는 CodecOPSD와 ComfyUI의 세 가지 프리셋을 속도·품질·라이선스 기준으로 비교한다."
---

MiniMax H3의 참조 영상 생성은 여러 이미지와 영상을 입력할수록 모델이 처리할 조건 토큰이 많아진다. CodecOPSD는 이미지·영상의 중복 정보를 코덱으로 찾아 일부 조건 토큰을 덜어내고, 남은 토큰으로 원래 모델의 출력을 따라가도록 LoRA를 학습한다. 출력 영상의 해상도를 낮추는 것과는 다른 최적화다.

## 16GB GPU에서 숫자가 의미하는 것

개발팀의 RTX 5080 16GB 측정에서 480p 작업의 평균 전체 시간은 기본 ComfyUI 템플릿 475초, Standard 126초, Extra 54.3초, Extreme 25.1초였다. 이미 모델을 불러온 상태에서 36개 사례를 실행한 평균이다. 참조 개수와 길이가 섞여 있고, 단계 수·어텐션·저장 방식도 달라져 토큰 가지치기만의 속도 향상은 아니다. 같은 16GB라도 RTX 4080이나 다른 운영체제에서 이 시간이 보장되지는 않는다.

가장 빠른 설정이 가장 안정적인 것은 아니다. 제작진의 480p 평가에서 가장 빠른 Extreme은 명백한 실패가 36개 중 3개였고, Extra는 1개였다. 평가자가 생성형 모델이고 비교 기준은 연구팀의 데모 출력이어서 결과를 독립적인 품질 평가로 볼 수는 없다.

## 초안과 최종본을 분리하기

Extra는 6단계를 유지하면서 어텐션과 영상 저장을 최적화한다. 문서 기준 ComfyUI 0.44.0 이상과 추가 파일이 필요하다. Extreme은 pi-H3의 2단계 생성과 별도 디코더를 쓰며 ComfyUI-piFlow가 필요하다. 권리를 확보한 짧은 참조 영상으로 Extreme에서 후보를 고르고, 최종 컷은 같은 입력을 Extra나 Standard에서 다시 돌려 빠른 움직임의 잔상·깜박임·참조 동작 반영을 비교하는 편이 낫다. 처음 실행과 반복 실행 시간을 따로 메모하면 모델 로딩 시간과 실제 작업 시간을 혼동하지 않는다.

코드 공개가 상업적 자유 이용을 뜻하지 않는다. 저장소는 연구 용도로 코드를 허용하지만 상업 이용에는 별도 라이선스가 필요하다고 명시한다. H3와 연결 가중치는 각 MiniMax Community License 조건도 확인해야 한다.

- [ComfyUI 통합 문서와 제작진 벤치마크](https://github.com/Kiteretsu77/CodecOPSD/blob/main/comfyui/README_H3_Ref2VA.md)
- [연구 논문](https://arxiv.org/abs/2611.31184)
- [CodecOPSD 코드 및 라이선스](https://github.com/Kiteretsu77/CodecOPSD#license-and-citation-)
