---
title: "Hugging Face Hub, 양자내성 SSH 도입: CI에서 확인할 호스트 키 변경"
date: 2026-12-10T00:40:00+09:00
slug: hugging-face-hub-post-quantum-ssh
tags: ["Hugging Face", "SSH", "모델 배포 인프라"]
draft: false
---

Hugging Face가 12월 9일 18:00 KST부터 Hub의 Git SSH, Spaces, Jobs 호스트 키를 교체한다고 공지했다. 모델이나 데이터 저장소에 HTTPS와 토큰으로만 접근하는 경우는 이번 변경의 대상이 아니다. SSH 주소를 쓰는 배포나 빌드에서는 새 서버 키를 신뢰 목록에 반영해야 다음 연결이 정상 동작한다.

## 키 교환, 서버 확인, 사용자 로그인은 서로 다르다

서버가 제공하는 하이브리드 키 교환은 ML-KEM과 X25519를 결합한다. 이와 별도로 서버가 맞는지 확인하는 호스트 키가 교체됐고, 사용자 계정에 등록하는 하이브리드 SSH 키는 선택 사항이다. 기존 Ed25519·ECDSA·RSA 사용자 키를 모두 다시 만들 필요는 없다. 다만 DSA 키나 SHA-1 RSA 서명만 사용하는 구형 클라이언트는 영향을 받는다.

## CI에서 가장 먼저 볼 것

파이프라인이나 컨테이너가 어떤 known_hosts 파일을 실제로 읽는지 확인한 뒤, Hugging Face 공식 공지에 나온 키와 지문을 기준으로 갱신한다. 호스트 키 확인을 끄거나 인증되지 않은 스캔 결과로 기존 키를 덮는 방식은 피한다. 공식 공지의 12월 9일 정정에 따르면 OpenSSH 10.6 이전은 새 ssh-mldsa44-ed25519 항목을 이해하지 못해, 그 항목을 넣으면 일부 ssh-keygen 작업에서 known_hosts 전체를 읽지 못할 수 있다. 구형 CI 이미지에는 공식 안내에 맞춰 호환되는 항목만 사용한다.

- [Hugging Face 공식 공지와 새 호스트 키 지문](https://huggingface.co/blog/ssh-post-quantum)
