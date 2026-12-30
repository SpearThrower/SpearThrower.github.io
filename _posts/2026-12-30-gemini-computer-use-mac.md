---
title: "Gemini Mac 컴퓨터 사용 무료로 쓰는 법: 설정과 허용·차단 앱, 안전 한계까지"
date: 2026-12-30 18:10:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Gemini, Computer use, Mac, 자동화, 보안]
image:
  path: /assets/img/posts/2026-12-30-gemini-computer-use-mac-cover.jpg
  alt: ""
toc: true
description: "Mac에서 Gemini 컴퓨터 사용으로 반복 작업을 맡기기 전에 설정과 허용·차단 앱, 안전 한계를 공식 문서 기준으로 정리해보았다."
lang: ko
translation_key: gemini-computer-use-mac
---

Gemini의 컴퓨터 사용은 Mac에서 내가 다른 앱을 쓰는 동안 따로 마련된 가상 화면에서 클릭과 타이핑, 스크롤, 메뉴 이동을 대신 해 주는 기능이다.

2026년 12월 15일부터 미국, 인도, 일본, 한국의 18세 이상 개인 Google 계정이면 영어로 무료로 쓸 수 있고, 구글 도움말에는 호주와 캐나다도 지원 국가로 올라와 있다.

채팅창에서 답만 주는 챗봇과 달리 실제 앱과 파일을 직접 건드린다. 그래서 설정에서 가장 중요한 일은 어느 앱을 열어 줄지 정하고 언제든 멈출 자리를 남겨 두는 것이다.

| 구분 | 직접 하기 | 컴퓨터 사용 |
| --- | --- | --- |
| 일하는 곳 | 앱마다 직접 | 가상 화면 |
| 반복 작업 | 손으로 클릭 | 한 번에 지시 |
| 지켜보기 | 내가 다 봄 | 실시간 미리보기 |
| 멈추기 | 내가 손을 뗌 | 작업 중지 버튼 |
| 접근 범위 | 내가 고름 | 허용 앱 목록 |

## 무엇을 할 수 있나

컴퓨터 사용은 글로 적은 요청을 Mac 안의 실제 클릭과 타이핑으로 바꿔 준다. Mac의 Gemini 앱을 열고 채팅 입력창 아래 Task를 누른 뒤 @Computer use를 멘션해 할 일을 적으면, Gemini가 따로 마련된 가상 화면에서 작업을 진행한다.

내 화면과 커서는 비어 있어서 그동안 다른 일을 계속할 수 있다.

권한을 준 앱 안에서는 클릭과 타이핑, 스크롤, 메뉴 이동이 모두 가능하고 웹사이트를 대신 돌아다닐 수도 있다. 한 앱에서 읽은 내용을 다른 앱의 작업에 쓰는 일도 된다.

구글이 공식 예로 든 작업은 Downloads 폴더의 영수증에서 금액과 날짜를 뽑아 경비 보고서 양식에 채우는 일이다. 여행 사진 폴더를 Lightroom으로 가져와 조명 필터를 입히고 배경의 잡동사니를 지운 뒤 4K PNG 파일로 내보내는 예도 있다.

브라우저를 열어 계절에 맞는 배경 이미지를 찾아 데스크톱 배경으로 지정하는 일도 맡길 수 있다.

Mac에 기본으로 들어 있는 앱은 직접 언급해서 맡긴다. @Apple Messages 뒤에 할 일을 적으면 메시지 앱과 바로 연결되고 Apple Calendar처럼 기본 앱과 연결되는 기능도 같은 방식이다.

작업이 도는 동안 채팅에 실시간 미리보기가 뜨고, Full screen을 누르면 더 크게 볼 수 있다. Stop task를 누르면 언제든 한 번에 멈춘다.

조건은 몇 가지로 좁다. 18세 이상이어야 하고 개인 Google 계정으로 로그인해야 하며, Mac의 Gemini 앱을 영어로 써야 한다.

지원 국가는 호주, 캐나다, 인도, 일본, 한국, 미국이다. 회사나 학교 계정은 Gemini 앱 자체는 열려도 이 기능은 아직 쓸 수 없다.

Mac은 macOS Sequoia 15.0 이상, Apple Silicon, RAM 8GB 이상, 여유 공간 200MB 이상이 필요하고 인터넷도 안정적으로 연결되어야 한다.

앱은 gemini.google/mac에서 받고, 릴리스 노트에는 gemini.google/desktop 주소가 적혀 있다. 업데이트는 상단 메뉴의 Gemini에서 Check for Updates를 누르고 Install update로 맞춘다.

Option + Space를 누르면 Gemini 채팅 창이 빠르게 뜨고 단축키는 설정에서 바꿀 수 있다.

[여기에 직접 써 본 2줄 메모를 넣어 주세요]

## 구체적인 실행 방법과 순서

준비는 앱 설치, 컴퓨터 사용 스위치, macOS 권한 두 가지, 앱 목록 정하기로 나뉜다. 처음부터 앱을 많이 허용하지 말고 한두 개만 열어 둔 뒤 Gemini가 움직이는 방식을 보면서 늘리는 편이 안전하다.

### 컴퓨터 사용 켜기

- Mac 앱 설치하기: gemini.google/mac에서 받은 .dmg를 열어 Gemini 아이콘을 Applications 폴더로 옮기고 실행해 로그인한다. macOS Sequoia 15.0 이상, Apple Silicon, RAM 8GB 이상, 여유 공간 200MB 이상인지 먼저 확인한다.
- 앱 최신으로 맞추기: Gemini를 연 뒤 상단 메뉴의 Gemini에서 Check for Updates를 누르고, 업데이트가 있으면 Install update를 누른다. 앱이 오래되면 일부 기능이 동작하지 않는다.
- 컴퓨터 사용 설정 열기: 화면 위쪽 Gemini Settings를 누르거나 ⌘ + , 단축키를 눌러 왼쪽 메뉴에서 Computer use로 들어간다.
- Allow Gemini to work with your Mac 켜기: 이 스위치가 Mac 조작의 총 권한이다.
- macOS 권한 두 가지 허용하기: Accessibility와 Screen & System Audio Recording을 켠다. 둘 중 하나라도 빠지면 클릭이나 화면 읽기가 막힌다.
- 파일 백업 켜기: Use on-demand file backups를 켜 두면 Gemini가 파일을 바꾸기 전에 임시 사본을 만든다. 사본은 24시간 또는 다음 요청까지 남는다.
- 차단 앱 등록하기: Blocked apps에서 Add app을 누르고 Gemini가 절대 열거나 쓰지 않았으면 하는 앱을 고른다. 비밀번호 관리자와 금융 앱을 먼저 넣는 편이 좋다.
- 허용 앱 등록하기: Allowed apps에서 Add app을 누르면 채팅에서 다시 묻지 않고 그 앱을 연다. 두 목록에서 앱을 빼려면 앱 위에 커서를 올리고 Remove를 누른다.

### 작업 맡기기

- Task 열기: 채팅 입력창 아래의 Task를 누른다. 질문만 하는 일반 채팅과 달리 실제 조작을 맡기는 자리다.
- @Computer use 멘션하고 지시하기: 어떤 앱에서 어떤 파일을 열어 어디에 결과를 넣을지 나눠서 적는다. 단계가 구체적일수록 엉뚱한 곳을 누르는 일이 줄어든다.
- 첫 권한 질문에 답하기: Gemini가 어떤 앱을 처음 쓸 때 Don't allow, Allow once, Always allow 중 하나를 묻는다. Always allow를 고르면 그 앱이 설정의 Allowed apps에 들어간다. Don't allow와 Allow once는 그 단계나 채팅에만 적용되고 설정은 그대로다.
- 미리보기로 지켜보기: 작업 중인 앱 화면이 채팅에 실시간으로 뜬다. Full screen을 누르면 크게 볼 수 있다.
- 기본 앱 직접 쓰기: Apple Messages나 Apple Calendar 같은 기본 앱은 그 앱을 멘션해 맡긴다. @Apple Messages 뒤에 할 일을 적는 방식이다.
- 중간에 멈추기: 결과가 이상하면 Stop task를 누른다. 한 번 누르면 바로 끝난다.

### 백업 확인하고 목록 되돌리기

- View backups 열기: 확인할 채팅을 고른 뒤 View backups를 열면 Gemini가 만들어 둔 임시 사본이 보인다.
- 백업 한계 확인하기: 사본은 24시간이나 다음 요청까지 남고, 앱 설정과 권한에 따라 아예 백업하지 못하는 앱도 있다.
- 허용 목록 비우기: 채팅에서 Always allow로 들어간 앱은 Allowed apps에서 Remove로 빼야 다음에 다시 묻는다.

## 적용 시 주의할 점

컴퓨터 사용은 웹사이트만이 아니라 Mac의 로그인된 계정과 파일을 직접 만지고, 화면에 떠 있는 낯선 글이 Gemini를 엉뚱한 방향으로 이끌 수도 있다. 구글이 공개한 위험 목록을 알고 시작해야 한다.

- **실수하고 예상 밖의 일을 할 수 있다**

  Gemini가 잘못된 버튼을 누를 수 있다고 보고 작업을 맡긴다. 백업을 켜 두고 결과는 직접 앱에서 확인한다. 되돌릴 수 없는 일은 직접 한다.

- **웹사이트만이 아니라 데스크톱 앱과도 정보를 나눈다**

  작업 중 본 내용과 읽은 내용이 다른 앱으로 넘어갈 수 있다. 한 앱에 있던 정보가 허용해 둔 다른 앱 안에 들어가는 셈이다.

- **로그인된 계정과 살아 있는 세션에 접근한다**

  도움말은 이 범위가 Chrome만이 아니라 Mac 기본 앱 안의 계정과 세션에도 미친다고 적는다. 이미 로그인되어 있는 앱은 새 로그인 없이 열린다.

- **되돌릴 수 없는 동작이 있다**

  Gemini가 파일을 바꾸기 전에 임시 사본을 만들려고 하지만, 앱 구조 때문에 되돌릴 수 없는 동작이 있다.

- **화면 속 낯선 내용이 앱 경계를 넘게 만든다**

  한 앱 화면에 있던 신뢰할 수 없는 글이 Gemini를 조종해 다른 허용 앱에서 일을 하게 만들 수 있다. 프롬프트 인젝션이다. 발신자를 모르는 메일과 메시지, 웹페이지, 문서를 열어 둔 채 작업하지 말고 허용 앱 목록을 작게 유지한다.

- **코드 편집기와 개발 도구는 위험을 키운다**

  코드나 텍스트 편집기, 개발 도구에 권한을 주면 셸 명령 실행이나 더 넓은 파일 시스템 변경으로 번질 수 있다. 명령을 직접 지켜보고 이해할 수 있는 경우가 아니면 허용 목록에 넣지 않는다.

- **2단계 인증 요청과 번호를 읽을 수 있다**

  데스크톱 앱이나 메신저에 뜨는 2단계 인증 요청과 번호를 읽거나 건드릴 수 있다. 인증번호가 화면에 뜬 상태로 작업을 맡기지 않는다.

- **제3자 앱 약관이 그대로 적용된다**

  일부 데스크톱 앱을 자동화하는 일은 그 앱의 이용약관과 어긋날 수 있다. 어떤 앱에 Gemini를 쓰게 할지는 사용자가 고른다.

- **민감한 동작은 그래도 확인을 받는다**

  권한을 Allow로 둬도 개인정보 공유, 이메일 발송, 데이터 영구 삭제, 결제처럼 민감한 동작이나 입력이 필요할 때는 Gemini가 먼저 확인을 받는다. 2026년 11월 19일 릴리스 노트도 로그인과 결제 앞에서 멈추고 민감한 동작 전에는 확인을 구할 수 있다고 적었다.

- **연결 앱 설정과 Mac 앱 목록은 따로 움직인다**

  Customize Connectors에서 관리하는 연결 앱 권한은 모든 작업 스레드에 적용되고 Allow와 Always ask 중에 고른다. 이 설정은 Computer use의 Blocked apps와 Allowed apps 목록을 대신하지 않는다. Mac 앱에서 Gemini가 쓸 수 있는 브라우저도 Computer use 설정에서 정한다.

- **조건이 맞지 않으면 쓸 수 없다**

  18세 미만이거나 회사·학교 계정, 영어 밖의 언어, 지원 국가 밖이면 이 기능을 쓸 수 없다. 이때는 일반 Gemini 채팅과 Speak to Window만 쓴다.

## Q&A

본문에서 다루지 않은 예외와 세부 차이만 모았다.

<style>
  .qa-box {
    margin: 1.5rem 0 2rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .qa-item {
    border: 1px solid var(--border-color, #e5e7eb);
    border-radius: 10px;
    background: var(--card-bg, rgba(128, 128, 128, 0.04));
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }
  .qa-item[open] {
    border-color: var(--link-color, #2a7ae2);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  }
  .qa-q {
    list-style: none;
    cursor: pointer;
    padding: 1rem 1.15rem;
    display: flex;
    align-items: center;
    gap: 0.7rem;
    font-weight: 600;
    color: var(--heading-color, inherit);
    line-height: 1.45;
  }
  .qa-q::-webkit-details-marker {
    display: none;
  }
  .qa-badge {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.55rem;
    height: 1.55rem;
    border-radius: 6px;
    background: var(--link-color, #2a7ae2);
    color: #fff;
    font-size: 0.8rem;
    font-weight: 700;
  }
  .qa-q-text {
    flex: 1;
  }
  .qa-q::after {
    content: "+";
    flex-shrink: 0;
    font-size: 1.15rem;
    font-weight: 500;
    color: var(--text-muted-color, #888);
    transition: transform 0.2s ease;
  }
  .qa-item[open] .qa-q::after {
    content: "−";
  }
  .qa-a {
    padding: 0.9rem 1.15rem 1.1rem 3.4rem;
    border-top: 1px solid var(--border-color, #e5e7eb);
    color: var(--text-color, inherit);
    font-size: 0.96rem;
    line-height: 1.7;
  }
  .qa-a p:last-child {
    margin-bottom: 0;
  }
</style>
<div class="qa-box">
  <details class="qa-item" open>
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">컴퓨터 사용은 Speak to Window, 연결 앱과 무엇이 다른가</span></summary>
    <div class="qa-a"><p>Speak to Window는 음성 기능이다. fn 키를 누른 채 말하면 Gemini가 소리를 다듬고 지금 선택한 창과 선택한 내용을 맥락으로 받아 활성 창에 답을 넣는다. 받아쓰기, 문장 다듬기, 파일 요약, 이미지 생성을 맡길 수 있고 아직 순차적으로 풀리고 있다.</p><p>컴퓨터 사용은 가상 화면에서 앱을 직접 클릭하고 타입하며 스크롤하는 작업이다. 연결 앱은 Google Workspace와 Gemini Notebook, YouTube Music처럼 Customize Connectors에서 동작별로 Allow나 Always ask를 정하는 서비스다. 그 동작 권한은 Mac의 차단·허용 앱 목록과 별개로 움직인다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">다른 기기에서 Mac을 조종하게 할 수 있나</span></summary>
    <div class="qa-a"><p>도움말은 다른 기기에서 Mac을 제어해 달라고 요청할 때도 Gemini가 그 앱에 대한 권한을 가지고 있으면 데스크톱 앱 작업까지 할 수 있다고 적는다. 어떤 앱을 열 수 있는지는 같은 Computer use 설정이 정하므로, 차단 앱은 닿지 못하고 허용 앱은 다시 묻지 않고 쓴다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">12월 15일 공지는 4개국인데 도움말은 6개국인 이유는 무엇인가</span></summary>
    <div class="qa-a"><p>2026년 12월 15일 릴리스 노트는 미국, 인도, 일본, 한국의 18세 이상 개인 Google 계정에 영어로 무료 개방한다고 적었다. 도움말의 What you need에는 호주와 캐나다가 더 올라 있다.</p><p>릴리스 노트는 발표 당시를 남긴 기록이고 도움말은 바뀔 때마다 고치는 문서라서, 내 Mac에서 기능이 보여야 하는지 판단할 때는 도움말 목록을 기준으로 본다. 두 문서 모두 영어, 18세 이상, 개인 계정 조건은 같다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">어떤 브라우저를 쓰고 유료 구독이면 무엇이 달라지나</span></summary>
    <div class="qa-a"><p>Mac 앱에서 Gemini가 쓸 수 있는 브라우저는 Computer use 설정에서 관리한다. gemini.google.com의 Settings &gt; Browser에서는 브라우저를 열기 전에 묻도록 Always ask로 둘지 묻지 않게 Allow로 둘지 정하고, 저장된 원격 브라우저 데이터를 지울 수 있다.</p><p>Google AI 구독이 있으면 Preferences에서 탐색 방식을 고를 수 있다. Let Gemini decide는 상황에 따라 기기 안의 Chrome이나 원격 브라우저를 쓰고, Remote browser only는 자리를 비워 기기를 쓸 수 없을 때 동작한다. 원격 브라우저는 로그인 정보가 담긴 쿠키를 세션 사이에 저장하므로 지우는 항목이 따로 있는 것이다.</p></div>
  </details>
</div>
