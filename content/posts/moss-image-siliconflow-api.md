---
title: "MOSS-Image, SiliconFlow API에 추가: 기존 이미지 모델의 호스팅 경로 확대"
date: 2026-12-09T21:10:00+09:00
slug: moss-image-siliconflow-api
tags: ["MOSS-Image", "SiliconFlow", "이미지 생성", "API"]
draft: false
---

OpenMOSS와 SiliconFlow가 이미지 생성 모델 **MOSS-Image**의 SiliconFlow API 제공을 발표했습니다. 새 모델이나 새 가중치 공개가 아니라, 기존 모델을 자체 GPU에서 실행하지 않고도 호출할 수 있는 경로가 추가됐다는 소식입니다. OpenMOSS 저장소에 따르면 별도의 MOSI API는 이미 10월에 제공되기 시작했습니다.

## 모델 기능과 API 옵션은 구분해야 한다

MOSS-Image는 글자가 들어가는 포스터나 카드처럼 문구와 배치가 중요한 이미지를 겨냥한 50억 파라미터 규모의 모델 계열입니다. 공개 프로젝트에는 배치 조건을 줄 수 있는 예제가 있지만, 그것이 SiliconFlow에서도 같은 요청 필드로 지원된다는 뜻은 아닙니다. 이번 발표에서 공급사가 호스팅 제공을 밝혔지만, 공개 카탈로그에서 정확한 모델 ID와 지원 옵션을 별도로 확인하지 못했고 실제 호출은 하지 않았습니다.

SiliconFlow 공식 계정은 **12월 20일까지 이미지당 0.045달러**라고 안내했습니다. 종료 시각과 이후 가격은 확인되지 않았으므로 상시 단가로 가정하지 않는 편이 좋습니다. 구현에 연결할 때는 모델 ID, 지원 해상도, 배치 제어 방식, 적용 단가를 콘솔에서 먼저 확인해야 합니다.

출처: [SiliconFlow 발표](https://x.com/SiliconFlowAI/status/2130613377773031505) · [MOSS 발표](https://x.com/MOSS_Global/status/2130628828389376346) · [OpenMOSS 공식 저장소](https://github.com/OpenMOSS/MOSS-Image)
