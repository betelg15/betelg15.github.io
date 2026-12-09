---
title: "Solar Mini 4.5 독립 평가와 FlashSDA 공개: 점수와 속도가 뜻하는 것"
date: 2026-12-09T10:51:32+09:00
slug: "upstage-solar-mini-45-flashsda-benchmark"
tags: ["Upstage", "Solar Mini", "AI 벤치마크"]
draft: false
---

12월 3일 출시된 업스테이지의 **Solar Mini 4.5**가 12월 8일 Artificial Analysis 독립 평가에 추가됐습니다. 평가사 모델 페이지의 종합 점수는 반올림해 24점입니다. 업스테이지 측이 공개한 소수점 비교는 Solar Mini 4.5 24.45점, Qwen4 35B A3B의 Xhigh 설정 24.7점입니다. 종합 지표에서 가까웠다는 뜻이지, 개별 업무 성능이나 비용까지 같다는 뜻은 아닙니다. 같은 모델 페이지는 평가 과제당 평균 비용을 1.02달러로 표시합니다. 이는 평가 기준의 평균이고 실제 서비스의 요청당 가격은 아닙니다. [독립 평가](https://artificialanalysis.ai/models/solar-mini-4-5) · [업스테이지 공개 설명](https://x.com/SungKimUp/status/2130459050588676276)

### FlashSDA가 빠르게 한 것은 학습과 입력 처리

Solar Delta Attention(SDA)은 선형 어텐션이 이전 정보를 얼마나 유지할지 결정하는 값을 키 채널 16개마다 하나씩 공유합니다. 채널마다 다른 값을 쓰는 대신 그룹 단위로 처리해 행렬곱을 활용하는 설계입니다. 연구팀은 B200에서 8천 토큰 시퀀스를 처리하는 순전파·역전파 커널이 비교 기준인 Flash Linear Attention의 KDA 커널보다 약 3배 빨랐고, 별도의 35B 모델 사전학습 실험에서는 경과 시간이 24.3% 줄었다고 보고했습니다. 전자는 커널 비교, 후자는 전체 학습 실험이며 둘 다 API 응답이나 출력 생성 속도가 3배 빨라졌다는 의미는 아닙니다. [연구 프리프린트](https://arxiv.org/abs/2612.08728)

공개된 **FlashSDA** 코드는 MIT 라이선스입니다. 현재 저장소는 B200 같은 SM100 GPU를 대상으로 하며 학습과 프리필(입력 문맥을 먼저 처리하는 단계)을 지원합니다. 토큰을 하나씩 생성하는 디코드 커널과 논문에서 언급한 vLLM·SGLang 플러그인은 공개 코드에 포함돼 있지 않습니다. Solar Mini 4.5가 FP8로 A100 80GB 한 장에 올라간다는 제품 안내는 이 공개 커널이 A100에서 동작한다는 의미가 아닙니다. [FlashSDA 저장소](https://github.com/UpstageAI/FlashSDA) · [Solar Mini 4.5 출시 안내](https://www.upstage.ai/blog/en/solar-mini-4-5)
