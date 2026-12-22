---
title: "AWS Greenlight: AI 에이전트의 업무 규칙을 실행 전에 검증한다"
date: "2026-12-23 01:20:00 +0900"
slug: "2026-12-23-aws-greenlight-agent-policy-verification"
summary: "AWS의 12월 16일 사례는 Greenlight의 정책 검증과 승인된 규칙의 강제를 설명합니다. 12월 1일 공개된 프리뷰 서비스입니다."
tags: [AI Agent, AWS, Governance]
---

## 무엇이 발표됐나

AWS는 12월 1일 Greenlight 프리뷰를 발표했고, 12월 16일에는 항공 예약 업무를 예로 들어 에이전트 권한과 업무 규칙을 관리하는 방식을 소개했습니다. 이번 소식은 범용 모델의 성능 향상이 아니라 에이전트가 실행할 수 있는 행위를 제한하고 검토하는 운영 기술입니다.

## 핵심 설계

문서화된 업무 절차를 기반으로 AI가 정책 초안을 작성하고 관리자가 검토합니다. 자동 추론은 정책이 의도한 조건을 만족하는지 논리적으로 검사합니다. 사람이 승인한 규칙은 에이전트 외부에서 적용되므로 답변 생성 모델의 판단만으로 승인 조건을 대체하지 않습니다. 지원되는 실행 환경에는 Bedrock AgentCore Gateway와 Strands Box가 포함됩니다.

예약 업무라면 고객에게 불리한 변경을 하기 전에 대체 예약이 확인됐는지 검사하는 식의 원칙이 중요합니다. 환불 업무도 고객의 권리와 회사의 승인 절차를 함께 보장해야 합니다. 자동 검증은 필요한 업무 조건을 정확히 표현했을 때 유효합니다.

## 개발·운영 관점에서 확인해야 할 것

공식 문서는 검증 성공, 미검증, 결론 불가를 구분하고 검증 결과에 전제 조건이 붙을 수 있음을 설명합니다. 따라서 정책의 논리적 검증이 전체 서비스의 안전성 또는 정확성을 증명하는 것은 아닙니다. 승인 경계, 실제 업무 데이터, 고객 권리, 로그와 장애 대응도 별도로 검토해야 합니다. 중요한 변경에는 사람의 승인과 되돌릴 수 있는 절차를 유지하는 것이 타당합니다.

현재 프리뷰이며 한국 리전에서 제공된다는 근거는 확인되지 않았습니다. 실운영 적용 전에는 공식 지원 리전과 제한사항을 확인해야 합니다.

## 출처

- [AWS Greenlight 프리뷰 발표 (12월 1일)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/)
- [AWS 업무 적용 사례 (12월 16일)](https://aws.amazon.com/ko/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/)
- [AWS Greenlight 공식 문서](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html)
