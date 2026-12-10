---
title: "PerryCode가 iPhone에 들어간 방식: VS Code 외형은 남기고 확장 호스트는 뺐다"
slug: "perrycode-ios-code-oss-native-without-extension-host"
date: 2026-12-11T06:20:00+09:00
draft: false
tags: ["PerryCode","iOS","TypeScript","개발 도구"]
summary: "Code - OSS를 줄여 iOS 26 이상에서 실행한다. 데스크톱 VS Code 확장과 에이전트, iOS 터미널은 포함되지 않는다."
---

PerryCode의 iPhone·iPad 버전이 App Store에 올라왔습니다. VS Code의 오픈소스 코드인 Code - OSS를 가져오되, 데스크톱 앱 전체를 그대로 옮긴 것이 아닙니다. 개발 도구를 모바일로 옮길 때 코드 편집 화면과 운영체제에 의존하는 기능을 어떻게 나눴는지 보여줍니다.

## 무엇을 남기고 뺐나

개발자 문서에 따르면 Perry Feather는 Electron과 비슷한 인터페이스를 제공하고, Perry는 TypeScript를 실행 전에 네이티브 코드로 컴파일합니다. 편집기 쪽에는 Node가 없고, 실행 중 npm 의존성이나 확장을 불러오는 호스트도 없습니다. iOS 앱에는 파일 탐색, 여러 파일 편집, 구문 강조, 검색 등의 기능이 들어갑니다. 저장소에 설명된 통합 터미널은 데스크톱 빌드에 해당하며 iOS에는 없습니다. 채팅·코딩 에이전트, 디버깅, 원격 개발 역시 현재 구성에 포함되지 않습니다.

따라서 휴대폰에서 코드나 마크다운을 열어 수정할 수는 있지만, 데스크톱의 확장 기반 AI 작업 환경을 대체하는 것은 아닙니다. 미국 App Store 목록의 요구 사항은 iOS 26 이상입니다. 지역별 제공 여부나 향후 확장 지원은 별도 확인이 필요합니다.

- [Apple App Store PerryCode](https://apps.apple.com/us/app/perrycode/id6843283730)
- [PerryCode 소스와 플랫폼별 제한](https://github.com/perryTS/code)
- [개발자의 공개 게시물](https://x.com/realamlug/status/2131107156237697391)
