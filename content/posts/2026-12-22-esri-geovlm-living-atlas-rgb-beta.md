---
title: "Esri GeoVLM 베타: 항공 RGB 영상에 질문하고 폴리곤·마스크로 받기"
date: 2026-12-22 00:43:00 +0900
slug: "2026-12-22-esri-geovlm-living-atlas-rgb-beta"
tags: ["Esri","GeoAI","컴퓨터 비전"]
summary: "ArcGIS Living Atlas의 GeoVLM 베타가 자연어로 항공·위성 RGB 영상을 분석한다. 폴리곤, 래스터 마스크, 텍스트 출력과 운영 한계를 구분했다."
---

Esri의 지형·시설 영상 분석 모델 GeoVLM을 ArcGIS Living Atlas에서 베타용 딥러닝 패키지로 확인할 수 있다. 7월에 예고됐던 모델이며, 현재 카탈로그 항목의 갱신일은 12월 18일이다. 12월에 처음 발표된 모델이나 정식 출시로 볼 수는 없다. [Living Atlas 카탈로그](https://www.arcgis.com/home/item.html?id=e1fc6a3b9ec64730a920331b8eb26281) · [Esri 베타 발표](https://community.esri.com/en/discussion/1722928/introducing-esri-s-geospatial-vision-language-model-geovlm-now-in-beta)

## 질문보다 먼저 고를 것은 출력 형식

- **지도에 시설 경계를 얹기:** 탐지 도구를 사용하면 건물이나 수영장처럼 지도에서 확인할 대상을 폴리곤으로 얻을 수 있다.
- **다른 래스터와 겹쳐 보기:** 픽셀 분류 도구는 프롬프트에 해당하는 영역을 이진 래스터 마스크로 낸다.
- **장면 요약이나 확인 질문:** 영상 질의 도구는 장면 분류나 설명, 자연어 답변을 낸다. 텍스트 답변은 위치 경계 데이터와 같지 않다.

항공사진 한 장에 보이지 않는 정보까지 검증하는 모델은 아니다. Esri는 고해상도 RGB 영상에 맞춘 버전이며 다중분광·레이더·열영상은 주요 입력이 아니라고 설명한다. 초기 평가에는 공간 해상도 10cm~1m 영상과 전용 GPU 메모리 16GB 이상을 권장한다. 내부 업무에 시험한다면 한 지역에서 건물처럼 큰 물체뿐 아니라 작은 시설물도 별도로 표시한 검증 자료로 누락과 오탐을 세어 보는 편이 좋다. 카탈로그는 이 베타를 운영 환경에 권장하지 않는다. [모델 개념과 입력 범위](https://doc.arcgis.com/en/pretrained-models/latest/imagery/concepts-of-geospatial-vision-language-model.htm)
