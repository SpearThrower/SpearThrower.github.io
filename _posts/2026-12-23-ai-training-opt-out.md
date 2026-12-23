---
title: "ChatGPT·Gemini·Claude 대화 기록은 남기고 AI 학습만 끄는 법 (2026년 12월 기준)"
date: 2026-12-23 18:05:00 +0900
categories: [AI 도구, 보안·개인정보]
tags: [ChatGPT, Gemini, Claude, AI학습거부, 개인정보보호]
image:
  path: /assets/img/posts/2026-12-23-ai-training-opt-out-cover.jpg
  alt: ""
toc: true
description: "ChatGPT·Gemini·Claude에서 대화 기록은 그대로 남긴 채 AI 학습에만 쓰이지 않도록 토글을 끄는 순서와 피드백·음성·업무 계정 예외를 정리해보았다."
---

ChatGPT, Gemini, Claude 셋 다 대화 기록은 그대로 두고 모델 학습에 쓰이는 것만 따로 끌 수 있다. 각 서비스 설정 화면에서 학습용 토글 하나를 내리면 되고, 기록 보관이나 대화 검색 기능은 그대로 남는다. 다만 세 곳 모두 토글 이름과 위치가 다르고, 피드백 버튼이나 음성 대화처럼 본 토글 밖에서 따로 움직이는 설정이 있어서 그것까지 같이 봐야 한다.

| 항목 | ChatGPT | Gemini | Claude |
| --- | --- | --- | --- |
| 토글 위치 | Settings › Data controls | Settings › Gemini History | Settings › Privacy |
| 대화 기록 | 그대로 유지 | 그대로 유지 | 그대로 유지 |
| 기본 상태 | 학습 공유 켜짐 | 콘텐츠 학습 켜짐 | 설정 화면에서 선택 |
| 음성 설정 | 별도 토글 | 별도 토글 | 모바일만 |
| 임시 대화 | Temporary Chat | History 끄기 | 시크릿 채팅 |
| 업무 계정 | 기본 미학습 | 관리자 통제 | 기본 미학습 |

## 무엇을 할 수 있나

AI 학습을 끈다고 해서 대화 기록이 사라지거나 서비스가 제한되는 것은 아니다. 이 설정으로 바꿀 수 있는 것은 내가 나눈 대화가 앞으로 새 모델을 다듬는 데 쓰이는지 여부 하나이고, 기록은 계정에 그대로 남아 나중에 다시 열어볼 수 있다.

평소에 AI와 주고받는 질문과 답변은 모델 성능을 높이는 자료로 쓰인다. 예를 들어 내가 어떤 문장을 고쳐 달라고 하고 AI가 답을 내놓으면, 그 한 쌍이 "이런 질문에는 이런 답이 더 낫다"는 판단 자료가 되는 식이다. 이 글에서 말하는 학습 끄기는 앞으로의 대화가 그 자료에 포함되지 않게 하는 것, 즉 옵트아웃(기본으로 자동 포함된 설정에서 빠지는 것)이다.

헷갈리기 쉬운 지점은 기록 저장과 학습 공유가 서로 다른 설정이라는 점이다. ChatGPT에서는 대화를 보관함으로 옮기는 아카이브만 해서는 학습 제외가 되지 않고 반드시 토글을 꺼야 한다. Gemini는 2026년 12월 기준으로 Gemini History(기록을 저장하는 기능)와 생성형 AI 모델 학습 토글이 분리되어 있어서, 기록은 남긴 채 학습만 끌 수 있게 되어 있다. Claude도 Privacy 화면의 모델 개선 토긘이 기록 보관과 별개로 동작한다.

무엇이 그대로 남는지도 짚어 둘 필요가 있다. 대화 기록, 지난 대화 찾기, 프로젝트 안의 대화, 메모리 같은 부가 기능은 학습 설정을 바꿔도 유지된다. 반대로 대화 자체를 남기고 싶지 않다면 각 서비스가 따로 마련해 둔 임시 채팅(Temporary Chat)이나 시크릿 채팅(Incognito chat)을 쓰면 되는데, 이건 기록을 남기지 않는 방식이라 이 글의 목적과는 결이 다르다.

한 가지 한계도 분명히 해 두자면, 학습을 끄는 선택은 앞으로 시작되는 학습에만 적용된다. 이미 학습이 끝난 모델이나 한창 진행 중인 학습에서 내 대화만 쏙 빼내는 방법은 세 서비스 모두 제공하지 않는다.

## 구체적인 실행 방법과 순서

순서는 ChatGPT의 Data controls, Gemini의 Gemini History, Claude의 Privacy 화면에서 학습 토글을 각각 끄고, 음성·임시 대화 같은 부가 설정을 확인하는 흐름이다. 세 서비스 모두 설정이 계정 단위로 묶여 있어 한 기기에서 끄면 같은 계정으로 로그인한 다른 기기에도 적용되고, 업무·학교 계정은 관리자가 따로 정한다.

### ChatGPT에서 학습 공유 끄기

- 웹 ChatGPT에 로그인한 뒤 프로필 메뉴 열기
- `Settings` 선택하고 `Data controls` 열기
- `Improve the model for everyone` 토글 끄기
- iOS·Android에서는 Home 탭이 보이면 Home 탭을 누르고 사이드바 열기
- 사이드바에서 프로필 아이콘 눌러 `Settings` → `Data controls`로 들어가 같은 토글 끄기
- 로그아웃 상태로 쓴다면 `Settings`에서 따로 끄고 그 브라우저에만 저장되는 점 확인하기
- 개인 계정으로 Codex를 쓴다면 웹 ChatGPT의 같은 설정에서 확인하기
- 보관(Archived)·잠금(Locked)·프로젝트 대화가 그대로 남아 있는지 확인하기

개인 작업 공간의 Free·Plus·Pro 계정은 데이터 공유가 기본으로 켜져 있고, 토글을 끄면 기록을 유지한 채 학습 공유만 빠진다. 끄기 전후로 대화 기록은 달라지지 않는다. 일반 대화는 기록에 남고, 보관한 대화는 보관 상태 그대로이며, 잠금 대화는 사이드바·검색·최근 항목·알림·미리보기에서 숨겨질 뿐 저장은 유지된다. 프로젝트 대화도 프로젝트 안에 그대로 있다. 다만 대화를 보관 처리하는 것만으로는 학습 제외가 되지 않는다는 점을 공식 문서가 분명히 적어 두고 있다.

Codex는 개인 ChatGPT 계정으로 쓸 때 이 설정을 그대로 따르므로 웹 ChatGPT의 `Settings`에서 바꾸면 된다. 반면 Business·Enterprise·Edu 작업 공간과 API 입력·출력은 기본적으로 모델 학습에 쓰이지 않는다. 로그아웃 상태에서 끈 선택은 계정이 아니라 그 브라우저에 저장되기 때문에, 다른 기기나 브라우저에서 로그아웃 상태로 쓴다면 거기서 또 꺼야 한다.

임시 채팅은 기록에도 안 뜨고 메모리도 만들거나 고치지 않으며 모델 학습에도 쓰이지 않는다. 대신 안전 목적을 위해 최대 30일까지 보관될 수 있다. 대화를 시작하기 전에 개인화 여부를 고를 수 있고, 임시 채팅을 저장하면 일반 대화가 되어 계정의 개인화·모델 학습 설정을 따르게 된다.

음성 모드는 학습 공유 설정이 따로 있다. 또 신뢰 액세스 프로그램인 Daybreak Blue도 `Data controls` 안에 별도의 모델 개선 설정이 있고 기본 켜짐이므로, 해당 기능을 쓴다면 함께 끄는 편이 좋다.

### Gemini에서 콘텐츠 학습만 끄기

- gemini.google.com에 로그인한 뒤 화면 하단 `Settings` 누르기
- `Gemini History` 항목 열기
- `Chat content including text & uploads` 체크박스 해제하기
- 안내 창이 뜨면 `Turn off` 눌러 적용하기
- `Audio and Gemini Live videos & screenshares` 항목도 꺼져 있는지 확인하기
- 필요하면 자동 삭제 기간을 3개월·18개월·36개월·자동 삭제 안 함 가운데 고르기
- 체크박스가 눌리지 않으면 Gemini History가 꺼져 있는지 보고 History를 켠 뒤 다시 설정하기

2026년 12월 14일 갱신된 Gemini Apps Privacy Hub 기준으로, 이제 Gemini History는 기록을 저장하는 기능이고 생성형 AI 모델 학습은 그 안의 별도 체크박스로 관리된다. 18세 이상 계정은 `Chat content including text & uploads`(텍스트와 첨부파일을 포함한 채팅 내용)가 기본 켜짐이라, 이 항목만 해제하면 대화 기록은 남기면서 앞으로의 대화가 생성형 AI 모델 학습에 쓰이지 않게 된다. `Audio and Gemini Live videos & screenshares`(오디오와 Gemini Live 영상·화면 공유)는 기본 꺼짐이지만, 음성으로 대화하거나 화면을 공유한 적이 있다면 켜져 있는지 한 번 확인해야 한다.

자동 삭제 기본값은 18개월이고 3개월이나 36개월, 자동 삭제 안 함으로 바꿀 수 있다. 다만 이 두 체크박스는 Gemini History가 켜져 있어야 조작할 수 있다. History 자체를 완전히 끄면 Device assistance, Gemini Notebook, 메시지 전송, Phone, WhatsApp 정도만 남고 검색·개인화·요약을 포함한 여러 연결 앱(Connected Apps)이 제한된다. 게다가 History가 꺼져 있어도 대화는 약 2개월간 저장되어 응답 생성과 피드백 처리, 서비스 보호에 쓰인다. 그러니 기록은 남기고 학습만 끄고 싶다면 History는 켜 둔 상태에서 콘텐츠 학습 체크박스만 해제하는 쪽이 맞다.

회사·학교 계정으로 Gemini를 쓰면 Gemini History 설정을 Google Workspace 관리자가 제어하므로 직원이 알아서 바꾸지 못할 수 있다. 자동 삭제 기간이나 보관 기간이 보이지 않는다면 관리자 정책에 걸린 경우다.

[여기에 직접 써 본 2줄 메모를 넣어 주세요]

### Claude에서 모델 개선 끄기

- 웹·데스크톱에서 이름을 누르고 `Settings` 열기
- `Privacy` 열기 (claude.ai/settings/data-privacy-controls로 바로 이동해도 된다)
- `Help Improve our AI models` 토글 끄기
- 모바일 앱에서도 이름 → `Settings` → `Privacy`로 들어가 같은 토글 끄기
- iOS·Android에서 음성을 쓴다면 `Settings > Privacy`의 `Allow us to use your voice data`도 확인하기
- 기록을 남기지 않을 대화는 새 채팅 우측 상단 유령 아이콘을 눌러 시크릿 채팅으로 시작하기

이 설정은 Free·Pro·Max·Ultra 같은 소비자 플랜과 그 계정에서 쓰는 Claude Code에 적용된다. Team·Enterprise·API·Gov·Education은 상업용 약관이라 기본 미학습이다. 학습을 허용하면 새 대화와 재개한 대화가 비식별(누구의 대화인지 알아볼 수 없게 처리한) 형태로 모델 학습 파이프라인에서 최대 5년 보관되고, 허용하지 않으면 기존처럼 30일 보관 정책이 이어진다. 학습을 끄면 이전에 저장해 둔 대화와 코딩 세션도 앞으로 돌아가는 학습에는 쓰이지 않는다. 대화를 지우면 기록에서 즉시 사라지고 백엔드 저장소에서 30일 안에 삭제된다.

모바일 앱의 음성 공유 설정은 기본 꺼짐이고, 웹과 데스크톱에는 그 항목이 아예 나타나지 않는다. 음성 대화의 오디오는 원래 보관하지 않고 글로 바꿔 기록에 저장하는데, 이 텍스트에도 내 Privacy 설정이 똑같이 적용된다. 시크릿 채팅은 학습 설정을 켜 두었더라도 학습에 쓰이지 않고 기록·메모리에도 남지 않으며 30일간 보관된다. 다만 프로젝트 안에서는 유령 아이콘이 보이지 않아 쓸 수 없고, 한 번 닫으면 다시 열거나 일반 대화로 바꿀 수 없다.

## 적용 시 주의할 점

학습 토글을 꺼도 모든 대화가 학습에서 빠지는 것은 아니다. 피드백 버튼, 음성 모드, 안전 분류기(유해한 대화를 자동으로 걸러내는 장치)에 걸린 대화는 별도 예외로 남는다.

- **좋아요·싫어요를 누르면 그 대화가 학습 대상이 된다.** ChatGPT는 옵트아웃 상태여도 응답의 좋아요·싫어요 피드백을 누르면 피드백에 연결된 대화 전체가 모델 학습에 쓰일 수 있다. Claude도 피드백을 내면 관련 대화 전체를 비식별 처리해 최대 5년 보관하고 모델 학습에 이용할 수 있다. Gemini도 피드백을 제출하면 예외가 되고, Google은 서비스 보호와 품질 개선을 위해 인간 검토자(사람이 직접 대화를 읽고 점검하는 검토자)가 검토한 대화를 계정과 분리해 최대 3년 보관한다. 이 대화는 기록을 삭제하거나 나중에 설정을 꺼도 유지된다.
- **안전 분류기에 걸린 대화는 안전 모델 개선에 쓰일 수 있다.** 세 서비스 모두 안전 분류기에 걸린 대화는 학습을 꺼 두어도 안전장치나 신뢰·안전 모델을 개선하는 데 쓰일 수 있다고 공식 문서에 명시한다. 특히 민감한 이야기라면 설정에만 기대지 말고 처음부터 넣지 않는 편이 안전하다.
- **음성은 텍스트와 별도 토글이다.** ChatGPT Voice mode, Daybreak Blue, Gemini의 Audio and Gemini Live videos & screenshares, Claude 모바일의 Allow us to use your voice data가 각각 따로 움직인다. 텍스트 토글만 끄고 음성 쪽을 그대로 두면 음성 대화는 학습 공유 대상으로 남는다.
- **인간 검토와 정책 위반 보관은 설정과 별개다.** Gemini는 인간 검토자가 본 대화를 최대 3년, Claude는 자동 안전 시스템이 정책 위반으로 표시한 대화의 입출력을 최대 2년, 안전 분류 점수를 최대 7년 보관한다. Google이 밝히듯 내 Gemini 설정이 바꾸는 건 생성형 AI 모델 학습뿐이고, 서비스 보호와 사람 검토까지 막아 주지는 않는다.
- **업무·학교 계정은 관리자 결정을 따른다.** ChatGPT Business·Enterprise·Edu·API는 기본 미학습이지만 관리자나 보호자 설정이 개인 토글을 제한할 수 있다. Gemini Workspace 계정은 관리자가 Gemini History 설정을 쥐고 있어 보관 기간을 못 바꿀 수 있고, History를 꺼 두면 쓸 수 있는 연결 앱이 크게 줄어든다. Claude Team·Enterprise·API·Gov·Education은 상업용 약관이라 기본 미학습이다.
- **옵트아웃은 미래 학습에만 적용된다.** 이미 학습이 시작됐거나 끝난 모델에서 내 대화를 소급해 빼는 건 안 된다. 다만 OpenAI는 옵트아웃한 대화에서 나온 합성 데이터나 사고 사슬(모델이 답을 내기 전에 거치는 중간 추론 과정) 같은 파생 데이터(대화를 바탕으로 새로 만들어 낸 2차 자료)도 학습에 쓰지 않는다고 밝혔다. Claude도 학습을 끄면 이전에 저장해 둔 대화를 향후 학습 실행에 쓰지 않는다.
- **아카이브와 데이터 삭제는 옵트아웃이 아니다.** ChatGPT에서 대화를 보관하거나 숨겨도 학습 공유 설정은 그대로 적용된다. 기록을 지우는 것과 앞으로의 학습을 끄는 것도 별개 작업이라, 둘 다 원하면 하나씩 따로 해야 한다.

## Q&A

본문에서 다루지 않은 계정 분리, 임시 대화 처리, 코딩 도구·커넥터, 바로가기 주소만 따로 모았다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">계정을 여러 개 쓰거나 공용 기기에서 로그아웃 상태로 쓴다면 설정을 각각 해야 하나</span></summary>
    <div class="qa-a"><p>로그인한 계정 기준으로 설정이 잡히므로, 계정이 다르면 각각 꺼야 한다. ChatGPT는 로그인 상태에서 바꾼 <code>Improve the model for everyone</code>이 그 계정의 웹과 모바일 전체에 적용되지만, 로그아웃 상태에서 고른 값은 계정이 아니라 그 브라우저에만 저장된다. 그래서 공용 PC에서 로그아웃 상태로 ChatGPT를 쓴다면 그 브라우저에서 따로 한 번 더 꺼 둬야 한다.</p><p>Gemini는 Google 계정마다 Gemini History 설정이 따로 있고, 개인 계정과 회사·학교 Workspace 계정을 함께 로그인해 두었다면 각각 들어가 확인해야 한다. Workspace 계정은 관리자 정책이 우선이라 옵션이 아예 비활성화될 수 있다. Claude도 개인 계정과 업무 계정의 <code>Privacy</code> 화면을 따로 열어 봐야 한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">임시 채팅을 잘못 저장했거나 시크릿 채팅을 닫아 버리면 어떻게 되나</span></summary>
    <div class="qa-a"><p>ChatGPT의 임시 채팅은 시작 전에 개인화 여부를 고를 수 있고, 기록과 메모리에 남지 않으며 안전 목적을 위해 최대 30일 보관된다. 이 대화를 저장하면 그 순간 일반 대화가 되어 내 계정의 개인화·모델 학습 설정을 그대로 따르게 된다. 학습을 끄지 않았다면 저장한 순간부터 학습 공유 대상이 될 수 있으니 주의해야 한다.</p><p>Claude의 시크릿 채팅은 시작한 뒤 일반 대화로 바꾸거나 기록에 저장할 수 없고, 닫으면 다시 열리지 않는다. 프로젝트 안에서는 시크릿 모드를 못 쓰는데, 이때는 대화를 남기면서 메모리만 피하려면 첫 메시지를 보내기 전에 <code>+</code> 메뉴에서 Memory를 끄면 된다. 그러면 대화는 기록에 남아 나중에 검색도 되지만 메모리에 읽고 쓰지 않는다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Codex·Claude Code 대화나 연결 앱에서 가져온 자료도 학습에 들어가나</span></summary>
    <div class="qa-a"><p>ChatGPT는 개인 계정으로 쓰는 Codex 대화도 <code>Data controls</code>의 <code>Improve the model for everyone</code>을 따른다. 설정을 바꾸려면 웹 ChatGPT의 <code>Settings</code>에서 바꾸면 되고, 앱별로 따로 있는 설정이 아니다. Claude는 소비자 플랜 계정에서 쓰는 Claude Code 세션까지 같은 모델 개선 설정을 따르며, 끄면 새 채팅과 코딩 세션이 학습에 쓰이지 않는다.</p><p>Claude가 Google Drive 같은 커넥터나 MCP 서버를 통해 가져온 원문 콘텐츠는 학습 데이터에 포함되지 않는다. 다만 그 내용을 내가 대화 안에 직접 복사해 붙이면 대화의 일부가 되므로 똑같이 취급된다. Gemini는 History를 꺼 두면 쓸 수 있는 연결 앱이 몇 개로 줄어드는 만큼, 기록을 남기며 연결 앱까지 쓰려면 History는 켜 두고 콘텐츠 학습 항목만 끄는 편이 낫다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">설정 화면을 빠르게 여는 공식 주소는 어디인가</span></summary>
    <div class="qa-a"><p>ChatGPT는 <a href="https://chatgpt.com/settings/data-controls">chatgpt.com/settings/data-controls</a>, Claude는 <a href="https://claude.ai/settings/data-privacy-controls">claude.ai/settings/data-privacy-controls</a>로 로그인 상태에서 바로 열면 된다. Gemini는 <a href="https://gemini.google.com">gemini.google.com</a> 하단의 Settings &gt; Gemini History나 <a href="https://myactivity.google.com/product/gemini">myactivity.google.com/product/gemini</a>에서 같은 화면을 연다.</p><p>주소를 직접 치기 번거롭다면 각 서비스 설정 메뉴에서 같은 이름을 찾아도 된다. 다만 Gemini는 History가 꺼져 있으면 학습 체크박스가 동작하지 않고, 업무 계정에서는 주소를 열어도 관리자 정책 때문에 항목이 보이지 않거나 잠겨 있을 수 있다.</p></div>
  </details>
</div>
