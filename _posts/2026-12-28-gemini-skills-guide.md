---
title: "Gems 종료 이후 Gemini Skills 만들고 조합하기: 슬래시 명령어·자동 적용·Chrome 스킬·파일 업로드 정리"
date: 2026-12-28 18:10:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Gemini, Gemini Skills, Chrome, 생산성, 워크플로우]
image:
  path: /assets/img/posts/2026-12-28-gemini-skills-guide-cover.jpg
  alt: ""
toc: true
description: "Gems 종료 이후 Gemini Skills를 만들고 여러 스킬을 조합해 쓰는 방법과 파일 업로드 제약을 정리해보았다."
---

18세 이상 개인 구글 계정의 Gems가 2026년 12월 17일부로 Gemini 앱에서 완전히 사라졌다. 그 자리를 Gemini Skills가 대신한다.

| 구분 | 기존 Gems | Gemini Skills |
| --- | --- | --- |
| 호출 | 별도 Gem 선택 | `/`·`@` 즉시 호출 |
| 적용 | 고른 것만 | 맥락 보고 자동 |
| 조합 | 한 번에 하나 | 여러 개 동시에 |
| 파일 | Gem마다 첨부 | `SKILL.md` 묶음 |
| Chrome | 지원 없음 | 현재 탭 적용 |

## 무엇을 할 수 있나

스킬은 Gemini에 미리 저장해 두는 맞춤 지침 묶음이다. 예전에 Gem에 넣던 역할 설명과 문체 규칙, 참고 파일을 한데 담아 두고 필요할 때마다 불러 쓴다.

가장 달라진 점은 대화를 옮겨 다니지 않아도 된다는 것이다. 예전에는 Gem을 쓰려면 그 Gem을 골라 새 대화를 열어야 했는데 이제는 지금 쓰던 채팅에서 곧바로 스킬을 부른다.

[Gems에서 스킬로 전환 안내](https://support.google.com/gemini/answer/18560919?hl=en) 문서는 스킬의 장점으로 쉬운 호출과 자동 사용, 조합을 꼽는다.

어떤 채팅이나 작업 스레드에서든 `/`를 눌러 스킬 이름을 고르면 Gemini가 그 스킬을 바로 적용한다. 최신 단축키가 적용된 계정은 `@`를 쓴다.

지금 하려는 일의 맥락에 맞는 스킬은 Gemini가 알아서 꺼내 쓰고, 한 작업에 스킬 여러 개를 동시에 조합할 수도 있다. 스킬 지침 안에서 다른 스킬을 부르도록 적어 두면 더 긴 작업 흐름을 만든다.

쓰는 사람 입장에서는 같은 지시를 매번 길게 붙여 넣던 일이 줄어든다. 공식 문서는 자기만의 문체를 꾸준히 적용하거나 회의 안건을 만들거나 여러 관점으로 아이디어를 낼 때 스킬이 유용하다고 안내한다.

반복되는 보고서 점검 기준처럼 정해진 틀이 있는 일에 먼저 붙이면 효과가 금방 드러난다.

스킬은 Gemini 웹과 모바일 앱, Mac용 앱에서 이미 쓸 수 있다. 18세 이상이고 Google 계정으로 로그인하면 된다.

다만 파일을 올려서 스킬을 만드는 기능은 지금 웹과 Mac용 앱에서만 된다.

Chrome 데스크톱의 Gemini in Chrome에도 스킬이 들어갔다. 2026년 12월 10일 구글은 세 가지 업데이트를 순서대로 풀었다.

스킬에 참고 파일을 붙일 수 있고 대화로 스킬을 만들 수 있으며 지금 보고 있는 페이지와 하려는 일에 맞으면 Gemini가 저장해 둔 스킬을 알아서 적용한다.

[Chrome 업데이트 공식 글](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)은 여러 탭에 띄운 제품을 예산에 맞춰 비교하는 스킬을 예로 든다. 그런 스킬을 저장해 두면 쇼핑하다가 비교를 부탁할 때 Gemini가 그 틀을 직접 꺼낸다.

[여기에 직접 써 본 2줄 메모를 넣어 주세요]

## 구체적인 실행 방법과 순서

스킬은 Gemini 웹의 Skills 화면에서 만들고 Chrome에서는 `chrome://skills`에서 관리한다. 아래 순서대로 조건만 맞추면 새 스킬을 만들고 여러 개를 조합해 쓰는 데 오래 걸리지 않는다.

### 스킬 페이지 열고 새 스킬 만들기

- Skills 페이지 열기: 컴퓨터에서 `gemini.google.com`에 들어가 사이드바의 Customize를 누르고 Skills를 연다. Customize가 안 보이면 More를 먼저 누른다. Mac용 앱도 같은 메뉴를 쓴다.
- 자주 반복되는 일 고르기: 매번 비슷한 결과가 나오는 일부터 스킬로 만든다. 공식 문서는 자기만의 문체 적용과 회의 안건 작성, 여러 관점으로 아이디어 내기를 대표적인 예로 든다.
- 언제 쓸지 설명에 적기: 자동 적용이 맥락을 판단하므로 스킬 설명에 어떤 상황에서 써야 하는지 구체적으로 적는다. 지침이 짧을수록 결과가 흔들리지 않는다.
- 원하는 결과 예시 넣기: 기대하는 출력의 구체적인 예를 지침에 함께 넣는다. 공식 문서가 꼽는 좋은 스킬 작성법은 언제 쓸지 정의하기와 짧게 유지하기, 예시 넣기 세 가지다.
- 추천 템플릿으로 만들기: Skills 화면 위쪽 Recommended에서 쓸 만한 템플릿을 고르고 이름과 설명, 지침을 고친다. 파일이 필요하면 Add를 눌러 기기의 파일이나 Google Drive·Google Photos·Notebooks에서 고르고 Upload를 누른 뒤 Create로 저장한다. 파일을 빼려면 지침 아래 목록에서 Remove를 누른다.
- 빈 템플릿으로 직접 쓰기: Skills 화면 위쪽의 Create에서 Create manually를 고른다. 이름과 설명, 지침을 직접 적고 파일을 붙인 뒤 Create를 누른다.
- 채팅으로 만들기: 채팅창에 만들 스킬의 용도를 적고 스킬을 만들어 달라고 요청한다. Gemini가 스킬을 만들어 Skills 화면에 저장하며 고치는 것도 대화로 한다. 다만 활성화와 비활성화, 삭제는 채팅에서 하지 못하고 Skills 화면에서만 한다.
- 파일이나 폴더로 올려 만들기: Skills 화면의 Create에서 Upload를 고른다. 루트 폴더에 `SKILL.md`가 든 파일을 올리면 된다. 폴더나 `.zip` 파일도 받는다. 폴더를 올리면 개별 파일 추가 단계를 건너뛴다. 이때 `SKILL.md` 안의 스킬 이름은 소문자와 하이픈으로 짓는다.

### 파일 업로드 규칙 맞추기

- 지원 형식 확인하기: 기본 텍스트 편집기로 열어 읽을 수 있는 파일이면 대체로 된다. 공식 문서는 문서 `.docx`·`.pdf`·`.rtf`·`.tex`·`.log`·`.md`·`.rst`·`.txt`·`.markdown`·`.odt`, 표 `.csv`·`.ods`·`.xlsx`, 발표자료 `.odp`·`.pptx`, 이미지 `.jpg`·`.png`·`.svg`·`.gif`·`.heic`·`.ico`·`.jpeg`·`.tif`·`.webp`, 코드 `.py`·`.sh`·`.ipynb`·`.js`, 웹 `.css`·`.html`·`.htm`, 설정과 데이터 `.env`·`.json`·`.toml`·`.xml`·`.yaml`·`.yml`을 지원 형식으로 적는다.
- 미지원 형식 걸러내기: 구형 오피스 파일 `.doc`·`.xls`·`.ppt`와 이미지 `.raw`, 오디오와 비디오 파일, 압축 파일은 올리지 못한다. 코드도 `.cs`·`.kt`·`.kts`·`.php`·`.r`·`.rb`·`.scala`·`.swift`·`.ts`·`.jsx`·`.tsx`·`.sql`은 빠진다.
- 전체 크기 100 MB 안으로 맞추기: 스킬 하나에 올리는 모든 파일의 크기를 합쳐 100 MB를 넘기면 안 된다.
- 숨김 파일 정리하기: `.DS_Store`나 `.pyc` 같은 숨김 바이너리 파일이 폴더에 섞여 있으면 업로드가 실패할 수 있다. 올리기 전에 지운다.
- 파일 바꿀 땐 통째로 다시 올리기: 스킬의 참고 파일을 고치려면 파일 하나만 바꾸는 대신 스킬 전체를 참고 파일과 함께 다시 올린다. 편집 화면에서도 Add files와 Remove, More의 Replace file로 파일을 손볼 수 있다.

### 여러 스킬 조합하고 자동 적용 관리하기

- `/` 또는 `@`로 직접 부르기: 채팅이나 작업 스레드에서 `/`를 입력하고 원하는 스킬을 고른다. 최신 단축키가 적용된 계정은 `@`를 쓴다.
- 자동 적용 켜 두기: Gemini는 활성화된 스킬만 맥락과 의도에 맞을 때 자동으로 쓴다. 꺼 둔 스킬을 부탁하면 Gemini가 먼저 다시 켤지 물어본다.
- 한 작업에 여러 스킬 담기: 한 번의 요청에 스킬을 여러 개 넣으면 Gemini가 복잡한 단계를 나눠 처리한다. 공식 문서는 여행 예약 스킬과 Gmail 작성 스킬을 함께 써서 숙소를 다시 예약하고 확인 메일까지 보내는 예를 든다. 스킬 지침 안에 다른 스킬을 부르도록 적어 두는 방법도 쓸 수 있다.
- 자동 적용 끄고 수동으로 부르기: Customize의 Skills에서 스킬을 열고 More의 Deactivate를 누르면 자동 적용이 꺼진다. 다시 켜려면 같은 자리에서 Activate를 누른다. 꺼 둔 스킬도 `/`로 직접 부르면 된다.
- 삭제는 신중하기: 스킬 삭제는 되돌릴 수 없다. 잠시 안 쓰는 스킬은 삭제보다 Deactivate를 쓴다.

### Chrome에서 페이지와 함께 쓰기

- Gemini in Chrome 상태 확인하기: 지원 지역과 언어에서 순서대로 풀리는 중이라 내게 아직 안 보일 수 있다. 최신 Chrome을 쓴다. 회사나 학교 관리 계정은 관리자가 기능을 켜야 쓸 수 있다.
- 스킬 관리 화면 열기: 주소창에 `chrome://skills`를 입력하거나 Chrome 메뉴의 Extensions and skills에서 Manage skills를 고른다. 내 스킬 목록은 `chrome://skills/yourskills`, 전체 스킬 목록은 `chrome://skills/browse`로 연다.
- 대화로 Chrome 스킬 만들기: Gemini in Chrome에게 반복하려는 작업을 설명하고 스킬을 만들어 달라고 한다. Gemini가 확인 질문을 곁들이며 스킬을 만들고 저장한 뒤 채팅에 보여준다. Chrome 스킬 라이브러리의 완성형 스킬을 고쳐 쓸 수도 있고, 열린 `SKILL.md` 형식으로 스킬을 가져오거나 내려받아 다른 호환 도구와 주고받을 수도 있다. 가져오기는 `chrome://skills/yourskills`에서 Create의 Upload file로 한다.
- 참고 파일 붙이기: 새 스킬은 Gemini 채팅에서 Add attachments로 참고 파일을 붙이고 그 파일을 넣어 스킬을 만들어 달라고 한다. 기존 스킬은 `chrome://skills/yourskills`에서 스킬의 Edit with Gemini를 누르고 파일을 붙여 요청한다. Chrome 스킬에는 아직 스크립트와 코드 파일을 넣지 못한다.
- 페이지에 맞춰 자동 적용 관리하기: 저장한 스킬은 지금 보는 페이지와 하려는 일에 맞을 때 Gemini가 알아서 적용한다. 스킬 하나만 자동 적용에서 빼려면 `chrome://skills`에서 그 스킬을 열고 Activate during relevant chats를 끈다. Chrome 전체에서 스킬 기능을 끄려면 `chrome://skills`의 Manage settings에서 Enable Skills in Chrome을 끈다. 자동 적용을 꺼 둔 스킬은 `/`를 치거나 `+`를 눌러 직접 부른다.
- 저장 전 검사 알아 두기: Chrome에 스킬을 저장하기 전에 VirusTotal이 프롬프트 인젝션과 피싱, 알려진 악성 도메인, 악성 링크가 있는지 자동으로 검사한다.
- 민감한 작업은 확인받기: Gemini in Chrome은 이메일을 보내거나 캘린더 일정을 추가하는 것처럼 민감한 작업을 하기 전에 사용자 확인을 요청한다.

### 기존 Gem 옮기기

- 자동 전환 결과 확인하기: Gems를 없앨 때 구글은 지원되는 파일과 함께 Gem을 스킬로 자동으로 다시 만든다. Skills 화면에서 옮겨진 스킬을 열어 지침과 파일을 확인한다.
- 수동으로 미리 옮기기: 아직 Gems가 남은 계정이면 옮기려는 Gem을 열고 Edit에서 Knowledge 파일을 하나씩 클릭해 Download한다. 기기에 스킬과 같은 이름의 폴더를 소문자와 하이픈으로 만들고 내려받은 파일을 넣는다.
- 빈 스킬에 지침 복사하기: Customize의 Skills에서 Create의 Create manually를 누르고 Gem의 이름, 설명, 지침을 그대로 옮겨 적은 뒤 Create를 누른다. 스킬 이름은 형식에 맞게 자동으로 바뀐다.
- `SKILL.md`를 파일과 함께 올리기: 만든 스킬 옆의 More options에서 Download를 누르면 `SKILL.md`가 든 `.zip` 파일을 받는다. 압축을 풀어 `SKILL.md`를 파일 폴더에 넣은 뒤 Skills 화면에서 같은 스킬의 More options와 Replace skill을 차례로 누르고 그 폴더를 올린다. 폴더 이름은 스킬 이름과 같아야 한다.

## 적용 시 주의할 점

스킬은 파일과 실행 환경에 제한이 많다. 만들기 전에 용량과 형식, 연결 앱, 스크립트라는 네 가지 벽부터 확인한다.

- **100 MB 한도는 전환할 때도 걸린다**

  스킬 하나에 올리는 전체 파일은 100 MB를 넘지 못한다. Gems를 자동으로 스킬로 바꿀 때도 Gem 파일이 100 MB를 넘으면 큰 파일부터 자동으로 빠진다. 개인 계정은 2026년 12월 17일 전에 Gem에서 파일을 내려받아야 했고 지금은 Gemini 앱에서 Gem과 파일에 접근하지 못한다.

  파일을 고칠 때도 스킬 전체와 참고 파일을 함께 다시 올려야 한다.

- **몇몇 형식과 기본 도구는 스킬에서 빠진다**

  자동 전환에서 GitHub 파일과 오디오, 비디오, 구형 MS Office `.doc`·`.xls`·`.ppt`, 압축 파일 `.zip`·`.tar`·`.7z`·`.rar`·`.gz`·`.tgz`는 넘어오지 않는다. 스킬 업로드에서도 `.raw`와 오디오, 비디오, 압축 파일, 코드 `.cs`·`.kt`·`.kts`·`.php`·`.r`·`.rb`·`.scala`·`.swift`·`.ts`·`.jsx`·`.tsx`·`.sql`은 받지 않는다.

  기본 도구도 일부 막혀 있다. 동영상 만들기와 음악 만들기, Canvas, Deep Research, Guided learning은 아직 스킬과 함께 쓰지 못한다. Workspace 앱 같은 연결 앱은 스킬과 함께 쓸 수 있다.

- **활동 기록을 꺼 두면 연결 앱에 못 들어간다**

  Keep Activity를 꺼 둔 상태에서도 스킬 자체는 작동한다. 다만 활동 기록이 있어야 하는 기능은 함께 쓸 수 없어서 Google 캘린더나 Google 드라이브 같은 Workspace 서비스에 스킬이 접근하지 못한다.

  일정이나 드라이브 자료가 필요한 스킬이라면 활동 기록부터 켠다.

- **숨김 파일과 인터넷 스크립트에 막힌다**

  폴더에 `.DS_Store`나 `.pyc` 같은 숨김 바이너리 파일이 있으면 업로드가 실패할 수 있다. 스킬에 넣은 스크립트는 바깥 웹사이트에 요청을 보내거나 작업을 실행하지 못한다.

  인터넷 접속이 필요한 스크립트는 아예 지원하지 않는다.

- **스킬은 예약 실행이 아니다**

  스킬은 일을 어떻게 처리할지 적어 둔 지침과 참고 자료다. 정해진 시각에 저절로 돌리는 기능이 필요하면 task와 schedule을 같이 쓴다. 공식 문서는 task를 무엇을 원하는지, schedule을 언제 할지, skill을 어떻게 할지로 나눠 설명한다.

## Q&A

본문에서 다루지 않은 예외와 경계 상황만 추렸다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">다른 AI 도구에서 쓰던 <code>SKILL.md</code>를 그대로 올려도 되나</span></summary>
    <div class="qa-a"><p>공식 FAQ는 다른 플랫폼에서 만든 스킬을 <code>SKILL.md</code> 파일로 업로드해 가져올 수 있다고 안내한다. 다만 파일 업로드로 스킬을 만드는 기능은 지금 Gemini 웹과 Mac용 앱에서만 된다.</p><p>Chrome에서도 <code>chrome://skills/yourskills</code>의 Create에서 Upload file로 스킬을 가져오거나 내려받을 수 있고 열린 <code>SKILL.md</code> 형식을 그대로 주고받는다.</p><p>업로드한 스킬에 Google Drive 파일이나 노트북을 붙였으면 내려받는 <code>.zip</code>에는 그 파일들이 빠진다. 실시간 연결을 유지하기 위해서다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">공유받은 스킬이 Skills 페이지에서 비활성으로 떠 있다</span></summary>
    <div class="qa-a"><p>공유받은 스킬은 Skills 페이지의 All 아래 비활성 상태로 붙는다. 알림 메일에서 Open을 누르고 상단의 Add skill을 누르면 Shared 표시와 함께 Skills 페이지에 들어간다.</p><p>채팅에서는 <code>@</code>를 눌러 고르고, 활성화하면 맥락에 맞을 때 Gemini가 알아서도 쓴다. 같은 이름의 스킬이 있으면 사본으로 저장하거나 이름을 바꾼다. 사본은 원본이 바뀌어도 자동으로 동기화되지 않는다.</p><p>공유는 지금 Gemini 웹에서만 할 수 있고 소유자와 Editor 권한이 있는 사람만 다시 공유할 수 있다. 노트북을 붙인 스킬은 공유하지 못하고 파일이 든 스킬은 파일 접근 권한도 따로 줘야 한다.</p><p>소유자가 삭제하면 모두에게서 사라지고 내가 삭제하면 나에게서만 없어진다. 잠시 안 쓸 거면 삭제 대신 Deactivate를 쓰면 나에게만 꺼진다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Chrome에서 스킬이 자동으로 안 쓰이거나 예전 스킬이 다른 모양으로 보인다</span></summary>
    <div class="qa-a"><p>Gemini가 그 요청에 스킬이 필요 없다고 판단하면 자동으로 쓰지 않는다. 이때는 입력창에 <code>/</code>를 치거나 <code>+</code>를 눌러 직접 고른다. 응답을 만드는 동안에는 어떤 스킬을 썼는지 이름 라벨이 뜬다.</p><p>업데이트 전에 저장한 스킬은 새 형식으로 자동으로 바뀌고 각 스킬에 언제 쓸지 알려 주는 설명이 붙는다. 지침 내용은 그대로 남는다. 처음 쓸 때 한 번만 안내가 뜬다.</p><p>이 업데이트와 스킬 기능은 순서대로 풀리는 중이라 아직 안 보일 수 있다. 회사나 학교 관리 계정은 관리자가 켜야 쓸 수 있다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">회사·학교 Workspace 계정과 18세 미만 계정의 Gems는 언제 없어지나</span></summary>
    <div class="qa-a"><p>Workspace 비즈니스·엔터프라이즈·비영리 계정은 2027년 3월에 전환하고 Workspace 교육 계정은 2027년 6월에 전환한다. 18세 미만 개인 계정은 추후 전환하며 일정은 나중에 따로 안내한다고 공식 문서가 밝힌다.</p><p>스킬은 지금 18세 이상 개인 계정에서 열려 있고 회사·학교 계정에는 곧 확대할 예정이다. 미니앱 실험 Opal과 Gems by Google Labs도 2026년 11월 전환과 같은 시기에 함께 종료됐다.</p></div>
  </details>
</div>
