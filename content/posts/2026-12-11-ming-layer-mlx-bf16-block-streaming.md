---
title: "Ming Layer MLX, Apple Silicon에서 이미지 레이어를 분리하는 독립 포트"
date: 2026-12-11T22:20:00+09:00
tags: ["MLX","Apple Silicon","이미지 편집"]
summary: "BF16 확산 모델을 블록별로 읽어 해당 단계의 최대 메모리를 줄였습니다."
draft: false
---

Ming Layer MLX는 inclusionAI의 Ming-Image-0.2-Design-Layer를 Apple Silicon에서 실행하는 독립 포트입니다. 이미지를 각각 편집할 수 있는 투명 RGBA 레이어와 다시 합친 이미지로 내보냅니다. 새로 학습한 모델은 아니며, 확산 트랜스포머의 BF16 가중치를 한꺼번에 메모리에 올리지 않고 블록별로 읽습니다.

개발자가 공개한 M1 Max 32GB 비교에서 512 해상도·2개 레이어의 **첫 업데이트 단계**에 한해 확산 트랜스포머 최대 메모리가 **11.99GiB에서 0.89GiB**로 줄었습니다. 시간은 21.94초와 21.96초로 비슷했습니다. 전체 앱의 RAM이나 이미지 완성 시간, 다른 해상도의 최소 사양을 말하는 수치가 아닙니다.

공식 README는 macOS 26 이상과 약 37.6GB의 체크포인트 저장 공간을 안내합니다. 고해상도 다층 작업은 수십 분이 걸릴 수 있고, 가려진 부분은 원본을 복원하는 것이 아니라 모델이 새로 채웁니다. MIT 포트지만 제작에 적용하기 전 레이어 경계와 가려진 부분을 확인할 필요가 있습니다.

출처: [개발자 저장소와 비교 방법](https://github.com/kikutadev/ming-layer-mlx) · [배포 가중치와 라이선스](https://huggingface.co/kikuta/Ming-Image-0.2-Design-Layer-MLX)
