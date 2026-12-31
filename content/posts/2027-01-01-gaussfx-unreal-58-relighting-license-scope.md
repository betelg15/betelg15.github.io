---
title: "GaussFX Renderer: Unreal 5.8의 3DGS 조명 표현과 라이선스 범위"
summary: "12월 31일 소개된 GaussFX Renderer를 개발자 공식 저장소·Fab 등록 페이지와 Unreal Engine 5.9 문서에 대조했다. AI 생성 3D 자산 생태계에서 표현 도구와 생성 모델의 차이, 조명 및 라이선스 제약을 정리한다."
date: "2027-01-01 02:40:00 +0900"
slug: "2027-01-01-gaussfx-unreal-58-relighting-license-scope"
tags: ["3DGS", "Unreal Engine", "가우시안 스플래팅", "게임 개발", "AI 자산"]
---

## 무엇이 공개됐나

12월 31일 일본 CG 매체 3dnchu는 GaussFX Renderer를 소개했다. 개발자가 공개한 프로젝트는 Unreal Engine 5.8용 3D Gaussian Splatting(3DGS) 시각화 플러그인이다. 공식 문서에 따르면 이미 만들어진 PLY 자산을 엔진에서 표현하고 레벨의 조명과 함께 표시할 수 있다. 3DGS 자산은 촬영 자료를 재구성하거나 일부 AI 도구로 생성할 수 있지만, GaussFX 자체는 새 장면을 만드는 생성 AI 모델이 아니다.

## 기본 Unreal 기능과 차이

| 비교 항목 | GaussFX Renderer | Unreal Engine 5.9 기본 Gaussian Splats |
| --- | --- | --- |
| 지원 버전 | 5.8 | 5.9 |
| 자산 형식 | 3DGS PLY | PLY·SPZ |
| 조명 | 기존 자산을 레벨 조명과 함께 표현하는 기능, Lumen 연계 표기 | 내장 조명 표현 유지, 레벨 조명에 직접 반응하지 않음 |
| 제약 | Windows, Direct3D 12, Shader Model 6 | Experimental 기능으로 안내 |

위 비교는 각 제품의 공개 설명에 근거한다. GaussFX 제작자는 기존 자산을 재학습하지 않고도 조명 표현을 변경할 수 있다고 소개하지만, 실제 이미지 품질이나 조명 정확도는 직접 검증하지 않았다. 공식 요구사항인 Windows 및 UE 5.8과 별개로, 다른 운영체제와 엔진 버전에서 작동한다는 근거는 확인하지 못했다.

## 무료 플러그인과 자산의 권리는 별개

개발자의 공개 저장소에는 MIT 라이선스가 표시돼 있다. 데모에 쓰인 외부 자산은 제작자별 CC BY 4.0 조건이라고 설명되어 있으며, Fab 상품 페이지에는 플러그인만 포함되고 예시 장면 및 자산은 포함되지 않는다고 명시한다.

특히 Fab의 상세 페이지에는 AI 사용 허용 여부가 No로, AI 생성 여부가 Yes로 표시된다. 공개 저장소의 코드 라이선스, Fab 배포 항목의 이용 조건, 별도의 데모 자산 이용 조건은 서로 다른 범위다. 무료 또는 공개 소스라는 이유만으로 모든 파일을 AI 학습·재배포 등에 사용할 수 있다고 해석해서는 안 된다.

## 게임 제작 관점의 의미와 제한

3DGS 장면을 게임 화면에 배치하는 일과 플레이 가능한 환경을 만드는 일은 다르다. 기본 Unreal 공식 문서도 화면에 표시되는 가우시안 자산에는 충돌 처리가 별도로 필요하다고 명시한다. 예쁜 화면이 곧 상호작용과 안정성이 검증된 게임 레벨이라는 뜻은 아니다.

GaussFX는 기존 시각 자산을 표현하는 도구로 볼 수 있으며, 시각 결과 및 지원 환경을 살펴볼 가치가 있다. 이번 글은 문서와 공개 판매 페이지에 대한 검토로, 플러그인 설치·실행, 프레임 속도, 모바일 지원, 실제 게임 패키징은 시험하지 않았다. 정확한 최초 공개일은 공식 자료에서 확인하지 못했고 12월 31일 X 소개 시점과 구분한다.

## 출처

- [3dnchu X 소개 (2026-12-31)](https://x.com/ymt3d/status/2138542410523390283)
- [3dnchu GaussFX 소개 (2026-12-28)](https://3dnchu.com/archives/gaussfx-renderer/)
- [GaussFX 개발자 공식 저장소](https://github.com/cyberhirsch/GaussFX-Renderer)
- [개발자 공식 Fab 등록 페이지](https://www.fab.com/listings/2a1397ec-c45e-4400-a91e-fc588f479ae1)
- [Unreal Engine 5.9 Gaussian Splats 공식 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/gaussian-splats-in-unreal-engine)
