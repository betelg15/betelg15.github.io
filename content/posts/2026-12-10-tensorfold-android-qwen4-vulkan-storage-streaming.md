---
title: "TensorFold 안드로이드 프리뷰: 47GB Qwen4를 12GB RAM 폰에서 실행"
date: 2026-12-10T06:10:02+09:00
slug: tensorfold-android-qwen4-vulkan-storage-streaming
tags: ["TensorFold","Qwen","Android","Inference"]
draft: false
---

TensorFold 안드로이드 프리뷰가 Galaxy S26 Ultra와 Z Fold8에서 Qwen4-35B-A3B를 오프라인으로 실행하는 소스와 개발자 측정값을 공개했습니다. 두 기기 모두 RAM 12GB로, 약 47GB인 모델 전체를 메모리에 올린 것은 아닙니다.

## 47GB는 RAM이 아니라 저장공간

항상 쓰는 가중치는 메모리에 남기고, 혼합 전문가(MoE) 층에서 해당 토큰에 필요한 전문가 가중치만 내장 저장장치에서 읽습니다. 최근 사용분은 크기가 제한된 캐시에 둡니다. 공개 프리뷰는 Vulkan으로 GPU를 사용하며 현재 CPU 대체 경로는 없습니다.

## 개발자가 공개한 속도와 한계

6개 짧은 프롬프트에서 출력 생성 속도는 S26 Ultra **8.80~10.74토큰/초**, Z Fold8 **7.56~11.54토큰/초**였습니다. 두 기기 모두 Adreno 840을 탑재했고, 테스트마다 프로세스를 새로 시작하고 기기를 식힌 뒤 측정했습니다. 이 수치는 입력 처리 시간이나 장시간 사용 중 속도를 뜻하지 않습니다. 배터리 소모와 다른 기기 호환성도 이 표로 판단할 수 없습니다.

측정에는 4비트 가중치 설정과 다음 토큰을 미리 추정하는 보조 헤드를 사용했습니다. 개발팀의 192토큰 비교에서 기본 4비트 설정은 8비트 CPU 기준과 최상위 토큰이 **165/192**개 일치했습니다. 이는 정답률은 아니지만, 위 속도를 얻은 설정을 원본과 동일한 출력이라고 볼 수는 없다는 뜻입니다. 앱 소스는 AGPL-3.0, 추론 엔진은 Apache 2.0입니다.

출처: [TensorFold 안드로이드 저장소와 측정표](https://github.com/ThinkOffApp/tensorfold-android#measured-numbers) · [개발자 데모](https://x.com/petruspennanen/status/2130764442568704094)
