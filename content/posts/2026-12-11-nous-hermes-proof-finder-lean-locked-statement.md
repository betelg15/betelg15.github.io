---
title: "Nous Proof Finder: 생성한 Lean 증명과 처음 고정한 명제를 함께 검증한다"
slug: nous-hermes-proof-finder-lean-locked-statement
date: 2026-12-11T07:10:00+09:00
draft: false
tags: ["Hermes","Lean","AI 에이전트"]
summary: "명제를 해시로 고정하고 증명 또는 반례를 별도 검증한다. 검증 통과가 연구 질문의 적절함까지 보장하지는 않는다."
---

Nous Research가 Hermes Agent용 MIT 라이선스 플러그인 Proof Finder를 공개했습니다. Lean 4 증명 후보, 반례 후보, 검증 결과를 하나의 작업으로 관리합니다. 계속 켜 두는 Lean 언어 서버에서 수정 결과를 확인하고, SQLite에 증명 작업 내역을 남기는 구조입니다.

## 증명하는 동안 문제가 바뀌지 않게 하는 장치

프로젝트 시작 시 `Challenge.lean`을 SHA-256으로 고정합니다. 작업자는 보조정리를 찾아 병렬로 작업할 수 있지만 최종 단계는 Lean 빌드와 공리 점검, `lake comparator` 검증으로 분리됩니다. 반례 후보가 나와도 텍스트 보고서만으로 반증을 확정하지 않고, Lean 커널이 확인할 수 있는 모순 증명을 요구합니다. 이 도구가 검증하는 것은 입력한 형식 명제입니다. 그 명제가 원래 자연어 질문의 가정과 결론을 제대로 담았는지는 먼저 사람이 비교해야 합니다.

## 실행 환경

저장소는 Hermes Desktop/Gateway, Lean 4와 `lake`, `ripgrep`을 요구합니다. Linux와 macOS는 로컬 실행, Windows는 WSL 경로입니다. Linux/WSL의 `bubblewrap` 격리와 macOS에서 일부 파이썬 연산에 사용하는 임시 하위 프로세스는 같은 격리 방식이 아닙니다. 모델 호출 비용과 검증 환경은 플러그인 자체 라이선스와 별개로 봐야 합니다.

[공식 저장소·설치 조건](https://github.com/NousResearch/proof-finder)
