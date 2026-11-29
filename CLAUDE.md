# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

Jekyll 기반 개인 블로그. GitHub Pages를 통해 배포 (github-pages gem 232, Jekyll 3.10.0).

- **사이트**: https://blog.dizy.dev
- **Ruby 버전**: 3.3.4 (`.ruby-version` 참조). 단, CI 워크플로(`.github/workflows/jekyll.yml`)는 Ruby 3.2로 빌드한다.

## 개발 명령어

```bash
# 의존성 설치
bundle install

# 로컬 개발 서버 (http://localhost:4000)
bundle exec jekyll serve

# 실시간 리로드 포함
bundle exec jekyll serve --livereload

# Docker 환경
docker-compose up
```

### Ruby 실행 환경 (mise)
- 로컬 Ruby는 mise로 관리하며, 버전은 전역 gitignore 대상인 `.tool-versions`(ruby 3.3.4)로 선택된다. 이 mise 설정은 `.ruby-version`을 읽지 않는다(`idiomatic_version_file_enable_tools` 미설정).
- 에이전트 등 비대화형 셸에서는 디렉터리별 mise 버전 전환이 적용되지 않아 전역 기본 Ruby(3.3.0)가 잡히고 `bundle exec`가 실패한다. `mise exec -- bundle exec jekyll build`처럼 `mise exec --`를 붙여 실행한다.
- `.tool-versions`는 git에 없으므로 새 worktree에는 본 체크아웃에서 복사하거나 `mise exec ruby@3.3.4 -- ...`로 버전을 직접 지정한다.

## 배포

`master`에 push하면 아래 두 워크플로가 동시에 실행되고 둘 다 GitHub Pages에 배포한다.

| 워크플로 | 정의 | 빌드 환경 |
|---------|------|----------|
| `Build and Deploy Jekyll with Custom Plugins` | `.github/workflows/jekyll.yml` | Ruby 3.2, `JEKYLL_ENV=production` |
| `pages-build-deployment` | GitHub 기본 빌드 (Pages 설정 `build_type: legacy`, `master` 루트) | `actions/jekyll-build-pages` 이미지, `JEKYLL_ENV=production` |

- 두 경로 모두 production으로 빌드하므로 운영에서만 필요한 코드는 `{% if jekyll.environment == "production" %}`로 감싼다. 로컬 `jekyll serve`는 development 환경이라 포함되지 않는다.
- 운영 빌드 결과를 로컬에서 확인할 때는 `JEKYLL_ENV=production mise exec -- bundle exec jekyll build`로 빌드한 뒤 `_site/`를 검사한다. 이 결과를 브라우저로 열면 실제 GA4 속성에 방문이 기록되므로 HTML 검사로 대신한다.
- 배포 결과는 `gh run list --limit 4`로 두 워크플로의 성공 여부를 확인한다. GitHub Pages 응답은 `cache-control: max-age=600`이라 브라우저는 최대 10분간 이전 HTML을 보여줄 수 있으므로, 실제 사이트는 `curl`이나 캐시를 비운 브라우저로 확인한다.
- `pages-build-deployment`는 GitHub Pages 기본 플러그인(`jekyll-optional-front-matter` 등)을 켜므로 front matter가 없는 `.md`도 Liquid로 렌더링한다. 로컬 빌드와 `jekyll.yml`에는 이 플러그인이 없어 차이가 드러나지 않는다. 이 빌드를 로컬에서 재현하려면 `JEKYLL_ENV=production RUBYOPT=-rgithub-pages mise exec -- bundle exec jekyll build`를 실행한다(`github-pages`를 Site 생성 전에 로드해야 설정 훅이 적용된다).
- 사이트에 공개하지 않을 저장소 파일(에이전트 지침, Docker 설정 등)은 `_config.yml`의 `exclude`에 추가한다. Jekyll 3.10은 `exclude`를 지정하면 기본 제외 목록을 대체하므로 기존 항목을 지우지 않는다.

## 블로그 포스트 작성

### 파일명 규칙
`_posts/YYYY-MM-DD-title-with-hyphens.md`

### Front Matter
```yaml
---
layout: post
title: 포스트 제목
date: 2024-11-16 10:40:00 +0900
categories: 'dev'
---
```

### 카테고리
| 카테고리 | 용도 |
|---------|------|
| `dev` | 개발 일반 |
| `rails`, `ruby` | Ruby/Rails |
| `python`, `django` | Python/Django |
| `docker` | Docker |
| `tools` | 개발 도구 |
| `operation` | 서버 운영 |
| `review` | 회고 |
| `life` | 개인 |

## 아키텍처

### 핵심 디렉토리
- `_posts/`: 블로그 포스트 (마크다운)
- `_layouts/`: 레이아웃 템플릿 (`default.html`, `post.html`, `page.html`)
- `_includes/`: 재사용 HTML 조각 (header, footer, head, meta)
- `_sass/`: SCSS 스타일시트
- `_data/`: 데이터 파일 (`category_colors.yml`)
- `images/`: 이미지 저장소

### 레이아웃 계층
```
default.html (헤더/푸터)
├── post.html (포스트 + Disqus 댓글 + 이전/다음 글)
└── page.html (정적 페이지)
```

### 주요 설정 (`_config.yml`)
- 마크다운: kramdown
- 코드 하이라이터: rouge
- 페이지네이션: 10개/페이지
- 플러그인: jekyll-paginate, jekyll-coffeescript, jekyll-redirect-from

### 분석·광고 스크립트 (`_includes/head.html`)
- **GA4** (`G-6QE1Y21WST`): gtag.js를 직접 로드하며 production 빌드에서만 삽입한다. 로컬 개발 서버 방문이 통계에 섞이지 않게 하기 위해서다.
- **Universal Analytics** (`UA-77874393-1`): 2023년 7월 데이터 처리가 종료되어 제거했다. 다시 넣지 않는다.
- **AdSense** (`ca-pub-4702971710067050`): 모든 환경에서 삽입한다.

## 카테고리 색상 배지

`_data/category_colors.yml`에서 카테고리별 그라데이션 색상 관리:

```yaml
# 새 카테고리 추가 예시
javascript: ["#f7df1e", "#ffed4e"]  # [시작색, 끝색]
```

색상 가이드:
- 개발/기술: 파란색 계열
- 언어별: 해당 언어 대표 색상
- 도구: 초록색 계열
- 리뷰: 보라색 계열
- 개인: 분홍색 계열

## 의존성 관리

### GitHub Pages 버전 확인
```bash
# 현재 프로젝트 버전 확인
bundle show github-pages

# GitHub Pages 공식 최신 버전 확인
curl -s https://pages.github.com/versions.json | jq '.["github-pages"]'
```

### 버전 업데이트
```bash
# 의존성 업데이트
bundle update

# 특정 gem만 업데이트
bundle update github-pages
```

### 호환성 체크 포인트
- **공식 버전 확인**: https://pages.github.com/versions/
- **릴리스 노트**: https://github.com/github/pages-gem/releases
- `github-pages` gem이 모든 의존성 버전을 관리하므로, 이 gem만 업데이트하면 Jekyll/kramdown/rouge 등이 함께 호환 버전으로 맞춰짐
- `nokogiri` 등 보안 패치는 Dependabot이 자동 PR 생성 (github-pages 요구사항 범위 내에서 호환)
