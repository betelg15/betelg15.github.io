---
title: "Ideogram Edit Canvas: ComfyUI에서 박스 편집을 JSON 지시로 변환"
date: 2026-12-12T01:40:00+09:00
tags: ["Ideogram","ComfyUI","Image Editing"]
summary: "이미지 위에서 이동·크기 조절·재색칠을 지정하면 규칙 기반 노드가 편집 프롬프트를 만든다."
draft: false
---

커뮤니티 프로젝트 **Ideogram Edit Canvas v0.1.0**이 12월 10일 공개됐다. 이미지 위의 박스를 끌거나 크기를 바꾸면 노드가 이동·크기 조절을 별도 지시로 변환한다. 원래 색을 읽어 재색칠 지시를 만들거나, 외부 세그멘테이션 마스크를 오버레이로 가져오는 방식도 제공한다.

이 노드는 이미지 로드와 텍스트 인코더 사이에서 **규칙으로 JSON 형태의 편집 프롬프트**를 만든다. 추가 LLM 호출은 없지만 최종 렌더링은 Ideogram 모델의 결과다. 박스가 표시됐다고 해당 픽셀만 확정적으로 바뀌는 것은 아니다. 초기 버전인 만큼 사용하는 ComfyUI 프런트엔드에서 오버레이와 실행 결과를 먼저 대조하는 편이 좋다.

노드 코드의 MIT 라이선스와 Ideogram 4.6 Dev 모델 라이선스는 별개다.

- [노드 코드와 README](https://github.com/Moses2917/ComfyUI-Ideogram-Edit-Canvas)
- [Ideogram 4.6 Dev 모델 안내](https://ideogram.ai/models/4.6-dev/)
