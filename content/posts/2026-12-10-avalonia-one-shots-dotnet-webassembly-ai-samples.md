---
title: "Avalonia One-Shots: 프롬프트 한 번으로 만든 .NET 앱 34개의 소스 공개"
date: 2026-12-10T16:11:49+09:00
slug: "avalonia-one-shots-dotnet-webassembly-ai-samples"
tags: ["Avalonia", ".NET", "코딩 에이전트", "WebAssembly"]
draft: false
---

Avalonia가 코딩 에이전트로 만든 .NET 앱 34개의 프롬프트와 소스를 공개했다. 갤러리에서는 앱을 설치하지 않고 WebAssembly로 실행해 볼 수 있다. 예를 들어 **Ferro Due**는 에스프레소 머신의 추출 곡선을 보여 주는 시뮬레이터이고, **RelayDesk**는 요청 편집과 응답 비교를 시연하는 API 클라이언트 샘플이다.

## ‘프롬프트 한 번’의 범위

프로젝트 설명에 따르면 앱마다 요청을 한 번 보내고, 후속 요청이나 사람이 코드를 고치는 과정 없이 한 실행의 결과를 그대로 담았다. 다만 모든 샘플이 공통 저장소 규칙과 도구 설정을 읽었고, 실패한 실행은 공개 목록에서 제외됐다. 따라서 ‘프롬프트 한 번’은 모델 호출이 한 번이라는 뜻도, 처음 시도한 모든 앱이 성공했다는 뜻도 아니다. 갤러리의 결과로 에이전트 간 성공률을 비교할 수도 없다.

## 개발팀이 참고할 부분

완성 화면만 보지 않고 **원본 요구사항 → C#·XAML 코드 → 브라우저 결과**를 나란히 볼 수 있는 게 이 자료의 장점이다. 내부 업무용 화면을 시제품으로 만들어 볼 때는 빈 상태와 오류 처리, 키보드만으로 조작할 수 있는지부터 비교해 보자. 브라우저에서 시연된다고 데스크톱 배포나 유지보수까지 검증된 것은 아니고, 갤러리에는 Charts·TreeDataGrid처럼 Avalonia Pro 구성 요소를 쓴 샘플도 있으니 재사용 전 의존성과 라이선스를 따로 확인해야 한다.

- [Avalonia 공식 갤러리](https://avaloniaui.net/ai/one-shots)
- [샘플 소스·프롬프트와 실험 조건](https://github.com/AvaloniaUI/avalonia.oneshots)
- [Avalonia 공식 발표](https://x.com/AvaloniaUI/status/2130909382317883480)
