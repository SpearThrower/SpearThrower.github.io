# 다국어 번역 글 가이드 (ko 기본 · en/ja/es/ar 확장)

이 블로그는 외부 플러그인 없이 **순수 Jekyll/Liquid**로 정적 다국어를 운영한다.
한국어(`ko`)가 기본 언어이고, 번역 글은 언어별 폴더에 따로 두어 독립 URL을 갖는다.
지원 언어는 `ko`, `en`, `ja`, `es`, `ar`(아랍어 · 오른쪽에서 왼쪽 RTL) 다섯 개다.
(참고: `exclude: docs` 설정 때문에 이 문서는 사이트 빌드 결과에 포함되지 않는다.)

## 1. 파일 경로

| 언어 | 원문/번역 파일 경로 | 최종 URL |
| --- | --- | --- |
| ko (기본) | `_posts/YYYY-MM-DD-{slug}.md` | `/posts/{slug}/` |
| en | `_posts/en/YYYY-MM-DD-{slug}.md` | `/en/posts/{slug}/` |
| ja | `_posts/ja/YYYY-MM-DD-{slug}.md` | `/ja/posts/{slug}/` |
| es | `_posts/es/YYYY-MM-DD-{slug}.md` | `/es/posts/{slug}/` |
| ar (RTL) | `_posts/ar/YYYY-MM-DD-{slug}.md` | `/ar/posts/{slug}/` |

`_config.yml`의 `defaults`가 폴더별로 아래 값을 자동으로 붙인다.

| 폴더 | 자동 적용 값 |
| --- | --- |
| `_posts/` | `lang: ko`, `locale: ko_KR`, `permalink: /posts/:title/` |
| `_posts/en/` | `lang: en`, `locale: en_US`, `hidden: true`, `permalink: /en/posts/:title/` |
| `_posts/ja/` | `lang: ja`, `locale: ja_JP`, `hidden: true`, `permalink: /ja/posts/:title/` |
| `_posts/es/` | `lang: es`, `locale: es_ES`, `hidden: true`, `permalink: /es/posts/:title/` |
| `_posts/ar/` | `lang: ar`, `locale: ar`, `dir: rtl`, `hidden: true`, `permalink: /ar/posts/:title/` |

## 2. Front Matter 규칙

같은 글의 원문과 번역 글은 **`translation_key`를 똑같이** 쓴다. 이 값이 두 글을 묶는 유일한 열쇠다.
(영문 슬러그를 그대로 쓰는 것을 권장. 예: `translation_key: firefox-ai-blocking`)

한국어 원문 — 기존 파일에 두 줄만 더한다. 본문은 건드리지 않는다.

```yaml
---
title: "..."
date: 2026-12-14 18:00:00 +0900
# ... 기존 값 그대로 ...
lang: ko                        # 생략해도 _config.yml 기본값으로 ko가 된다
translation_key: firefox-ai-blocking
---
```

영어 번역 (`_posts/en/2026-12-14-firefox-ai-blocking.md`) — 최소 예시.

```yaml
---
title: "..."
date: 2026-12-14 18:00:00 +0900   # 원문과 같은 날짜를 쓰면 된다
lang: en
translation_key: firefox-ai-blocking
permalink: /en/posts/firefox-ai-blocking/
hidden: true                      # 폴더 기본값으로도 적용되지만 명시해 두면 분명하다
image:
  path: /assets/img/posts/2026-12-14-firefox-ai-blocking-cover.jpg
  alt: "..."
toc: true
---
```

- `categories` / `tags`는 **비워 두는 것을 권장**한다. 한국어 글의 태그·카테고리 목록과 섞이지 않게 하려는 것이다.
  (같은 분류·태그를 달면 `/tags/...`, `/categories/...` 목록에 두 언어 글이 함께 나온다.)
- `hidden: true`는 Chirpy의 기능으로, 메인 목록에서 빠진다. 이 블로그에서는 아카이브·사이드바
  최근 업데이트·사이트 검색에서도 빠지고, 이전/다음 글과 관련 글은 같은 언어 글끼리만 이어진다.
  **`sitemap.xml`에는 그대로 포함되고 URL로 직접 접근할 수 있다.**

## 3. 새 번역을 붙일 때

1. 원문 front matter에 `lang: ko`(없을 때만)와 `translation_key`를 적는다.
2. `_posts/<언어>/`에 같은 `translation_key`로 번역 글을 만든다. (위 영어 예시 참고)
3. 그게 끝이다. 아래가 자동으로 붙는다.
   - `<head>`의 `hreflang`(`ko`/`en`/…/`x-default`) — `_includes/metadata-hook.html`
   - 글 상단 언어 전환 바(`한국어 | English | 日本語 | Español | العربية`)와 브라우저 언어 감지 안내 배너 — `_includes/i18n/lang-switcher.html`
   - `sitemap.xml`의 번역 URL
4. `bundle exec jekyll build` 후 확인할 것: 빌드 오류 0, `/en/posts/{slug}/index.html` 생성,
   두 글 `<head>`에 서로를 가리키는 `hreflang`, 메인 목록에 번역 글이 안 섞임.

## 4. 새 언어(ja·es·ar 등)를 붙일 때

`ja`, `es`, `ar`은 이미 준비되어 있어서 **`_posts/ja/`, `_posts/es/`, `_posts/ar/`에 파일만 추가**하면 된다.
그 밖의 언어를 새로 붙일 때는 두 곳만 손보면 된다.

1. `_data/i18n.yml`의 `languages`에 항목 추가(표시 순서이기도 하다).
   오른쪽에서 왼쪽으로 쓰는 언어는 `dir: rtl`을 같이 적는다(생략하면 `ltr`).

   ```yaml
   languages:
     ko: { label: "한국어", switch_prompt: "한국어로 읽기 →" }
     en: { label: "English", switch_prompt: "Read this post in English →" }
     fr: { label: "Français", switch_prompt: "Lire cet article en français →" }
   ```

2. `_config.yml`의 `defaults`에 폴더 기본값 추가.
   RTL 언어는 `dir: rtl`을 같이 넣는다.

   ```yaml
   - scope:
       path: "_posts/fr"
       type: posts
     values:
       lang: fr
       locale: fr_FR
       hidden: true
       permalink: /fr/posts/:title/
   ```

### RTL(아랍어) 레이아웃은 어떻게 들어가나

- `_layouts/post.html`은 `page.dir == 'rtl'` 이거나 `page.lang == 'ar'` 이면 글 본문을 감싸는
  `<article>` 에만 `dir="rtl"`을 붙인다. 제목·설명·본문·목차 팝업·하단 정보가 오른쪽에서 왼쪽으로 흐른다.
  **사이드바·상단바·이전/다음 글·관련 글은 `<article>` 바깥(테마 기본 레이아웃)이라 LTR 그대로다.**
  테마 전체 HTML(`<html>`)의 방향은 바꾸지 않으니 다른 언어 글과 사이드바에는 영향이 없다.
- 테마 CSS가 `border-left`·`padding-left` 같은 물리 방향 값을 쓰는 곳(인용문·프롬프트·각주·작업 목록)은
  RTL 글 안에서만 `article[dir="rtl"] ...` 규칙으로 뒤집어 준다. 코드 블록(`pre`, `code`, `kbd`)은
  아랍어 문장 안에서도 왼쪽에서 오른쪽으로 읽도록 `direction: ltr`을 유지한다.
- `_includes/i18n/lang-switcher.html`의 언어 링크는 글 방향과 상관없이 언어별로
  `lang`과 `dir`을 같이 출력한다. 아랍어 링크는 `lang="ar" dir="rtl"`, 나머지는 `dir="ltr"`이다.
  (값은 `_data/i18n.yml`의 `dir`에서 온다. 없으면 `ltr`.)

## 5. 브라우저 언어 감지 동작 (SEO 안전)

- **강제 리다이렉트는 하지 않는다.** 크롤러와 사용자가 의도한 페이지를 그대로 본다.
- `_includes/i18n/lang-switcher.html`의 스크립트가 `navigator.languages`(없으면 `navigator.language`)를 읽어
  접속자가 현재 글과 다른 지원 언어를 선호하면 상단에 작고 닫을 수 있는 배너
  (`Read this post in English →` / `한국어로 읽기 →`)를 띄운다.
- 언어 전환 바나 배너 링크를 누르면 `localStorage["i18n-post-lang"]`에 고른 언어를 저장하고,
  다음 방문부터는 그 선택을 기준으로 배너를 띄운다. (`en-US`처럼 지역 코드가 붙어도 앞 두 글자만 본다.)
- 배너의 `×`를 누르면 `localStorage["i18n-banner-dismissed:{translation_key}"]`가 남아 그 글에서는 다시 뜨지 않는다.
- JavaScript가 꺼져 있으면 배너는 보이지 않는다(`hidden` 속성으로 시작). 언어 전환 바는 서버에서 그려진 일반 링크다.

## 6. 알아 둘 한계

- `hreflang`은 같은 `translation_key` 글이 **2개 이상**일 때만 출력된다.
- 아랍어 글의 UI 문구(날짜·읽는 시간 등)는 테마에 들어 있는 `ar` 로캘을 따라 아랍어로 나오지만,
  날짜의 월 이름(`Dec`)은 서버 렌더링 시 영문 strftime(`%b`)을 쓴다. (다른 번역 언어와 같은 한계)
- `hidden` 번역 글은 사이트 내 검색(`/assets/js/data/search.json`) 색인에 없다. (언어별 검색 UI는 아직 없음)
- `feed.xml`은 테마 기본대로 최신 5개 글을 언어 구분 없이 담는다. 최근 번역 글은 RSS에 들어갈 수 있다.
- 카테고리·태그 아카이브 페이지(`/categories/...`, `/tags/...`)는 테마의 `jekyll-archives`가 만드는 전역 목록이라
  언어별로 나뉘지 않는다. 번역 글에 `categories`/`tags`를 달면 그 목록에 함께 나온다.
- 테마 파일 오버라이드(`_includes/update-list.html`, `related-posts.html`, `post-nav.html`,
  `_layouts/archives.html`, `assets/js/data/search.json`)는 Chirpy 7.6.0 원본에 언어/hidden 필터만 더한 사본이다.
  테마를 업그레이드하면 원본과 다시 맞춰야 한다.
