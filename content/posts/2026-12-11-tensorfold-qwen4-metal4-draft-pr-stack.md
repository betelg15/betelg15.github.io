---
title: "TensorFold의 Qwen4 Metal 4 최적화, 공개됐지만 아직 릴리스는 아니다"
date: 2026-12-11T22:50:00+09:00
tags: ["TensorFold","Metal","Apple Silicon"]
summary: "M5 Ultra 속도 데모의 변경은 공개 PR에 있으며, 안정 버전과 분리해서 봐야 합니다."
draft: false
---

TensorFold 개발자가 M5 Ultra에서 Qwen4-35B-A3B를 구동한 Metal 4 실험의 변경을 공개했습니다. PR에는 Metal 4 투영 최적화, MoE 다중 행 처리와 라우팅 결합, 여러 후보의 동시 검증, DFlash2 초안 생성 최적화가 나뉘어 있습니다. MTP를 결합한 경로는 명시적으로 실험적입니다.

확인한 PR 다섯 건은 검토 중이거나 초안 상태였습니다. 개발자가 X에서 공유한 속도는 해당 하드웨어와 프롬프트, 후보 생성 설정의 보고값으로, 일반 사용자 안정 버전에서 보장되는 수치가 아닙니다. 여러 요청의 합산 처리량과 한 요청의 실제 응답 속도도 구분해야 합니다.

검토하려면 먼저 현재 배포 버전에 어떤 변경이 포함됐는지 확인해야 합니다. 자체 테스트에서는 동일 모델·문맥·동시성으로 첫 토큰까지의 시간과 생성 속도를 각각 재는 것이 비교에 도움이 됩니다.

출처: [Metal 4 PR](https://github.com/ashhart/TensorFold/pull/7505) · [DFlash2 PR](https://github.com/ashhart/TensorFold/pull/7508) · [실험 MTP 결합 PR](https://github.com/ashhart/TensorFold/pull/7509)
