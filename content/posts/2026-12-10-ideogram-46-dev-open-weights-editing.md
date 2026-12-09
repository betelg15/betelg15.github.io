---
title: "Ideogram 4.6 dev 공개: 9.3B 이미지 편집 모델과 가중치 조건"
date: 2026-12-10T02:10:00+09:00
slug: ideogram-46-dev-open-weights-editing
tags: ["AI", "생성형 미디어"]
draft: false
---

Ideogram이 이미지 생성·편집 모델 Ideogram 4.6 dev의 가중치를 공개했다. 모델 카드에 따르면 93억 매개변수의 플로 매칭 모델로, 기존 이미지를 넣고 색상이나 재질, 문구처럼 바꿀 부분을 자연어 또는 구조화된 JSON으로 지정할 수 있다. 한 번 편집한 결과를 다음 입력으로 넘겨 같은 이미지를 계속 다듬는 방식이다.

## 로컬에서 쓸 때 확인할 점

개발사가 안내한 전체 다운로드 크기는 bf16 38GB, fp8 21GB, nf4 14GB다. 이는 GPU 메모리 요구량과 같은 수치가 아니다. 모델 카드는 양자화 버전이 24GB GPU 한 장에 들어간다고 안내하지만, 16GB 카드에서 그대로 실행된다는 보장은 없다. Diffusers 지원은 bf16으로 표시되며, nf4에는 CUDA 또는 ROCm이 명시돼 있다. 모델을 받으려면 Hugging Face에서 조건에 동의하고 인증해야 한다.

## 코드와 가중치의 조건은 다르다

코드는 Apache 2.0이지만 가중치에는 별도 약관이 적용된다. 모델 카드에 따르면 비상업적 사용과 계열사를 포함한 연매출 합계가 미화 100만 달러 미만인 경우의 일부 상업적 사용이 허용된다. 다른 사람에게 API나 호스팅 서비스로 모델을 제공하는 것은 별도 계약이 필요하다. 따라서 자체 서비스 도입을 검토할 때는 코드 라이선스만 보면 안 된다.

개발사가 인용한 다단계 편집 순위는 고품질 Precise Edit 모드의 평가다. 이를 다운로드한 dev 가중치나 양자화 버전의 실측 성능으로 볼 수는 없다.

- [Ideogram 공식 모델 카드](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
- [가중치 사용 조건 원문](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev/blob/main/model_licenses/LICENSE-IDEOGRAM-4-6-NON-COMMERCIAL)
