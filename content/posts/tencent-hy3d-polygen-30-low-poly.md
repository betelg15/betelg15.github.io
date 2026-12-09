---
title: "Tencent Hy3D PolyGen 3.0: 이미지·고밀도 메시를 위한 저폴리 API"
date: 2026-12-09T19:30:00+09:00
slug: tencent-hy3d-polygen-30-low-poly
tags: ["Tencent","3D","API"]
draft: false
---

Tencent Hunyuan이 **Hy3D PolyGen 3.0**의 Pro와 Flash를 발표했습니다. 이미지로부터 저폴리 모델을 만들거나, 기존 고밀도 메시를 입력해 면 수를 줄이는 두 종류의 작업입니다. 하나는 새 모델을 생성하고, 다른 하나는 기존 모델의 표면 구조를 정리한다는 차이가 있습니다.

## API에서 확인된 옵션

Tencent Cloud의 TokenHub 문서에서 이미지 생성과 메시 감면 API가 별도로 제공됩니다. 목표 면 수는 100~6만, 기본값은 2만이며, 기본 삼각형 대신 사각형을 요청할 수 있습니다. Mesh 3.0은 GLB·OBJ·FBX 계열 입력을 받으며, 문서상 입력 한도는 200만 면과 150MB입니다. 결과는 비동기 작업으로 조회하며 문서에는 GLB·OBJ·FBX 다운로드 링크 유효 기간이 하루로 나옵니다.

발표에서 제시한 최단 15초는 모든 입력이나 계정에서 보장되는 처리 시간이 아닙니다. 데모 품질과 별개로 실제 에셋 파이프라인에서는 원하는 면 수와 다각형 유형뿐 아니라 메시가 원본 실루엣을 유지하는지, 대상 엔진에서 정상적으로 열리는지 확인해야 합니다. 발표의 4K 공간 정밀도도 4K 텍스처 제공과 같은 뜻으로 볼 수 없습니다.

출처: [Tencent 공식 발표](https://x.com/TencentHunyuan/status/2130603359417541069) · [Mesh 3.0 문서](https://cloud.tencent.com/document/product/1823/141534) · [Flash Image 3.0 문서](https://cloud.tencent.com/document/product/1823/141651)
