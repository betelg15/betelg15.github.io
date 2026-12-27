---
title: "XIAO Robot Lab Spark: 남는 안드로이드폰을 활용하는 데스크톱 로봇"
summary: "12월 25일 공개된 v1.0.0은 스마트폰의 화면·음성·카메라를 소형 로봇 키트와 연결한다. 로컬 얼굴 추적과 클라우드 VLM, 동작 확인의 차이를 짚었다."
date: "2026-12-27 09:40:00 +0900"
slug: "2026-12-27-xiao-robot-lab-spark-android-desktop-companion"
tags: ["AI", "Robotics", "Android", "Edge AI", "Kotlin"]
---

12월 25일 AYproject가 XIAO Robot Lab 1.0.0(Spark)을 공개했다. 전용 AI 컴퓨터를 새로 만드는 대신 사용하지 않는 안드로이드 스마트폰을 데스크톱 반려 로봇의 화면, 카메라, 음성 인터페이스로 활용하는 프로젝트다. X의 소개는 공식 저장소와 릴리스에서 확인할 수 있다.

## 무엇이 공개됐나

- 개발자는 Kotlin과 Jetpack Compose로 만든 안드로이드 앱과 로봇 키트용 펌웨어의 소스를 공개했다.
- 공식 릴리스에는 Android 8.0(API 26) 이상을 위한 디버그 서명 APK와 ESP32-S3용 바이너리가 안내돼 있다. 스마트폰만 설치하면 물리적 로봇이 되는 것은 아니며 별도의 Seeed Studio XIAO Robot Kit가 필요하다.
- README가 명시한 시험 기기는 Huawei Nova 7(HarmonyOS 4.2, Android 12 호환 환경)이다. 다른 Android 8.0 이상 기기에서 모두 검증됐다는 뜻은 아니다.

## 스마트폰을 어떻게 활용하나

앱은 스마트폰 디스플레이에 감정에 따른 표정을 보여 주고, 내장 카메라와 마이크를 입력으로 활용한다. 문서에는 오프라인 얼굴 검출과 별도의 VLM 영상 분석, Android 오프라인 TTS 및 외부 음성 서비스 지원이 구분돼 있다. 따라서 로컬 검출을 지원한다는 사실이 모든 AI 처리까지 오프라인이라는 의미는 아니다. 외부 서비스를 이용할 때는 네트워크와 데이터 전송 조건도 확인해야 한다.

연결된 소형 로봇 키트는 움직임을 담당한다. 개발자 문서의 특징은 로봇의 응답을 확인하기 전에는 동작이 완료됐다고 말하지 않는 설계와 별도의 비상 정지 경로다. 대화가 성공하는 것과 실제 물리적 동작이 성공하는 것은 다른 상태라는 점을 제품에서 표현하려는 접근이다.

## 의미와 한계

스마트폰의 화면, 배터리, 카메라, 음성 입출력을 재활용하면 소형 인터랙티브 로봇의 UI와 AI 서비스 개발을 하드웨어 설계와 분리해 볼 수 있다. 반면 이 공개는 범용 로봇 지능이나 독립적인 물체 조작 성능을 입증한 벤치마크가 아니다. 현재 자료는 개발자 설명과 단일 기기 중심 시연이다. 독립 검증이나 지연 시간, 배터리 지속 시간 및 여러 기종에서의 호환성은 확인되지 않았다. APK도 디버그 서명이라고 릴리스에 적혀 있다. 직접 설치하거나 구동하지 않았다.

## 출처

- [XIAO Robot Lab 공식 저장소 및 README](https://github.com/AYproject/XIAO-Robot-Lab)
- [공식 릴리스 목록: v1.0.0 및 데모](https://github.com/AYproject/XIAO-Robot-Lab/releases)
- [Seeed Studio XIAO Robot Kit 공식 문서](https://wiki.seeedstudio.com/xiao_robot_kit_getting_started/)
- [X에서 발견한 공개 게시물](https://x.com/alacheng/status/2136737529324032302)
