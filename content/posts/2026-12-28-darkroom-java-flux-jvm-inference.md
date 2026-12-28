---
title: "Darkroom: 하나의 JVM에서 FLUX.2 이미지 생성과 CPU LLM 추론"
summary: "Java 기반 로컬 이미지 생성 프로젝트가 jitNN·TornadoVM·jinfer·Quarkus를 조합했다. RTX 3070과 M3 Pro의 공개 측정 및 실제 의존성을 구분했다."
date: "2026-12-28 23:30:00 +0900"
slug: 2026-12-28-darkroom-java-flux-jvm-inference
tags: [AI, Java, JVM, FLUX, Quarkus, GPU]
---

개발자 Michalis Papadimitriou는 [X 게시물](https://x.com/mikepapadim/status/2137536875774763513)에서 Darkroom을 소개했다. [공개 저장소](https://github.com/mikepapadim/darkroom)는 FLUX.2 klein 4B를 로컬에서 실행하는 Java 프로젝트다. 새로운 이미지 모델이 아니라 기존 모델을 JVM과 GPU 추론 환경으로 연결한 구현이다.

## 한 프로세스에 들어가는 구성

jitNN이 이미지 생성에 필요한 세 신경망을 GPU에서 실행하고, TornadoVM은 Java 커널을 CUDA 또는 Metal에서 처리한다. jinfer는 CPU에서 문장 확장용 LLM을 실행하며 Quarkus가 웹 화면과 자원 모니터링을 맡는다. 따라서 주 실행에 Python 서버나 클라우드 추론 API를 별도로 두지 않는다. NVIDIA에서는 드라이버 및 CUDA·cuDNN 등 네이티브 의존성이 필요하므로 모든 GPU 연산이 Java 바이트코드만으로 이뤄진다는 의미는 아니다.

## 실제 환경과 성능

저장소의 개발자 측정에서 RTX 3070 8GB의 1024×1024 이미지 전체 생성은 세 번 연속 20.8초, 17.0초, 17.2초였다. M3 Pro 36GB의 측정은 43.9초, 42.4초, 42.6초였다. 별도의 모델 로딩 완료 상태에서 13.6초라는 수치도 있지만 입력 인코딩이 이미 완료된 조건이라 전체 시간과 구분해야 한다.

Linux 권장 환경은 x86-64, NVIDIA GPU 8GB, CUDA 12.6 이상, cuDNN 9, 시스템 RAM 32GB다. Mac은 Apple Silicon이며 개발자가 확인한 장비는 36GB M3 Pro다. JDK 25를 사용하는 실행 방식도 제공한다. 최초 모델 다운로드는 기본 5.3GB, 설명 생성 모델은 추가 2.7GB로 안내된다. 다른 GPU와 적은 메모리의 Mac에 대해서는 동일 성능이나 동작을 보장할 수 없다.

## 제품 개발자가 볼 부분

한 서비스 안에서 CPU와 GPU 역할을 분리하고, Prometheus 형식으로 단계별 실행 시간과 자원 사용량을 관찰하는 구조가 핵심이다. 이미지 생성 기능을 기존 Java 애플리케이션과 연결할 때 운영 경로를 단순화할 가능성이 있지만, 다중 사용자 부하나 GPU 작업 스케줄링은 별도 검증이 필요하다. 앱 코드 라이선스는 Apache-2.0이고 신경망 가중치는 각 모델의 별도 조건을 따른다. [FLUX.2 공식 저장소](https://github.com/black-forest-labs/flux2)에서 모델 자체의 이용 조건도 확인할 수 있다.

이번 글은 공개 README의 구현과 측정 결과를 검토한 것으로 직접 설치하거나 RTX 4080에서 실행하지는 않았다. 실제 도입 전에는 동일 해상도·시드·단계 수를 기준으로 기존 추론 엔진과 품질, 총 지연시간, VRAM 사용량을 비교할 필요가 있다.
