# 공학 노트

Hugo 로 만든 공학 지식 블로그이다. 글을 마크다운으로 쓰고 `main` 에 push 하면 GitHub Pages 에 자동 배포된다.

- 사이트: https://bfn7sb4pr8-sketch.github.io/
- 외부 테마 없이 `layouts/` 의 최소 테마를 사용한다.
- 수식: KaTeX (`$...$` 인라인, `$$...$$` 블록)
- 코드: Hugo 내장 syntax highlight (Chroma, github-dark)
- 분류: 과목 폴더(공학수학 I·II, 공학물리 I·II, 정역학, 4대역학) + `tags`

## 준비

[Hugo extended](https://gohugo.io/installation/) 0.158.0 이상이 필요하다(배포는 0.172.0 사용).

```bash
# macOS
brew install hugo
# Windows
winget install Hugo.Hugo.Extended
# 버전 확인
hugo version
```

## 로컬 실행

```bash
hugo server -D
```

`http://localhost:1313/` 에서 확인한다. `-D` 는 `draft: true` 인 글까지 보여 준다. 파일을 저장하면 자동으로 새로 고침된다.

배포와 같은 결과물을 만들려면 다음을 실행한다. 결과는 `public/` 에 생기며 커밋하지 않는다.

```bash
hugo --minify
```

## 새 글 작성

글은 과목 폴더 안에 만든다. 폴더 목록은 [CLAUDE.md](CLAUDE.md) 의 "과목 분류" 표에 있다.

```bash
hugo new mechanics/thermodynamics/first-law.md
```

- 파일명은 영문 소문자와 하이픈만 쓴다(`first-law.md`).
- 생성된 파일의 front matter 에서 `title` 을 한국어 제목으로 바꾸고 `tags` 를 채운다. 과목은 폴더 위치로 정해진다.
- 다 쓰면 `draft: false` 로 바꾼다. `draft: true` 인 글은 배포되지 않는다.

```yaml
---
title: "열역학 제1법칙"
date: 2026-12-11T10:00:00+09:00
tags: ["에너지 보존", "닫힌계"]
draft: false
---

본문은 '~이다/~다' 체로 쓴다. 인라인 수식은 $\Delta U = Q - W$ 처럼 쓴다.

$$
dU = \delta Q - \delta W
$$
```

자세한 작성 규칙은 [CLAUDE.md](CLAUDE.md) 에 있다.

## 배포

`.github/workflows/hugo.yml` 이 `main` 브랜치 push 마다 실행되어 사이트를 빌드하고 GitHub Pages 에 배포한다.

1. 최초 1회: 저장소 **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 바꾼다.
2. 글을 커밋하고 `main` 에 push 한다.

   ```bash
   git add content/mechanics/thermodynamics/first-law.md
   git commit -m "Add post: first law of thermodynamics"
   git push origin main
   ```

3. **Actions** 탭에서 `Deploy Hugo site to Pages` 실행이 끝나면 사이트에 반영된다(보통 1분 내외).

Hugo 버전을 올리려면 워크플로의 `HUGO_VERSION` 값을 바꾼다.

## 구조

```text
.
├── .github/workflows/hugo.yml   # 빌드·배포 워크플로
├── archetypes/default.md        # 새 글 템플릿
├── assets/css/main.css          # 스타일시트 (단일 파일)
├── content/                     # 과목 폴더별 글 (engineering-math/, mechanics/ ...)
├── i18n/                        # UI 문구 (ko, en)
├── layouts/                     # 최소 테마 템플릿
├── hugo.toml                    # 사이트 설정
└── CLAUDE.md                    # 글 작성·수정 규칙
```
