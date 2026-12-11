---
title: "AWS AgentCore의 Strands Box, 에이전트 도구 접근을 정책으로 제한"
date: 2026-12-12T03:50:00+09:00
tags: ["AWS","에이전트","런타임 격리"]
summary: "12월 8일 공개된 AWS 적용 가이드는 세션 격리와 파일·네트워크·도구 정책을 분리한다."
draft: false
---

AWS는 12월 1일 Amazon Bedrock AgentCore Runtime에서 Strands Box를 지원한다고 알렸고, 12월 8일 적용 가이드를 공개했다. 에이전트가 파일이나 네트워크, 도구에 접근할 수 있는 범위를 오픈소스 정책 언어 Dogwood로 지정한다. 에이전트 세션별 microVM 격리와 별개로 Box가 에이전트의 개별 동작을 정책에 따라 허용하거나 막는다.

## 로컬과 배포 환경에서 달라지는 부분

AWS 가이드의 기본 contained 모드에서는 에이전트가 외부로 나갈 때 AgentCore 게이트웨이를 사용한다. 로컬 환경에서는 같은 정책에서 허용한 요청이라도 대상 서비스로 직접 연결될 수 있다. 따라서 정책이 같다고 네트워크 경로까지 같다고 가정하면 안 된다. 정책 판정은 런타임 로그에 남으며, 외부 서비스별 권한과 게이트웨이 인증은 별도로 구성해야 한다.

사내 에이전트라면 먼저 읽기 도구 하나만 허용하고, 쓰기 요청과 승인되지 않은 연결이 실제로 차단되는지 로그에서 비교해 볼 만하다. VPC와 인터페이스 엔드포인트를 추가하면 네트워크 경계도 분리할 수 있다. 이 기능을 쓰는 것만으로 도구 권한이 최소화되거나 프롬프트 인젝션의 영향을 모두 막는 것은 아니다. 지원 리전과 런타임 리소스도 확인해야 한다.

- [AWS: Strands Box 운영 가이드](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/)
- [AWS: AgentCore Runtime에서 Strands Box 시작하기](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-box.html)
