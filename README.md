# Keep AI Distance KR

일상과 실무를 위한 AI 활용·비교 노트. Jekyll(Chirpy 7.6) + GitHub Pages.

- 사이트: https://spearthrower.github.io/-/
- 저장소: https://github.com/SpearThrower/-
- 배포: `main` 브랜치에 푸시하면 `.github/workflows/pages-deploy.yml` 이 빌드·배포합니다.
  (Settings → Pages → Build and deployment → Source 가 **GitHub Actions** 로 설정되어 있어야 합니다.)

## 글쓰기

`_posts/` 에 `YYYY-MM-DD-제목.md` 로 추가합니다. front matter 예시:

```yaml
---
title: "글 제목"
date: 2026-12-14 09:00:00 +0900
categories: [AI 도구]
tags: [태그1, 태그2]
description: "검색 결과에 보일 120자 안팎 설명"
image:
  path: /assets/img/posts/파일이름.jpg
  alt: "이미지 설명"
---
```

이미지는 `assets/img/posts/` 에 넣습니다.

## 애드센스 코드 넣는 곳

Google AdSense 자동광고만 사용합니다. 본문 안에 수동 광고 슬롯은 넣지 않습니다.
`_config.yml` 의 `adsense:` 두 값이 실제 게시자 ID로 채워지면 `<head>` 에 로더 스크립트가 들어가고,
광고 배치는 구글 자동광고가 처리합니다.

```yaml
adsense:
  enabled: true
  client: "ca-pub-XXXXXXXXXXXXXXXX"   # ← 애드센스 게시자 ID
```

| 파일 | 역할 |
| --- | --- |
| `_includes/metadata-hook.html` | `<head>` 안의 애드센스 로더 스크립트 (자동광고) |

## 광고 차단 감지 팝업

`_includes/anti-adblock.html` 하나로 동작하며 `_layouts/default.html` 에서 모든 페이지에 포함됩니다.

- 감지 ①: 화면 밖 미끼 요소(`#adblock-bait`)의 높이·표시 여부를 확인합니다.
- 감지 ②: 애드센스 스크립트의 `onerror` 플래그와 `window.adsbygoogle` 존재 여부를 확인합니다.
  (adsense.client 가 실제 값일 때만 동작합니다.)
- 미리보기: 아무 글 주소 뒤에 `?test_adblock=1` 을 붙이면 팝업이 바로 뜹니다.

문구·색·버튼은 `_includes/anti-adblock.html` 안에서 고치면 됩니다.

## Chirpy 테마 업그레이드 시 주의

이 저장소는 Chirpy 7.6.0 의 `_layouts/default.html`, `_layouts/post.html` 을 복사해 수정한 상태입니다.
`Gemfile` 은 `~> 7.6.0` 으로 고정해 두었습니다. 테마를 올리면 두 파일을 새 버전과 다시 맞춰야 합니다.

## 저장소 이름을 바꾸고 싶다면

지금 주소는 `https://spearthrower.github.io/-/` 입니다. 저장소 이름을 `SpearThrower.github.io` 로 바꾸면
주소가 `https://spearthrower.github.io/` 로 짧아집니다. 그때 `_config.yml` 의 `baseurl` 을 `""` 로 바꿔야 합니다.
