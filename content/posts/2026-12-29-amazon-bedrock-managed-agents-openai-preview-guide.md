---
title: "AWS Bedrock Managed Agents for OpenAI: Codex 하네스와 실행 환경을 분리하는 관리형 에이전트"
summary: "AWS의 12월 28일 공식 가이드에서 관리형 실행 루프, 지속 세션, 도구 실행 위치와 프리뷰 과금 및 리전 제한을 확인했다."
date: "2026-12-29 11:40:00 +0900"
slug: "2026-12-29-amazon-bedrock-managed-agents-openai-preview-guide"
tags: ["AWS", "Bedrock", "OpenAI", "Codex", "AI Agent", "MCP"]
---

AWS가 12월 28일 Amazon Bedrock Managed Agents for OpenAI(BMA)의 프리뷰 사용 방법을 공식 기술 블로그에 공개했다. 기존에 소개된 BMA의 새 상세 가이드로, 최초 서비스 발표나 정식 출시를 의미하는 것은 아니다. 신규 코드 모델 발표가 아니라 에이전트 애플리케이션에 필요한 실행 루프와 상태 관리를 AWS가 담당하는 서비스다.

## 무엇을 관리하는가

| 구성 요소 | 실행 위치 및 역할 |
|---|---|
| 에이전트 실행 루프와 모델 추론 | Bedrock에서 Codex 하네스를 운영하고 모델 호출과 도구 결과를 조정 |
| 세션 기록 | Bedrock에 턴별 메시지, 도구 호출 및 결과 보관 |
| 로컬 명령과 파일 처리 | 고객이 관리하는 호스트 또는 AgentCore Runtime |
| 원격 MCP 도구 | AgentCore Gateway와 연결된 도구 서버 |

세션은 이전 메시지의 문맥을 유지하므로 몇 시간 또는 며칠 후 같은 작업을 이어갈 수 있다. 긴 대화의 문맥 압축, 독립 작업에 대한 선택적 하위 에이전트, 실행 중 추가 지시 및 취소도 지원한다. 세션을 생성할 때 에이전트 설정의 복사본이 사용되며 서로 다른 세션이 문맥을 자동으로 공유하지 않는다.

## 실행 환경의 세 가지 선택지

- 실행 환경 없음: 대화, 구조화된 답변 또는 Gateway의 원격 도구만 사용하는 경우. 로컬 코드와 파일 처리는 지원하지 않는다.
- AgentCore Runtime: 사용자 AWS 계정의 세션별 컨테이너를 사용한다. 컨테이너 이미지, 실행 역할과 도구는 고객이 관리한다.
- 자체 호스팅: 기존 머신이나 컨테이너에서 실행 서버와 작업 디렉터리를 관리한다.

앱은 OpenAI Agents API 형태의 API를 사용하되 AWS IAM 역할 자격 증명과 SigV4로 요청을 인증한다. OpenAI API 키가 필수인 구조는 아니다. 모델 접근 권한과 실행 환경에 관한 권한은 각각 별도로 구성해야 한다.

## 개발자 관점

AWS의 예시는 주문서와 청구서의 금액을 비교하고 수정 청구서가 도착했을 때 같은 세션에서 검토하는 흐름이다. 첫 검토에서 차액을 발견하고 이후 정정 내용을 비교할 수 있다. 실제 지불 결정은 사람이 내리며, 예제는 에이전트가 직접 결제하는 형태가 아니다.

업무별 세션을 유지하고 진척 이벤트와 실제 도구 실행 결과를 별도로 읽을 수 있어, 기존 문서 처리나 고객 지원 시스템에 연결하는 방식을 검토할 만하다. 그러나 관리형 실행 루프가 업무 시스템의 권한 검증과 승인 규칙까지 대신하는 것은 아니다. 실행 환경은 필요한 파일과 도구만 접근하도록 제한하고 외부 효과가 있는 작업은 사람의 검토를 거치는 편이 적절하다.

## 비용과 제약

- 프리뷰 기간 BMA 자체 추가 요금은 없다. 모델 추론, AgentCore Runtime, ECR, S3, 로그, 네트워킹 등 실제 사용하는 AWS 자원은 별도 과금된다.
- 공식 문서에 표시된 지원 리전은 뭄바이, 버지니아 북부, 오하이오, 오리건이다. 서울은 현재 목록에 없다.
- 세션의 기록은 삭제할 때까지 해당 리전의 Bedrock에 저장된다. 세션 삭제가 별도의 작업 공간 파일까지 자동 삭제하는 것은 아니다.
- 저장 데이터는 기본적으로 AWS 소유 키로 암호화되며 고객 관리 KMS 키를 선택할 수 있다. CloudTrail 관리 이벤트와 별도 비용이 발생하는 데이터 이벤트를 구분해야 한다.

프리뷰 상태이므로 기능과 과금이 달라질 수 있다. 실제 업무에서는 기존 시스템 대비 운영 비용, 응답 품질, 승인 정책 충족, 리전 및 데이터 보관 요건을 검증해야 한다. 이번 발표에는 독립적인 처리량이나 비용 절감률 벤치마크가 제시되지 않았다.

## 공식 출처

- [AWS Machine Learning Blog, 2026-12-28: Introducing Amazon Bedrock Managed Agents for OpenAI (preview)](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)
- [Amazon Bedrock User Guide: Managed Agents for OpenAI](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html)
