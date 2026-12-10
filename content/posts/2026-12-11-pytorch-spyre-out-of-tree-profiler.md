---
title: "PyTorch Profiler에서 IBM Spyre의 CPU·장치 시간을 함께 보는 방법"
slug: "pytorch-spyre-out-of-tree-profiler"
date: 2026-12-11T00:50:00+09:00
draft: false
tags: ["PyTorch","Profiling","AI Infrastructure"]
---

PyTorch가 12월 10일 IBM Spyre를 사례로, 프레임워크 본체에 장치별 추적 코드를 넣지 않고도 프로파일러를 연결하는 방식을 설명했다. 실무에서 중요한 변화는 가속기 전용 도구의 시간표를 CPU 타임라인에 손으로 맞출 필요를 줄였다는 점이다.

## 호스트 호출과 장치 실행을 구분한다

PyTorch가 CPU 연산을 기록하고 Kineto가 이벤트를 모으며, 장치 백엔드는 커널 실행·메모리 복사·동기화 같은 기록을 제공한다. Spyre의 구현은 상관 ID로 장치 이벤트를 해당 PyTorch 연산과 연결한다. 그 결과 호출을 시작하는 호스트 비용과 실제 장치 커널이 실행된 시간을 같은 타임라인에서 볼 수 있다.

이 방식은 호환 백엔드가 제공하는 추적 정보에 의존한다. Spyre에서 지원하는 복사·메모리·런타임 이벤트가 다른 가속기에서도 자동으로 제공되는 것은 아니다. 모델 최적화에 쓰려면 동일한 워밍업과 배치 크기를 고정하고, 복사와 동기화 대기를 커널 실행 시간과 따로 비교하는 편이 좋다.

[PyTorch 공식 설명](https://pytorch.org/blog/pytorch-profiler-integration-with-spyre/) · [가속기 통합 문서](https://docs.pytorch.org/docs/main/accelerator/profiler.html)
