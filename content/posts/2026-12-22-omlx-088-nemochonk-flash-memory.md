---
title: "oMLX 0.8.8: Mistral 5 Flash 메모리 227→197GiB, Nano는 SSD 오프로딩"
date: 2026-12-22 01:10:00 +0900
slug: "2026-12-22-omlx-088-nemochonk-flash-memory"
tags: ["oMLX","Mistral","Apple Silicon","로컬 AI"]
summary: "Mac용 추론 서버 oMLX가 NemoChonk Flash의 로딩 메모리와 Nano의 디코딩을 개선했다. 서로 다른 하드웨어 조건을 구분했다."
---

Mac용 로컬 모델 서버 oMLX 0.8.8이 Mistral 5 NemoChonk 계열의 실행 경로를 손봤다. 가장 큰 변화는 **Flash의 메모리 절감**이지만, 작은 Nano의 SSD 오프로딩과는 별개다. [oMLX 릴리스 노트](https://github.com/jundot/omlx/releases/tag/v0.8.8)

## 30GiB를 줄인 것은 Flash

197GiB는 Flash를 M5 Ultra에서 oQ4e로 실행한 수치다. 기존에는 같은 조건에서 227GiB가 필요했다. 배포 설명에 따르면 MXFP4 가중치에서 값이 전부 0인 전문가 채널을 로딩 때 건너뛰며, 체크포인트는 바뀌지 않았다. 기존 실행과 결과가 비트 단위로 일치했다는 것도 프로젝트의 해당 비교 결과다. 다른 모델이나 Mac에서도 30GiB가 줄어든다는 뜻은 아니다.

## Nano는 다른 방법으로 메모리 부담을 낮춘다

Nano는 전문가 가중치 일부를 SSD에서 불러오는 경로로 64GB Mac 구성을 지원한다고 프로젝트가 밝혔다. 속도는 저장장치와 작업에 따라 따로 봐야 한다. 릴리스의 별도 디코딩 비교에서 Nano oQ4e, Lightning MTP, 샘플링 조건의 2회 평균은 M2 Max 단일 요청에서 44.7→50.0토큰/초였다. 이 수치는 64GB SSD 오프로딩 실측이나 첫 토큰 지연 수치가 아니다.

같은 모델을 계속 메모리에 둔 채 요청별로 LoRA 어댑터를 바꿀 수 있는 기능도 포함됐다. 운영에 적용한다면 메모리 최고치, 첫 토큰 지연, 디코딩 처리량을 각각 기록하는 편이 새 버전의 이득을 판단하기 쉽다. [개발자 공개 게시물](https://x.com/jundotkim/status/2135038181825552452)
