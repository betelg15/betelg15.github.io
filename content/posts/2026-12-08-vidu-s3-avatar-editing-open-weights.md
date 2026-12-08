---
title: "Vidu S3 공개: 실시간 아바타·영상 편집 모델과 구동 조건"
date: 2026-12-08T22:31:22+09:00
slug: "vidu-s3-avatar-editing-open-weights"
tags: ["Vidu", "영상 AI", "아바타", "모델 공개"]
summary: "ShengShu가 Vidu S3의 아바타와 영상 편집용 가중치 및 추론 코드를 공개했다. 공식 실시간 실행 구성과 커뮤니티 데모를 구분했다."
---

ShengShu가 Vidu S3의 아바타와 영상 편집 모델 가중치 및 추론 코드를 공개했다. 12월 3일 공개한 기술 보고서는 12월 7일부터 가중치와 코드를 제공한다고 안내했고, 현재 공식 저장소와 모델 카드를 확인할 수 있다. 보고서에는 게임용 모델도 소개되지만, 이번에 확인한 공개 모델 카드가 명시한 범위는 **Avatar와 Editing 두 모델**이다.

## 아바타 생성과 영상 편집은 입력이 다르다

Avatar는 첫 이미지와 음성 또는 텍스트 지시를 받아 캐릭터의 입 모양과 몸 움직임을 이어서 생성한다. Editing은 카메라나 기존 영상을 입력으로 받고, 그 움직임을 따라가면서 인물의 외형이나 배경을 바꾼다. 두 모델 모두 Pro와 Mini 가중치가 있다. 예를 들어 Mini의 기본 모델은 Avatar 192억, Editing 128억 파라미터로, 후처리 모델은 별도로 구성된다.

## 실시간 1080p가 GPU 한 장을 뜻하지는 않는다

개발사가 제시하는 1080p 스트리밍은 여러 GPU를 사용하는 구성이다. 공식 README는 동봉된 실시간 Studio 설정에 **NVIDIA GPU 8장**(장당 VRAM 32GB 이상 권장)과 DashScope API 키를 안내한다. 오프라인 MP4 생성용 CLI 안내는 GPU 4장이다. 이는 기본 구성의 요구 사항이며, 다른 추론 엔진이나 경량 구성이 같은 해상도와 지연시간을 낸다는 보장은 아니다.

Hugging Face에는 별도의 커뮤니티 ZeroGPU 아바타 데모도 올라왔다. 데모가 실행 상태인 것은 확인했지만 생성 속도나 무료 할당량은 시험하지 않았다. 호스팅 데모가 있다는 사실은 모델 전체를 개인 PC에서 실시간으로 돌릴 수 있다는 뜻이 아니다. 가중치를 쓰거나 배포할 때는 모델 카드의 별도 커뮤니티 라이선스를 확인해야 한다.

## 출처

- [ShengShu의 공식 저장소와 실행 환경](https://github.com/shengshu-ai/Vidu-S3)
- [Vidu S3 모델 카드와 가중치](https://huggingface.co/GensPI/Vidu-S3)
- [Vidu S3 기술 보고서](https://arxiv.org/abs/2612.05429)
- [커뮤니티 ZeroGPU 아바타 데모](https://huggingface.co/spaces/townbox/vidu-s3-zerogpu)
