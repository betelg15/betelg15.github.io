---
title: "AMD의 ComfyUI INT8 실측: R9700에서 영상 생성 320초→174초"
date: 2026-12-10T05:40:24+09:00
slug: comfyui-r9700-int8-comfykitchen-benchmark
tags: [AMD, ComfyUI, Radeon, INT8]
draft: false
---

[AMD와 ComfyUI 개발진](https://www.amd.com/en/blogs/2026/generative-ai-comfyui-84-faster-radeon-ai-pro-r9700.html)이 Radeon AI PRO R9700 32GB에서 INT8 생성 작업을 비교했다. MiniMax H3 영상 생성은 320초에서 174초로 줄었다. AMD가 말한 ‘84% 빠름’은 처리 속도 기준이다. 기다리는 시간으로 보면 약 46% 감소다.

비교는 ComfyUI 0.37.0에 PyTorch SDPA를 쓴 구성과 0.44.2에 ComfyKitchen Attention을 쓴 구성 사이에서 이뤄졌다. 드라이버는 Adrenalin 26.10.1이었고, AMD에 따르면 새 버전은 지원되는 INT8 연산을 개선했으며 별도 옵션으로 ComfyKitchen Attention도 켤 수 있다.

여러 설정이 동시에 바뀐 비교라 84% 전부를 한 최적화에 돌릴 수는 없다. 영상 수치는 기준 1회와 업데이트 후 2회 측정이다. 다른 GPU·정밀도·워크플로에 같은 개선 폭을 기대하기보다, 같은 작업 파일과 출력 설정을 두고 시간을 직접 재는 것이 맞다.
