# 블로그 작업 지침

Jekyll로 [개인 블로그](https://blog.dizy.dev)를 만든다. `AGENTS.md`는 이 파일을 가리키는 링크다. 플러그인 호환성은 [Gemfile.lock](Gemfile.lock)과 [GitHub Pages 지원 버전](https://pages.github.com/versions/)에서 확인한다.

## 글과 화면

- 글은 `_posts/YYYY-MM-DD-title-with-hyphens.md`에 작성한다. 기존 글의 front matter를 참고해 `layout: post`, 제목, 시간대가 있는 날짜, 카테고리를 지정한다.
- 레이아웃은 `_layouts/`, 공통 요소는 `_includes/`, 스타일은 `_sass/`, 이미지는 `images/`에서 관리한다. 새 카테고리는 기존 분류와 `_data/category_colors.yml`의 그라데이션 두 색을 확인한다.
- `_includes/head.html`의 GA4는 production에서만, AdSense는 모든 환경에서 포함한다. Universal Analytics를 다시 넣지 않는다. 운영용 출력은 HTML로 점검해 실제 방문 통계에 섞이지 않게 한다.

## 로컬 개발과 검증

`.tool-versions`는 추적하지 않는다. 새 worktree와 비대화형 셸에서는 `export PATH="$(mise where ruby@3.3.4)/bin:$PATH"`로 `.ruby-version`에 맞는 Ruby를 먼저 선택하고 `ruby -v`와 `bundle -v`를 확인한다. 의존성이 없으면 같은 버전에서 `bundle install`을 실행한다. 화면 확인은 `bundle exec jekyll serve`로 한다.

`master` push는 [사용자 워크플로](.github/workflows/jekyll.yml)와 Pages 기본 빌드를 통해 공개 배포로 이어질 수 있다. 승인된 배포 범위를 확인한다. 지침·설정·플러그인 변경은 두 경로 모두 검증한다. 사용자 워크플로의 Ruby 버전은 워크플로 파일을 따른다.

```sh
JEKYLL_ENV=production bundle exec jekyll build --destination _site/custom
JEKYLL_ENV=production RUBYOPT=-rgithub-pages bundle exec jekyll build --destination _site/pages
find _site \( -iname 'CLAUDE*' -o -iname 'AGENTS.*' -o -iname 'GEMINI.*' \) -print
```

기본 Pages의 플러그인은 front matter가 없는 Markdown도 처리할 수 있다. `_config.yml`의 `exclude`에 지침·링크·로컬 지침과 개발 파일을 남기고 기본 제외 항목도 보존한다. 두 결과 모두 지침이 없어야 한다. 배포한 경우 두 빌드 결과와 실제 공개 응답을 확인하고 브라우저 캐시를 구분한다.
