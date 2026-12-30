---
title: "Voyager의 영상에서 편집 가능한 Blender 장면 만들기: 출시 주장과 확인된 기능의 경계"
summary: "12월 31일 Voyager 공동 창업자가 영상 기반 3D 장면 제작을 발표했다. 기존 Blender 연동과 3D API, 최신 변경 기록을 대조해 실제로 확인된 내용과 검증할 항목을 구분한다."
date: "2026-12-31 08:50:00 +0900"
slug: "2026-12-31-voyager-video-to-editable-blender-scene"
tags: ["AI", "Voyager", "Blender", "3D", "게임 개발", "영상"]
---

12월 31일 [John Holliman의 X 발표](https://x.com/j_h_h_3/status/2138411041172381948)에 따르면 창작 도구 Voyager에서 참조 영상을 기반으로 편집 가능한 Blender 장면을 만들 수 있게 됐다. 여기서 Voyager는 [voyager.so](https://voyager.so/)의 창작 도구이며, OpenAI의 동명 연구 파트너 프로그램과는 별개다.

## 무엇이 새롭다고 발표됐나

발표의 핵심은 영상처럼 보이는 픽셀 결과를 생성하는 것보다, 개별 객체를 수정할 수 있는 Blender 프로젝트를 만드는 데 있다. 작성자는 컷 전환 없는 길게 이어진 영상이 유리하다고 설명하고, 카메라와 공간 추정, 장면 구성 및 여러 시점에서의 반복 렌더링 검수를 언급한다. 참조 영상의 모든 객체를 정확히 복원하거나 모든 동작·재질을 동일하게 재현한다는 독립 검증은 없다.

[Voyager의 기존 Blender 공식 문서](https://voyager.so/blog/connect-blender-to-voyager)는 대본을 바탕으로 카메라, 무대와 임시 객체가 들어 있는 편집 가능한 사전 시각화 파일을 만드는 사례를 이미 소개했다. [3D API 안내](https://docs.voyager.so/api/machines/overview)는 에셋 검색, 이미지·텍스트에서 3D 모델 제작, 메시 편집, 렌더링 기능을 설명한다. 이번 영상 기반 장면 재구성은 그와 같은 작업 방식의 확장으로 볼 수 있다.

다만 열람 시점의 [공개 데스크톱 배포 기록](https://github.com/voyager-so/voyager-releases/releases) 최신 버전은 2026.12.30이며, 해당 변경 내역에는 영상 전체를 3D 장면으로 변환하는 기능이 별도로 명시되지 않았다. 따라서 개발자 발표 자체는 확인됐지만 모든 계정에서 즉시 사용 가능한지, 필요한 버전·비용·처리 시간까지 검증된 것은 아니다.

## 기존 SceneAnything 연구와 비교하면

개발자는 NVIDIA SceneAnything과 유사한 접근이라고 설명했다. SceneAnything의 연구 결과는 [앞서 소개한 글](https://betelg15.github.io/posts/2026-12-31-nvidia-sceneanything-editable-blender-scenes-cost/index.html)에 정리했다. 연구의 평가 수치와 비용을 Voyager 제품의 실측값으로 옮겨 해석해서는 안 된다.

## 게임 제작에서 검증할 부분

자체 촬영한 빈 공간 또는 권리 확보된 창작 참조 영상으로 시험할 때, 다음 지표가 유용하다.

- 결과물에서 독립적으로 선택·편집할 수 있는 객체 비율과 이름의 정확도
- 입력 영상에 없던 방향에서 렌더링했을 때 메시·공간 구조의 오류
- 원본에 충실한 부분과 에이전트가 추정해 채운 부분의 구분
- 엔진 임포트 시 메시·재질·텍스처 유지 여부, 수정 시간 및 전체 비용

영상 변환이나 시각적 유사도만으로 게임에 적합한 토폴로지, 충돌 메시, LOD 또는 성능까지 보장되지는 않는다. 본 글에서는 앱을 설치하거나 영상을 업로드하거나 모델을 실행하지 않았다. 실제 제작 전에 사용 권한과 데이터 처리 범위를 확인해야 한다.

## 출처

- [John Holliman X 발표(12월 31일)](https://x.com/j_h_h_3/status/2138411041172381948)
- [Voyager Blender 공식 안내](https://voyager.so/blog/connect-blender-to-voyager)
- [Voyager 3D API 문서](https://docs.voyager.so/api/machines/overview)
- [Voyager 공개 릴리스 목록](https://github.com/voyager-so/voyager-releases/releases)
