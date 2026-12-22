---
title: "BytePlus ModelArk의 Seedance 2.6 공개 API: 4K는 동시 작업 1개"
summary: "공식 API 문서의 일반 모델 공개 상태, 참조 자료 입력 한도와 4K 작업 동시성 제한을 확인했다."
date: "2026-12-22 18:14:00 +0900"
slug: "2026-12-22-byteplus-seedance-26-modelark-public-api"
tags: ["AI", "Video", "Seedance", "API"]
---

BytePlus ModelArk의 12월 21일 갱신 문서는 Dreamina-Seedance-2.6의 온라인 체험과 API 호출이 공개됐다고 안내한다. 영상 도구의 모델 선택기에 추가되는 것과 달리, 자체 서비스에서 직접 영상 생성 작업을 요청할 수 있는 경로다.

## 공식 문서로 확인한 범위

- 모델 ID: dreamina-seedance-2-6-261215. 한 요청에서 생성 영상은 4~30초 또는 자동 길이를 지정할 수 있다.
- 해상도는 720p(8비트), 1080p·4K(10비트)다. 4K는 16:9 출력에서 3840×2160이다.
- 참조는 이미지 30개, 영상 10개, 음성 10개까지다. 참조 영상 전체와 참조 음성 전체의 길이는 각각 30초 이하다.
- 최대 동시 실행 작업은 비4K 기준 기업 10개, 개인 3개이고 4K는 양쪽 모두 1개다. 4K 요청 한도는 분당 15건이지만 동시 처리량과는 별개의 제한이다.

## 개발자 관점

영상 편집 모드에서는 원본 비율과 길이에 맞추는 제약이 있다. 생성·편집·연장을 단일 입력 양식으로 취급하기보다는 작업 종류별 입력 검증을 두는 편이 좋다. 고해상도 작업의 동시성 한도를 고려해 대기 상태, 재시도 정책과 실제 완성된 영상의 비용을 구분해 관리할 필요도 있다.

## 한계와 확인할 점

동일 문서의 Seedance 2.6 Flash는 아직 ModelArk 온라인 체험/API 공개 예정으로 표기돼 기본형의 공개 상태와 다르다. 이용 활성화 조건도 별도로 안내되어 있어 공개 API가 무료라는 뜻은 아니다. 실제 처리시간과 비용은 해상도·입력·출력·계정 조건에 따라 확인해야 한다. 여기서는 실제 API 호출이나 비용 발생 테스트를 수행하지 않았다.

## 출처

- [BytePlus ModelArk 영상 생성 튜토리얼 (2026-12-21 갱신)](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6)
- [ModelArk 모델 릴리스 공지](https://console.byteplus.com/ark/region:ap-southeast-1/docs/model-release-announcement)
