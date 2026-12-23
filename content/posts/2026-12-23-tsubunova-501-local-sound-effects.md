---
title: "TsubuNova 5.0.1: 게임 시각효과 편집기에 로컬 Stable Audio 3 연동"
summary: "12월 21일 공개된 VFX 편집기 업데이트는 Small SFX와 Medium 효과음 비교를 지원한다. 모델 별도 설치와 오프라인 생성 범위를 짚는다."
date: "2026-12-23 17:10:00 +0900"
slug: "2026-12-23-tsubunova-501-local-sound-effects"
tags: [GameDev, VFX, AI Audio]
---

## 무엇이 바뀌었나

오픈소스 시각효과 편집기 TsubuNova는 12월 21일 v5.0.1을 배포했다. 파티클과 셰이더를 브라우저 기반 편집 공간에서 조합하는 도구에 Stable Audio 3의 로컬 효과음 생성 경로가 더해졌다. 배포 문서에 따르면 Small SFX가 기본이며, Medium도 선택할 수 있다.

같은 시각효과에 어울리는 여러 소리를 듣고 고르는 작업에서 유용하다. 제작자가 최대 네 가지 결과를 비교할 수 있으며, 한 번에 생성할 수 있는 음원의 상한은 30초다. 원본 WAV를 보존하거나 원하는 편집 레이어에 연결하는 기능도 안내한다.

## 로컬 생성의 의미와 조건

이 기능은 다운로드한 로컬 편집기에서 이용한다. Python 실행 환경과 모델 가중치가 배포 파일에 포함된 것은 아니고, 모델별로 접근 권한과 다운로드가 필요하다. 초기 준비가 끝난 뒤 생성은 자신의 컴퓨터에서 수행하며 Medium은 Small SFX보다 메모리 사용량이 많다. 공개 웹 데모와 편집기의 MCP 인터페이스에서 로컬 모델을 직접 실행하는 기능은 지원하지 않는다.

따라서 브라우저에 접속하기만 하면 모든 AI 음향 기능이 무료로 작동한다는 뜻은 아니다. 편집기는 MIT 라이선스지만 외부 모델의 사용 조건은 별도로 확인해야 한다. 공개 문서의 다른 클라우드 AI 연동에서도 요청 데이터 전송과 제공자 비용이 발생할 수 있다.

## 제작 파이프라인에서의 위치

TsubuNova는 Unreal Engine 5.8용 플러그인, Unity 6용 컴포넌트와 셰이더, Godot 4.8 .NET용 장면, PNG 플립북 등의 출력 경로를 제공한다. 하지만 편집기에서 효과와 소리를 만들었다고 게임 엔진의 성능이나 최종 음향 품질이 보장되는 것은 아니다. 연출 길이에 맞는 음원의 선택, 볼륨과 루프, 실제 게임에서의 소리 재생과 에셋 호환성은 별도의 검수가 필요하다.

## 공식 자료

- [TsubuNova v5.0.1 릴리스](https://github.com/HarukiExplorer/tsubunova/releases/tag/v5.0.1)
- [TsubuNova 프로젝트 및 지원 엔진](https://github.com/HarukiExplorer/tsubunova/)
- [Stable Audio 3 공식 프로젝트](https://github.com/Stability-AI/stable-audio-3)
