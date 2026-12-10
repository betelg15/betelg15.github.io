---
title: "Meshy T3 Preview: 3D API가 기본으로 사각형 메시를 생성"
date: 2026-12-10T20:00:00+09:00
slug: "meshy-t3-preview-native-quad-api"
draft: false
tags: ["3D 생성","Meshy","API"]
summary: "Meshy T3 Preview의 사각형 메시 출력과 후속 가공 제약을 확인했습니다."
---

Meshy가 웹 앱과 API에 T3 Preview를 공개했습니다. 공식 API 변경 기록은 12월 7일에 이미지·텍스트 기반 3D 생성에 추가했다고 밝힙니다. 핵심은 **기본 출력이 네 변으로 된 면 위주의 메시**라는 점입니다. 결과를 Blender에서 편집하거나 리깅하는 작업에는 삼각형을 잘게 나눈 모델보다 다루기 쉬울 수 있습니다.

API에서 사각형 면의 목표 개수는 100~15,000개, 기본값은 7,500개입니다. OBJ와 FBX는 사각형을 유지하고 삼각형도 요청할 수 있습니다. 다만 기존 Remesh API로 T3 결과를 바로 보낼 수 없고, 사각형 메시의 UV Unwrap 역시 지원되지 않습니다. 새 모델로 바꾸기 전에 생성 뒤 어떤 도구를 통과하는지와 실제 출력 형식을 확인할 만합니다.

출처: [Meshy 변경 기록](https://docs.meshy.ai/en/api/changelog), [모델별 처리 제약](https://docs.meshy.ai/en/api/models).
