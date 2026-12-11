---
title: "Halogen 0.23.0, Strix Halo 서버에 Loom 프로그램 통합"
date: 2026-12-11T20:50:00+09:00
tags: ["Halogen","AMD","로컬 추론"]
summary: "컴파일된 Loom 텍스트 패키지를 기존 API로 제공하고 Qwen4-35B-A3B 기본 동시 요청 수를 4개에서 8개로 늘렸다."
draft: false
---

Halogen 0.23.0은 AMD Strix Halo용 추론 서버에 컴파일된 Loom 텍스트 패키지를 직접 올릴 수 있게 했다. 다른 모델과 같은 API로 스트리밍, 도구 호출, 구조화 출력과 추론 옵션을 제공한다. 패키지에는 가중치와 토크나이저, 문맥 길이 설정 등이 들어가며, 패키지가 지원하지 않는 요청 옵션은 조용히 무시하지 않고 오류를 반환한다.

## 모델 서빙 변경

Qwen4-35B-A3B의 기본 동시 요청 수가 4개에서 8개로 늘었다. 릴리스 노트는 긴 입력의 처리와 토큰 출력이 빨라졌고 서버의 기본 메모리 사용량은 그대로라고 설명한다. 실제 이득은 프롬프트 길이와 동시 요청 분포에 따라 달라진다. Loom의 별도 서버와 비슷한 응답·속도를 확인했다는 내용도 공급자의 테스트이며 모든 모델이나 다른 GPU에서의 보장이 아니다.

구조화 출력에서는 128개가 넘는 선택지가 있는 enum 필드가 데이터 타입만 검사될 수 있다. 필드가 실제 허용값인지 중요한 경우 호출 애플리케이션에서도 검증해야 한다. 후속 0.23.1 변경 내역에는 처리 중인 프롬프트가 메트릭에 반영되도록 한 수정도 올라왔지만, Loom 요청의 프롬프트 집계는 여전히 요청 완료 시점이다.

- [Halogen 변경 내역](https://github.com/peonist-ai/halogen-flash-server/blob/main/CHANGELOG.md)
- [Loom 프로그램 공식 문서](https://github.com/peonist-ai/halogen-flash-server/blob/main/docs/loom.md)
- [0.23.0 공식 발표](https://x.com/halogenengine/status/2131345805697224775)
