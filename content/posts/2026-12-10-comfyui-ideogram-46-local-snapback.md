---
title: "ComfyUI에 Ideogram 4.6 dev 지원: 수정하지 않은 영역을 돌려놓는 Snapback"
date: 2026-12-10T02:30:00+09:00
slug: comfyui-ideogram-46-local-snapback
tags: ["AI", "기술"]
draft: false
---

ComfyUI가 Ideogram 4.6 dev를 로컬에서 쓸 수 있도록 지원 코드를 병합했다. 앞서 공개된 모델 가중치 소식과 달리, 이번 변화는 ComfyUI에서 생성과 편집을 같은 체크포인트로 처리하고 편집 후 원본을 복원하는 노드를 쓸 수 있다는 점이다.

## 반복 편집에서 유용한 이유

생성형 편집은 바꾸라는 부분 외에도 배경색이나 얼굴, 글자가 조금씩 달라질 수 있다. ComfyUI가 소개한 Snapback은 편집하지 않은 부분의 픽셀을 원본에서 복원한다. 같은 이미지에서 요소를 하나씩 바꿀 때 쓰기 좋지만, 바뀐 영역 자체의 품질이나 경계가 언제나 유지된다는 보장은 아니다.

지원 변경은 저장소에 병합됐다. 기존 설치에 기능이 보이지 않으면 사용 중인 배포판의 포함 여부를 확인해야 한다. 로컬 지원이 가중치 재배포나 상업적 사용까지 허용한다는 뜻은 아니며, 가중치를 받으려면 모델 카드에 안내된 별도 약관을 확인해야 한다.

- [ComfyUI 공식 발표](https://x.com/ComfyUI/status/2130712151606313453)
- [지원 변경 및 Snapback 병합 기록](https://github.com/Comfy-Org/ComfyUI/pull/18322)
- [Ideogram 공식 모델 카드](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
