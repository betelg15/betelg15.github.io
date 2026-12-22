---
title: "Open-CHOIR: 영상 속 손과 물체가 닿는 순간을 3D로 복원한다"
date: "2026-12-22 09:00:00 +0900"
slug: "2026-12-22-adobe-open-choir-hand-object-contact"
tags: ["Adobe Research", "3D", "컴퓨터 비전"]
summary: "한 대의 카메라로 찍은 영상에서 손의 움직임과 물체의 자세를 접촉 조건으로 함께 복원하는 연구를 살폈다."
---

Adobe Research가 소개한 [Open-CHOIR](https://research.adobe.com/publication/open-choir-open-world-contact-aware-4d-hand-object-interaction-reconstruction/)는 한 대의 카메라로 찍은 영상에서 손의 움직임, 물체의 3D 형상과 자세, 그리고 두 표면이 언제 어디서 만나는지를 함께 추정한다. 연구진은 SIGGRAPH Asia 2026에서 가작(Honorable Mention)을 받았고 [공식 구현](https://github.com/hxwork/CHOIR)을 공개했다.

## 손과 물체를 따로 맞추면 무엇을 놓치나

카메라 영상에서 손가락과 컵 손잡이가 겹쳐 보여도, 각자의 깊이를 독립적으로 추정하면 3D에서는 둘 사이에 틈이 생길 수 있다. Open-CHOIR는 먼저 손과 물체의 대략적인 위치를 구한 뒤 카메라가 바라보는 방향의 깊이를 조정한다. 그 결과로 추정한 표면 접촉을 바탕으로 여러 프레임의 손과 물체를 함께 맞춘다. 여기서 4D는 3D 형상의 시간에 따른 변화를 뜻한다.

## 결과를 볼 때 확인할 것

접촉 위치를 복원하는 연구이지, 손가락이 가한 힘을 직접 재는 기술은 아니다. 가려진 손가락이나 물체 뒤쪽이 실제와 정확히 일치한다는 보장도 없다. [프로젝트 데모](https://hxwork.github.io/collections/2026_CHOIR/index.html)에서 앞·옆·위 시점과 접촉 지도를 비교하면, 입력 영상만 볼 때 가려지는 깊이 오차를 살펴볼 수 있다. 애니메이션 참고 자료라면 그럴듯한 동작뿐 아니라 붙잡은 구간에 틈이 생기거나 표면을 뚫는 프레임이 없는지도 확인할 만하다.

* [Adobe Research 논문 소개](https://research.adobe.com/publication/open-choir-open-world-contact-aware-4d-hand-object-interaction-reconstruction/)
* [공식 구현과 처리 단계](https://github.com/hxwork/CHOIR)
