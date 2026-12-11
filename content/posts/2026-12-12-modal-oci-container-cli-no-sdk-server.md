---
title: "Modal, Python이나 SDK 없는 OCI 이미지를 서버로 배포"
date: 2026-12-12T01:10:00+09:00
tags: ["Modal","Container","Inference"]
summary: "기존 컨테이너 레지스트리의 이미지를 Modal CLI로 배포하고 I/O와 오토스케일링을 플랫폼에 맡길 수 있습니다."
draft: false
---

## 무엇이 공개됐나

Modal은 OCI 이미지를 CLI로 직접 띄우는 Modal Server 배포 방식을 12월 10일 공식 소개했습니다. 이 CLI 경로는 11월 변경 기록에도 등장했고, 이번 안내에는 배포 예시와 조건이 정리됐습니다. 컨테이너 안에 Python이나 Modal SDK를 추가할 필요 없이 정해진 포트에서 HTTP를 받는 기존 Go·Rust 서버나 추론 이미지를 배포할 수 있습니다.

이미지 빌드·보관은 기존 파이프라인에서 유지하고, 요청 처리용 컨테이너 수와 GPU 배치는 Modal 인프라가 맡는 구조입니다. 기존 애플리케이션의 상태·재시도 설계까지 자동으로 안전해지는 것은 아닙니다. 공식 Servers 문서는 실패한 요청에 내장 재시도가 없다고 안내합니다.

추론 서버를 옮길 때는 콜드 스타트, 모델 적재 시간, 동시 요청에 따른 GPU 사용량, 응답이 중간에 끊길 때 클라이언트 동작을 먼저 확인할 만합니다.

- [Modal 공식 출시 설명](https://modal.com/blog/any-image-any-gpu)
- [Modal Servers 문서](https://modal.com/docs/guide/servers)
