---
title: "Orono Tiny, Mac M2 CPU에서 일본어 OCR을 초당 1.83쪽 처리"
date: 2026-12-11T21:50:00+09:00
tags: ["OCR","로컬 AI","일본어"]
summary: "개발자가 공개한 47MB급 OCR은 일본어 인쇄물 처리에 초점을 맞췄습니다."
draft: false
---

12월 11일 Orono Tiny 개발자가 경량 일본어 OCR 모델과 코드를 공개했습니다. 약 47MB의 모델 묶음으로 행 검출·문자 인식·읽기 순서 정리를 수행하며, 개발자는 Mac M2 CPU에서 GPU 없이 실행했습니다.

개발팀의 VJRODa 61쪽 평가에서 자체 읽기 순서를 사용한 Mac M2 경로는 **1.83쪽/초, 문자 오류율 2.91%**였습니다. L40S에서 다른 읽기 순서와 배치 크기 16을 사용한 터보 경로는 **30.6쪽/초, 오류율 3.96%**였습니다. 하드웨어뿐 아니라 처리 방식도 다르므로 이 둘의 속도 비율을 GPU 교체 효과로 읽으면 안 됩니다.

모델은 일본어 인쇄 문서에 맞춰졌습니다. 표·수식·손글씨에는 그대로 같은 정확도를 기대할 수 없고, 일본어 결과가 한국어 OCR 성능을 입증하지도 않습니다. MIT 공개물을 도입한다면 실제 문서에서 줄 순서가 뒤섞이거나 읽어야 할 영역이 빠지는 경우를 문자 오류율과 별도로 세는 편이 좋습니다.

출처: [개발자 발표와 평가 표](https://mori-kamiyama.github.io/blog/orono-tiny-release/) · [코드](https://github.com/Mori-kamiyama/orono-ocr) · [모델](https://huggingface.co/Mori-kamiyama/orono-tiny)
