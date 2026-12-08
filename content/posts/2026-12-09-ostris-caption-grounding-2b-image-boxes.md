---
title: "Ostris Caption Grounding 2B 공개, 캡션 속 사물을 이미지 좌표에 연결"
date: 2026-12-09T06:12:02+09:00
slug: ostris-caption-grounding-2b-image-boxes
tags: ["Ostris","이미지 라벨링","Qwen"]
draft: false
---

Ostris가 이미지와 캡션을 함께 받아 캡션에 등장하는 사물의 위치를 사각형 좌표로 반환하는 [Caption Grounding 2B](https://huggingface.co/ostris/caption_grounding_2B)를 공개했다. Qwen3.5-2B를 미세 조정했으며, 가중치 페이지에는 Apache 2.0 라이선스가 표시돼 있다.

일반 이미지 캡션 모델이 화면을 설명하는 문장을 만든다면, 이 모델은 문장 속 표현이 이미지의 어느 위치를 가리키는지 연결한다. 예를 들어 테이블 위 컵과 접시가 언급된 캡션을 넣으면 각각에 해당하는 사각형을 얻는 방식이다. AI Toolkit의 캡션 기능에 들어갔고, 모델 카드는 Transformers에서 사용할 수 있는 예시도 제공한다.

개발자는 RTX 5090에서 배치 크기 16, VRAM 8.7GB 사용 조건으로 초당 3~6장을 처리했다고 보고했다. 이미지당 사각형 수에 따라 달라지는 수치이며, 다른 GPU나 단일 이미지 호출의 속도는 별도로 측정해야 한다. 입력 문장에 없는 물체까지 빠짐없이 찾거나 픽셀 단위 경계를 그리는 도구로 보면 안 된다. 데이터셋에 적용한다면 자동 표기 결과를 사람이 확인하는 초안으로 쓰는 편이 적합하다.

출처: [Hugging Face 모델 카드](https://huggingface.co/ostris/caption_grounding_2B) · [Ostris 공식 발표](https://x.com/ostrisai/status/2130404372421161277)
