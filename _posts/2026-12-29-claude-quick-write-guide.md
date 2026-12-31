---
title: "Claude Quick Write로 어느 앱에서나 받아쓰기·초안 작성하기: Mac·Windows·Linux 설정과 주의점"
date: 2026-12-29 18:10:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Claude, Quick Write, 음성 받아쓰기, 데스크톱 앱, 생산성]
image:
  path: /assets/img/posts/2026-12-29-claude-quick-write-guide-cover.jpg
  alt: ""
toc: true
description: "Mac·Windows·Linux 앱 어디서나 말로 쓰고 고치는 Claude Quick Write 설정과 한계를 공식 문서 기준으로 정리해보았다."
lang: ko
translation_key: claude-quick-write-guide
---

Claude Quick Write는 지금 커서가 놓인 앱 안에서 키를 누르고 말하면 문장이 바로 찍히게 해 주는 기능이다. Claude 데스크톱 앱에서 2026년 12월 17일 [베타로 시작했고](https://claude.com/changelog/dictate-with-quick-write) macOS와 Windows, Linux에서 쓸 수 있다.

| 구분 | 복사·붙여넣기 | Quick Write |
| --- | --- | --- |
| 쓰는 곳 | Claude 채팅창 | 지금 커서 자리 |
| 순서 | 복사 후 붙여넣기 | 키 누르고 말하기 |
| 초안 작성 | 채팅에서 요청 | 그 자리에서 요청 |
| 문장 수정 | 선택 후 채팅 | 선택 후 바로 요청 |
| 준비 | 필요 없음 | 받아쓰기 켜기 |

## 무엇을 할 수 있나

Quick Write는 Claude 데스크톱 앱에 들어 있지만 글은 다른 앱에 쓴다. 이메일 본문이나 메신저 입력창처럼 글을 넣을 곳을 클릭하고, 키를 누른 채로 말하다가 손을 떼면 방금 한 말이 커서 자리에 들어간다.

Claude 창을 열어 두거나 대화를 새로 만들 필요가 없다. 지금 보고 있는 화면에서 하던 일을 그대로 이어 가며 문장만 말로 채우는 방식이다.

키는 세 가지로 나뉜다. 받아쓰기는 말한 내용을 그 자리에 옮기고, 음성 요청은 말로 초안 작성이나 수정을 부탁하며, 타이핑 요청은 같은 부탁을 글로 적어 넣는다.

지원 범위는 [Claude 데스크톱 앱 19.28495.0 이상](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)이다. macOS는 14 이상, Windows와 Linux는 X11 세션이 기준이고 Wayland에서는 동작하지 않는다. 베타라서 Free·Pro·Max·Ultra 요금제에서 열리고 Team·Enterprise에는 아직 없다. 회사나 학교가 관리하는 기기에서는 관리자가 허용하기 전까지 꺼져 있다.

받아쓰기 단축키는 macOS에서 오른쪽 Command 키, Windows와 Linux에서 오른쪽 Ctrl 키다. Claude는 키를 누르고 있는 동안만 듣고 손을 떼는 순간 입력을 마친다.

Clean up dictation이 켜져 있으면 말실수와 말하다 고친 부분을 Claude가 정리한다. [공식 글](https://claude.com/resources/articles/talk-instead-of-type)은 "Let's meet at 3, actually, make it 4"라고 말했을 때 "Let's meet at 4"로 다듬어 주는 예를 든다. 이 기능은 기본으로 켜져 있고 설정에서 끌 수 있다.

입력할 칸이 없는 창이라면 받아쓴 글이 클립보드에 복사된다. 받아쓰기는 60개 언어를 지원하고 영어를 뺀 언어는 베타이며, 음성 모드는 50개 언어를 지원한다.

말로 부탁하는 음성 요청은 macOS에서 오른쪽 Command와 오른쪽 Option을 함께, Windows와 Linux에서 오른쪽 Ctrl과 오른쪽 Shift를 함께 누르고 말한다. "목요일은 괜찮다고 전해 달라"처럼 하고 싶은 말을 그대로 말하면 Claude가 답장 초안을 만들거나 글을 고쳐 준다.

타이핑 요청은 macOS의 오른쪽 Option 키, Windows와 Linux의 오른쪽 Alt 키를 누르고 부탁을 글로 적는다. 어떤 문장을 쓸지 정해졌거나 말로 부탁하기 번거로운 이름과 숫자를 넣을 때 유용하다.

세 가지 키 모두 글을 넣을 자리를 먼저 클릭하는 데서 시작한다. 선택한 문장이 있으면 그 문장을 고치거나 질문하는 데 쓸 수 있고, 짧은 새 글은 곧바로 입력되며 긴 글이나 질문은 미리보기나 답변 카드로 먼저 보인다.

[여기에 직접 써 본 2줄 메모를 넣어 주세요]

## 구체적인 실행 방법과 순서

준비는 설정을 하나 켜고 macOS 권한을 허용하면 끝난다. 켜 두고 나면 앱을 옮겨 다니며 세 가지 키로 받아쓰기와 작성 요청을 바로 쓸 수 있다.

### Quick Write 켜기

- Claude 데스크톱 앱 최신으로 맞추기: 버전이 19.28495.0 이상이어야 한다. macOS는 14 이상이고 Windows와 Linux는 X11 환경에서 돈다.
- 설정 화면 열기: Claude 데스크톱 앱의 Settings에서 Desktop app으로 들어간다. 옛 설정 화면을 쓰는 버전이라면 Settings의 System 아래 This computer에 같은 항목이 있다.
- Dictate anywhere 켜기: Quick write 항목 아래에 있는 스위치를 켠다.
- 데이터 전송 안내 확인하기: 무엇이 전송되는지 적힌 안내를 읽고 Got it.을 누른다. 같은 스위치를 끄면 언제든 기능이 멈춘다.
- macOS 권한 허용하기: 손쉬운 사용과 마이크 권한을 허용한다. 두 권한이 막히면 키를 눌러도 반응하지 않거나 소리가 들어오지 않는다.
- 요금제와 관리 기기 확인하기: Free·Pro·Max·Ultra 요금제에서 쓸 수 있고 Team·Enterprise에는 아직 없다. 관리 기기라면 관리자에게 허용을 요청한다.

### 세 가지 키로 받아쓰기와 요청하기

- 받아쓰기로 문장 넣기: 글을 넣을 칸을 클릭하고 오른쪽 Command나 오른쪽 Ctrl 키를 누른 채로 말한다. 말을 마치면 키에서 손을 뗀다.
- 말실수 정리 맡기기: Clean up dictation이 켜져 있으면 "3시에 만나자, 아니 4시에"처럼 말을 바꿔도 마지막 의도대로 정리된다.
- 정리 전 원문 받기: Claude가 문장을 정리하는 중에 Esc를 누르면 다듬기 전 원문이 그대로 입력된다.
- 음성 요청으로 초안 받기: 오른쪽 Command와 오른쪽 Option, 또는 오른쪽 Ctrl과 오른쪽 Shift를 함께 누르고 하고 싶은 말을 한다. "목요일은 된다고 전하고 2시도 가능한지 물어봐 줘"처럼 말하면 답장 초안이 나온다.
- 타이핑 요청으로 정확히 부탁하기: 오른쪽 Option이나 오른쪽 Alt 키를 누른 채로 부탁 내용을 적는다. 조용한 곳에서 일하거나 정확한 이름과 수치를 넣어야 할 때 쓴다.
- 미리보기 확인하기: 짧은 새 글은 보통 곧바로 입력된다. 긴 글과 질문은 미리보기나 답변 카드로 먼저 나오니 내용을 보고 넣는다.
- 선택한 문장 고치기: 바꾸고 싶은 문장을 드래그해서 선택한 뒤 요청하면 Claude가 다듬거나 질문에 답한다. 짧게 줄이거나 더 부드럽게 바꿔 달라고 부탁할 수 있다.
- 2분 제한 기억하기: 받아쓰기는 2분이 지나면 스스로 끝난다. 긴 이메일은 문단 단위로 나눠 말한다.

### 설정 다듬기

- 키 바꾸기와 끄기: Settings > Desktop app > Quick write에서 단축키를 바꾸거나 Off로 둔다.
- Clean up dictation 조절하기: 정리된 문장이 낫다면 켜 두고 말한 그대로 남겨야 한다면 끈다.
- Words to recognize 채우기: 자주 쓰는 이름과 제품명을 최대 30개까지 넣는다. 키를 누르는 순간 이 목록이 전송되고 인식 정확도가 올라간다.
- 모델 고르기: 부탁을 처리할 모델을 같은 화면에서 고른다.
- 입력 금지 앱 정하기: never-type list에 Claude가 글을 넣지 않았으면 하는 앱을 적는다. 비밀번호 관리자와 금융 앱처럼 실수로 건드리면 안 되는 곳을 넣기 좋다.

## 적용 시 주의할 점

Quick Write는 거의 모든 앱에 글을 넣지만 들어가지 않는 곳이 분명히 있고, 이미 서식이 있는 글을 고치면 서식이 사라진다. 데이터가 전송되는 시점에도 0.7초라는 기준이 있어 알아 둘 만하다.

- **동작하지 않는 곳**

  터미널, 비밀번호 관리자, 보안 입력 칸, never-type list에 넣은 앱, 글을 쓸 수 없는 곳에서는 동작하지 않는다. 코드 편집기에서 여러 줄을 넣으려 하면 입력하는 대신 Copy 버튼이 뜬다.

  Claude 데스크톱 앱 안에서는 미리보기와 포함된 페이지에서 동작하지 않는다. 아티팩트와 시크릿 채팅에서는 받아쓰기만 된다.

  Google Docs에서는 고치고 싶은 문장을 타이핑 요청 칸에 직접 붙여 넣어야 한다. 받아쓰기로 문단을 덮어쓰는 방식이 통하지 않는다.

- **서식이 평문으로 바뀐다**

  선택한 글을 바꿀 때 결과는 평문으로 들어간다. 링크와 굵은 글씨 같은 서식은 빠지므로 서식이 중요한 문서를 고칠 때는 원본을 따로 남겨 둔다.

  짧은 답장을 다듬는 일에는 문제가 되지 않지만 보고서나 표처럼 꾸밈이 들어간 문서라면 바꾸기 전에 사본을 하나 더 만들어 두는 편이 안전하다.

- **0.7초 뒤에 소리가 전송된다**

  키를 누르면 Words to recognize가 최대 30개까지 곧바로 전송되고, 0.7초가 지나면 오디오가 전송되기 시작한다. 오디오에는 주변 사람이 말하는 소리도 함께 담긴다.

  오디오 자체는 저장되지 않고 받아쓴 원문도 Claude가 정리하거나 후속 작업을 부탁하지 않으면 저장되지 않는다. 다만 요청과 정리된 받아쓰기는 대화 기록에는 남지 않으면서 사용량 한도에는 잡힌다.

- **창 내용은 허락을 받은 뒤에만 읽는다**

  Quick Write는 스크린샷을 찍지 않는다. 아무것도 선택하지 않았을 때 Claude가 창의 글을 읽어도 되는지 먼저 묻고, Always를 고르면 그 앱의 모든 창이나 그 사이트의 모든 페이지에 적용된다.

  비밀번호 칸과 비밀번호 관리자가 숨김으로 표시한 클립보드 항목, 브라우저의 시크릿 창은 읽으려고 설계되지 않았다. macOS와 Windows에서는 브라우저로 연 claude.ai와 claude.com 페이지를 읽지 않지만, 직접 선택한 텍스트는 요청에 함께 전송된다.

  창에는 남이 보낸 메시지처럼 다른 사람의 글이 섞여 있을 수 있고 그 글자가 Claude를 엉뚱한 방향으로 이끌 수 있다. 결과가 이상하면 그 창을 읽지 말라고 답하거나 never-type list에 앱을 넣는다.

- **모델 학습에는 쓰지 않는다**

  Quick Write 요청과 받아쓰기는 설정과 상관없이 모델 학습에 쓰이지 않는다. 안전 검토에 걸린 내용만 예외이고 그때는 개인정보 처리 방침에 적힌 대로 다뤄진다.

  다만 목록에서 지워도 전체 요청이나 정리된 받아쓰기의 기록이 제한된 기간 동안 따로 남는다. 붙여 넣은 내용과 허락한 창 글도 여기에 들어가고 취소한 요청도 보관될 수 있다.

- **플랫폼 한계**

  Linux Wayland는 지원되지 않으니 X11 세션에서 쓴다. macOS는 14 이상이 필요하다. 관리 기기에서는 관리자가 켜기 전까지 Quick Write가 꺼져 있다.

  받아쓰기 60개 언어와 음성 모드 50개 언어 가운데 영어 밖의 언어는 베타라서 인식이 흔들릴 수 있다. 중요한 문장은 미리보기를 확인하고 넣는다.

## Q&A

본문에서 다루지 않은 예외 상황과 트러블슈팅만 모았다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">키를 누르고 말했는데 아무 일도 일어나지 않는다</span></summary>
    <div class="qa-a"><p>다른 키를 함께 누르지 말고 평소보다 조금 더 길게 눌러 본다. 그 뒤 Dictate anywhere이 켜져 있는지, 단축키가 Off로 되어 있지는 않은지, Claude에 마이크 권한이 있는지, 온라인에 연결되어 있는지 차례로 확인한다.</p><p>Settings에 Quick write 항목조차 보이지 않으면 요금제가 지원 범위인지, Claude 데스크톱 앱이 19.28495.0 이상인지, 관리 기기 정책이 막고 있지는 않은지 본다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Quick Entry와 Quick Write는 무엇이 다르고 언제 어느 쪽을 쓰나</span></summary>
    <div class="qa-a"><p>Quick Entry는 Mac 전용이고 모든 요금제에서 쓸 수 있다. Option 키를 두 번 눌러 어디서든 작은 입력창을 열어 새 채팅을 시작하고, 스크린샷과 앱 창 공유, Caps Lock 받아쓰기를 함께 쓴다. 화면 내용을 맥락으로 붙여 Claude에게 물어볼 때 고른다.</p><p>Quick Write는 채팅을 열지 않고 지금 쓰고 있는 앱의 커서 자리에 글을 넣는다. macOS와 Windows, Linux X11에서 Free부터 Ultra까지 요금제로 열려 있고 Team과 Enterprise에는 없다. 이메일이나 메신저 입력창에 문장을 바로 넣을 때 고른다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">저장된 받아쓰기와 요청은 어디서 보고 지우거나 내보내나</span></summary>
    <div class="qa-a"><p>Settings &gt; Privacy &gt; Your data &gt; Quick write &gt; Manage에서 목록을 보고 항목을 지운다. 목록에는 요청이나 정리된 받아쓰기, 원문, 응답, 날짜, 앱 종류, 결과 종류가 남고 클립보드 내용과 이미지, 창 글은 저장하지 않는다.</p><p>Settings &gt; Privacy의 Export data로 사본을 받는다. 내보내기에는 목록에 있는 요청과 정리된 받아쓰기, 원문, 응답, 날짜, 앱 종류, 결과 종류가 들어간다. 응답한 모델, 클립보드 내용, 창 글, Words to recognize, 계정 지침은 빠진다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">한 컴퓨터의 Claude 계정 두 개가 Quick Write 설정을 같이 쓰는 이유는</span></summary>
    <div class="qa-a"><p>Quick Write 설정과 창 읽기 허용 여부, Words to recognize는 컴퓨터에 저장되고 같은 컴퓨터 사용자 안의 Claude 계정들이 이 설정을 함께 쓴다. 그래서 다른 계정으로 로그인해도 단축키와 입력 금지 앱 목록이 함께 바뀐다.</p><p>계정마다 단축키와 never-type list를 따로 두고 싶다면 컴퓨터 사용자 계정을 나눠 로그인한다.</p></div>
  </details>
</div>
