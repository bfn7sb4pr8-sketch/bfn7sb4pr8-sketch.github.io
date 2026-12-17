# CLAUDE.md

이 저장소는 Hugo 기반 공학 지식 블로그이다. 외부 테마 없이 `layouts/` 의 자체 최소 테마를 쓴다.
`main` 브랜치에 push 하면 `.github/workflows/hugo.yml` 이 빌드하여 GitHub Pages 에 배포한다.

## 디렉터리 구조

- `content/posts/` — 블로그 글 (마크다운)
- `archetypes/default.md` — 새 글 템플릿
- `layouts/` — 템플릿 (`baseof`, `home`, `section`, `page`, `taxonomy`, `term`, `404`, `_partials/`)
- `assets/css/main.css` — 유일한 스타일시트 (다크 모드, Chroma 하이라이트 포함)
- `i18n/` — UI 문구 (`ko.toml`, `en.toml`)
- `hugo.toml` — 사이트 설정

## 글 작성 규칙

### 파일명

- `content/posts/` 아래에 둔다.
- 영문 소문자와 숫자, 하이픈(`-`)만 쓴다. 공백, 밑줄, 한글, 대문자는 쓰지 않는다.
  - 좋음: `fourier-transform-definition.md`, `rc-circuit-step-response.md`
  - 나쁨: `Fourier_Transform.md`, `푸리에.md`, `fourier transform.md`
- 파일명이 곧 URL(`/posts/<파일명>/`)이 되므로 게시 후에는 바꾸지 않는다.
- 새 글은 `hugo new posts/<파일명>.md` 로 만든다.

### Front matter

YAML 형식으로 다음 다섯 필드를 이 순서대로 쓴다.

```yaml
---
title: "푸리에 변환의 정의"
date: 2026-12-09T10:00:00+09:00
categories: ["수학"]
tags: ["푸리에 변환", "신호처리"]
draft: false
---
```

- `title`: 한국어 제목, 큰따옴표로 감싼다. archetype 이 파일명으로 채운 영문 제목은 반드시 바꾼다.
- `date`: ISO 8601, 한국 시간(`+09:00`)으로 쓴다.
- `categories`: 정확히 1개. 기존 카테고리(`수학`, `프로그래밍`, `일반`)를 우선 사용하고, 새 카테고리는 꼭 필요할 때만 만든다. 카테고리는 헤더 메뉴에 자동으로 노출된다.
- `tags`: 0~5개. 고유명사가 아닌 영문 태그는 소문자로 쓴다(`python`). 이미 있는 태그와 표기를 맞춘다.
- `draft`: 작성 중이면 `true`, 게시할 때 `false`. `true` 인 글은 배포되지 않는다.

### 문체

- 본문은 '~이다/~다' 평서체로 쓴다. '~입니다/~해요' 체는 쓰지 않는다.
  - 좋음: "푸리에 변환은 적분 변환이다.", "다음과 같이 정의한다."
  - 나쁨: "푸리에 변환은 적분 변환입니다.", "정의해 볼게요."
- 첫 문단에서 글이 다루는 내용을 한두 문장으로 요약한다.
- 본문 제목은 `##` 부터 시작한다(`#` 은 글 제목이 쓴다).

### 수식 표기

KaTeX(CDN + auto-render)로 렌더링하며, Goldmark passthrough 가 수식 구간을 마크다운 처리에서 보호한다.

- 인라인 수식: `$...$` — 예: `$f(t)$`
- 블록 수식: `$$...$$` 를 단독 줄에 쓰고 앞뒤에 빈 줄을 둔다.

  ```markdown
  $$
  \hat{f}(\omega) = \int_{-\infty}^{\infty} f(t)\, e^{-i \omega t} \, dt
  $$
  ```

- `\(...\)`, `\[...\]` 도 동작하지만 위 두 형식으로 통일한다.
- 수식 안에서는 마크다운 이스케이프를 하지 않는다. `\{`, `\,`, `_`, `*` 를 LaTeX 그대로 쓴다.
- KaTeX 가 지원하는 명령만 쓴다(`\begin{align}` 대신 `\begin{aligned}` 등).
- 본문 텍스트에 통화 기호 `$` 를 쓰지 않는다(수식으로 오인된다). "5달러", "USD 5" 처럼 쓴다.
- 수식 뒤에 조사가 붙으면 한 칸 띄운다: `$f(t)$ 에 대해`.

### 코드

- 펜스 코드 블록에 언어를 명시한다: ` ```python `, ` ```text ` 등. Hugo 내장 Chroma 가 하이라이트한다.
- 예제 코드는 실제로 실행해 확인한 것만 싣고, 출력 결과를 함께 적을 때는 실제 실행 결과를 붙인다.

## 수정 시 확인 사항

- 글이나 템플릿을 바꾼 뒤 `hugo --minify` 가 경고·오류 없이 빌드되는지 확인한다.
- 스타일은 `assets/css/main.css` 한 파일에서만 수정한다. 다크 모드 기본, 본문 폭 약 720px 를 유지한다.
- UI 문구는 템플릿에 직접 쓰지 않고 `i18n/*.toml` 에 키로 추가한 뒤 `{{ T "키" }}` 로 쓴다.
- `public/`, `resources/_gen/` 은 커밋하지 않는다(`.gitignore`).
- 영어 추가 시: `hugo.toml` 의 `[languages.en]` 주석을 해제하고 `content.en/posts/` 에 글을 둔다.
