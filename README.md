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

`_config.yml` 의 `adsense:` 세 값만 바꾸면 됩니다.

```yaml
adsense:
  enabled: true
  client: "ca-pub-XXXXXXXXXXXXXXXX"   # ← 애드센스 게시자 ID
  slot_top: "0000000000"              # ← 글 상단 광고 단위 slot
  slot_bottom: "0000000000"           # ← 글 하단 광고 단위 slot
```

값이 placeholder 인 동안에는 실제 광고 요청을 보내지 않고 자리 표시 박스만 보입니다.
실제 값으로 바꾸면 다음이 자동으로 켜집니다.

| 파일 | 역할 |
| --- | --- |
| `_includes/metadata-hook.html` | `<head>` 안의 애드센스 로더 스크립트 |
| `_includes/adsense.html` | `<ins class="adsbygoogle">` 광고 단위 (상·하단 공용) |
| `_layouts/post.html` | 본문 상단·하단에 광고 단위를 넣는 위치 |

광고 단위를 직접 손으로 넣고 싶으면 `_layouts/post.html` 의
`{% include adsense.html slot=... name="top" %}` 자리에 `<ins>` 태그를 그대로 붙여도 됩니다.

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
