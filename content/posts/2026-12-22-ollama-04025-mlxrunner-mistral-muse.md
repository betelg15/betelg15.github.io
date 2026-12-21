---
title: "Ollama 0.40.25: mlxrunner에 Mistral 5 추가, Muse Glimmer 1.5도 등록"
date: 2026-12-22 01:22:00 +0900
slug: "2026-12-22-ollama-04025-mlxrunner-mistral-muse"
tags: ["Ollama","AI 기술"]
summary: "Ollama 0.40.25의 Mistral 5 MLX 실행 경로와 Muse Glimmer 1.5 배포 범위를 확인했다."
---

Ollama 0.40.25가 MLX 실행기에 Mistral 5 NemoChonk 계열의 양자화 가중치 가져오기를 추가했다. 릴리스에는 llama.cpp b13494 갱신과 Muse Glimmer 1.5 등록, 화면이 없는 Linux에서 로그인 시 브라우저 창을 열지 않는 변경도 포함됐다. [공식 릴리스](https://github.com/ollama/ollama/releases/tag/v0.40.25)

모델을 지원한다는 것과 내 장비에서 모든 가중치가 메모리에 올라간다는 것은 다르다. 이번 Mistral 항목은 특히 mlxrunner의 변경이다. oMLX나 Unsloth GGUF에서 나온 메모리·속도 수치를 그대로 Ollama에 적용할 수 없다.

[Ollama 모델 태그](https://ollama.com/library/muse-glimmer-1.5/tags)에 표시된 Muse Glimmer 1.5 기본 패키지는 19GB이며 텍스트·이미지 입력과 100만 토큰 문맥이 표기돼 있다. 19GB는 패키지 표시 크기이고, 최대 문맥으로 실행할 때의 메모리 사용량은 아니다. 먼저 짧은 문맥에서 성공적으로 로드되는지와 첫 응답 지연을 확인하고 문맥을 늘리는 편이 낫다.

[공개 게시물](https://x.com/devtoolboxnews/status/2134754982910124521)
