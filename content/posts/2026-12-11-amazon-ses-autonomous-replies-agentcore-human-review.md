---
title: "Amazon SES Autonomous Replies: 이메일 답장과 사람 검토를 같은 흐름에"
slug: amazon-ses-autonomous-replies-agentcore-human-review
date: 2026-12-11T08:30:00+09:00
draft: false
tags: ["AWS","SES","AgentCore"]
summary: "자동 답장 엔진과 이메일 스레드의 역할을 구분하고, 결제·계정 요청을 사람에게 넘기는 기준을 정리했다."
---

AWS가 [SES Autonomous Replies](https://docs.aws.amazon.com/ses/latest/dg/autonomous-replies.html)를 문서화했다. 기존 발송 이메일에 고객이 답장하거나 지정 주소로 새 메일을 보내면, SES가 메시지를 서비스가 지정한 엔진으로 전달하고 그 엔진이 만든 답변을 같은 대화에 보낸다. SES가 범용 상담 모델이나 받은편지함을 제공하는 기능은 아니다.

## 메일 처리와 답장 생성을 분리

[메시지 스레딩 문서](https://docs.aws.amazon.com/ses/latest/dg/message-threading.html)에 따르면 발송 설정이 답장 주소를 구성하고, Mail Manager 규칙이 수신 경로에서 Lambda, Bedrock AgentCore Runtime 또는 AgentCore Harness 중 하나를 호출한다. 답장 엔진은 발송 여부와 내용 등을 반환하고, 수신자와 발송 ID·스레드 정보는 Mail Manager가 관리한다. 스레딩과 Mail Manager가 모두 제공되는 같은 리전에서 자원을 구성해야 한다.

## 자동 답장은 안내부터

배송·예약 상태처럼 내부 시스템에서 조회권한을 확인할 수 있는 질문과, 결제·환불·계정 변경 요청을 같은 규칙으로 처리하지 않는 편이 좋다. AWS 문서도 자동 답변을 보내지 않고 사람 검토로 넘기는 흐름을 예로 든다. 받은 메일 내용이나 모델 출력 자체를 계정 권한의 근거로 쓰면 안 된다. 기존의 Reply-To 주소와 발송 설정을 그대로 쓸 수 있다고 가정하지 말고, 실제 고객 주소에 연결하기 전에 테스트 도메인에서 스레드 연결과 분기를 검증할 만하다.
