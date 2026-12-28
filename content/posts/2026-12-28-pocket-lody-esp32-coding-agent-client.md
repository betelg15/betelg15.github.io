---
title: "Pocket Lody: ESP32-P4의 32MB 메모리에서 코딩 에이전트 세션을 표시하는 클라이언트"
summary: "12월 28일 PocketJS가 M5Stack Tab5에서 여러 대화 항목을 스크롤하는 시연을 소개했다. 공개 클라이언트의 동기화 구조와 AYN Thor 측정 결과, 로컬 LLM 추론과의 차이를 정리한다."
date: "2026-12-28 17:10:00 +0900"
slug: "2026-12-28-pocket-lody-esp32-coding-agent-client"
tags: ["PocketJS", "Lody", "ESP32", "AI Agent", "Embedded UI"]
---

12월 28일 PocketJS 팀이 M5Stack Tab5에서 Pocket Lody를 표시하는 시연을 소개했다. 장치 사양은 ESP32-P4, 32MB PSRAM, 전용 GPU 없음으로 설명한다. 수백 개의 코딩 에이전트 대화 항목을 화면에서 스크롤할 수 있다는 개발사 발표다. 모델 자체를 32MB에서 추론하거나 코드 작업 전체를 마이크로컨트롤러에서 실행했다는 의미는 아니다.

## 화면을 가볍게 만드는 구조

[PocketJS ESP-IDF 문서](https://pocketjs.dev/docs/esp-idf/)는 Solid TSX와 TypeScript로 작성된 UI를 QuickJS 기반 게스트 또는 AOT 모드에 배포하는 구조를 설명한다. P4의 PPA 렌더링 지원 및 소프트웨어 렌더링 대체 경로가 있고, Tab5에는 720×1280 MIPI-DSI 터치 패널이 있다. 범용 GPU가 없어도 전용 디스플레이 처리 장치나 CPU를 이용한 UI 구성이 가능하다는 뜻이다.

[Pocket Lody 공개 저장소](https://github.com/pocket-nexus/pocket-lody)의 0.2 README에는 세션 목록·대화 기록·메시지 작성 UI와 동기화용 중간 서비스가 설명되어 있다. Lody 작업 공간의 문서는 Loro CRDT로 동기화되며, 클라이언트는 서비스에서 받은 상태 변경분을 기존 목록에 합친다. 변경되지 않은 항목을 다시 배치하지 않도록 해 화면 갱신 부담을 줄인다.

공개 저장소의 문서에서는 UI, 서비스, 실제 코딩 에이전트의 실행 위치가 분리되어 있다. 시험 데이터로 작동하는 모드도 있으며 실제 세션의 연결 및 실행은 계정과 백엔드 환경이 필요하다.

## 기존 기기에서 확인된 한계와 새 시연

| 항목 | 공개 근거 |
| --- | --- |
| Tab5 | 12월 28일 실제 세션 항목 스크롤 시연에 대한 개발사 게시물 |
| AYN Thor | 0.2 README에서 실제 세션 조회·메시지 전송·답변 확인 보고 |
| AYN Thor 응답 속도 | CLI 초기 실행을 포함한 단계별 12~40초, 새 세션 시작 실패 사례도 기록 |
| 다른 화면 | 동일 소스의 320×240 터치 및 480×272 버튼 기반 UI 문서 |

AYN Thor의 CLI 지연 시간은 Tab5의 렌더링 성능 수치가 아니다. 이번 X 게시물에는 Tab5의 프레임 시간, 실제 전체 메모리 사용량, 연결 지연, 모든 조작의 성공률이 공개되지 않았다. 공식 문서와 X 시연 설명을 확인했으며 기기에 설치해 테스트하거나 영상의 성능을 재현하지 않았다.

## 제품 관점

작은 휴대 장치에서 작업 상태를 확인하는 클라이언트가 필요한 이유는 추론기를 항상 들고 다닐 필요가 없어서다. 다만 실용성을 판단하려면 목록 로딩·스크롤 지연뿐 아니라 네트워크 단절 후 동기화와 사용자 승인 대기 상태 표시도 검증해야 한다. 32MB의 하드웨어 사양과 모델 실행 메모리 요구량을 혼동하지 않는 것이 중요하다. 공개 저장소는 GPL-3.0 라이선스이며 상용 앱에 코드를 채택할 때는 해당 조건을 확인해야 한다.

## 출처

- [PocketJS 12월 28일 X 원문](https://x.com/pocket_js/status/2137373781987618828)
- [Pocket Lody 공식 저장소](https://github.com/pocket-nexus/pocket-lody)
- [PocketJS ESP-IDF 개발 문서](https://pocketjs.dev/docs/esp-idf/)
- [PocketJS 프로젝트 소개](https://pocketjs.dev/)
- [Lody 작업 공간 소개](https://lody.ai/blog/lody-is-now-open-source/)
