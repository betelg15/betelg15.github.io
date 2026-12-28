---
title: "ComfyUI MAGI-2 Wrapper: GPU 한 장으로 실행해도 SSD와 생성 시간은 필요하다"
summary: "정식 482B MAGI-2에 대한 커뮤니티 실험용 ComfyUI 래퍼다. 양자화 저장 크기와 5초 영상 생성 시간, 비상업 라이선스 조건을 구분한다."
date: "2026-12-29 06:20:00 +0900"
slug: "2026-12-29-comfyui-magi2-wrapper-single-gpu-ssd"
tags: ["AI", "ComfyUI", "영상생성", "로컬AI"]
---

MAGI-2 정식 모델을 RTX 4090 등 소비자 GPU 한 장에서 실행했다는 소식이 X에 소개됐다. 공식 MAGI-2 기본 모델과 별도로, 커뮤니티의 ComfyUI-MAGI2Wrapper는 가중치를 SSD에서 순차적으로 읽어 추론하는 실험 프로젝트다.

## 실제 저장 공간

저장소에 명시된 트랜스포머 가중치 크기(십진 GB)는 다음과 같다.

| 형식 | 크기 |
| --- | ---: |
| INT4 ConvRot | 244.85 GB |
| NVFP4 | 272.25 GB |
| W4A8 ConvRot | 274.98 GB |
| INT8 ConvRot | 485.84 GB |
| BF16 | 965.09 GB |

텍스트 인코더와 디코더는 별도 56.61GB이며, 이미지 입력용 인코더는 2.82GB가 추가된다. INT4 이미지-영상 예제도 약 304.28GB가 필요하다. 이 파일들이 모두 GPU 메모리에 상주하는 것은 아니지만 반복적인 저장장치 읽기가 발생한다. 저장소는 16회 차가운 캐시 상태의 단계에서 약 3.9TB 읽기가 발생할 수 있다고 설명한다.

## 보고된 시험 결과와 제한

저장소의 단일 단계 통합 시험은 RTX PRO 6000 96GB 카드에 소프트웨어로 8GiB 할당 제한을 적용한 구성에서 199초를 기록했다. 640×352, 12.5fps, 65프레임 출력이며 결과가 흐릿했다. 이 테스트는 파이프라인 확인이지 물리적 8GB GPU의 호환성을 증명하지 않는다.

개발자 커뮤니티에 공개된 추가 표본은 W4A8과 Qwen Q4_K_M 조합에서 848×480, 약 5.2초 클립의 생성 시간이 RTX 4090에서 25분 32초, RTX PRO 6000에서 8분 53초였다고 보고했다. 대부분 12.5fps 시험이라는 설명도 있다. 독립 검증된 성능이나 25fps 결과는 아니다.

W4A8이라는 저장 형식 이름이 이 래퍼에서도 8비트 활성값 연산을 사용한다는 뜻은 아니다. 가중치를 압축한 상태로 옮기고 행렬 연산은 BF16으로 수행하는 방식이다.

## 도입 시 주의점

단일 GPU 구동 여부보다는 실제 영상 길이, 해상도, 프레임 수, SSD 읽기량과 결과 품질을 함께 비교해야 한다. MAGI-2의 비상업용 라이선스는 양자화 및 래퍼를 사용해도 적용되며 상업 이용에는 별도 허가가 필요하다. 현재는 실험 단계다.

## 출처

- [ComfyUI-MAGI2Wrapper 저장소](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper)
- [개발자 공개 시험 결과](https://www.reddit.com/r/StableDiffusion/comments/1yvswj7/magi_2_quants_generation_speed_and_results_on/)
- [X에서 확인한 소개](https://x.com/ItsmeAjayKV/status/2137648690668134488)
