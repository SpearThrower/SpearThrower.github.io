---
title: "Notion Agent 루틴 예약 실행법: 개인 루틴 설정과 커스텀 에이전트 차이 정리"
date: 2026-12-27 18:05:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Notion, Notion Agent, 루틴, Custom Agents, 자동화]
image:
  path: /assets/img/posts/2026-12-27-notion-agent-routines-cover.jpg
  alt: ""
toc: true
description: "Notion Agent 루틴을 예약 실행하는 방법과 개인 루틴·커스텀 에이전트의 차이, 요금제와 권한 주의점을 공식 문서 기준으로 정리해보았다."
lang: ko
translation_key: notion-agent-routines
---

노션에서 반복 업무를 자동으로 돌리려면 먼저 개인용 루틴과 팀용 커스텀 에이전트 중 어느 쪽이 내 상황에 맞는지 가려야 한다. 노션 문서는 이 둘을 각각 Routine과 Custom Agent로 부른다.

루틴은 내 노션 에이전트가 정한 시간에 혼자 일하는 가장 단순한 자동화이고 커스텀 에이전트는 별도 권한과 이벤트 반응을 갖춘 팀 단위 자동화 기능이다.

| 구분 | 채팅 직접 호출 | 개인 루틴 | 커스텀 에이전트 |
| --- | --- | --- | --- |
| 시작 | 내가 질문 | 정한 시간 | 일정과 이벤트 |
| 권한 | 내 권한 그대로 | 내 권한 그대로 | 자체 권한 |
| 공유 | 나만 보기 | 공유 불가 | 팀 전체 |
| 모델 | 채팅에서 선택 | Auto로 고정 | 직접 고르기 |
| 반응 | 내가 말할 때 | 정한 시각 | 조건이 맞을 때 |
| 어울리는 일 | 단발성 질문 | 개인 반복 | 팀 반복 |

## 무엇을 할 수 있나

[루틴](https://www.notion.com/help/set-a-routine-for-notion-agent)은 노션 에이전트가 정해진 요일과 시각에 알아서 일하도록 미리 예약해 두는 기능이다. 노션 에이전트는 노션 안에서 대화로 일을 시키는 AI 비서다.

평소에는 내가 말을 걸어야 움직이던 에이전트가 정해진 시간에 같은 일을 다시 한다.

매일 아침 전날 밤 사이에 바뀐 회의록을 요약하게 하거나 월요일 아침마다 할 일 데이터베이스를 정리하게 할 수 있다. 공식 문서는 매일 요약과 주간 정리처럼 규칙적으로 반복되는 일을 루틴에 어울리는 예로 든다.

만들려고 메뉴를 뒤질 필요는 없다. 노션 에이전트와 채팅하면서 "리마인드해 줘"처럼 말을 걸고 할 일과 주기를 설명하면 에이전트가 루틴을 그 자리에서 만들어 준다.

만든 루틴은 Library에서 모두 볼 수 있고 지시문과 시간표도 거기서 고친다. 모바일에서도 루틴을 만들고 돌릴 수 있다.

다만 루틴에는 분명한 제약이 있다. 루틴은 한 사람에게만 속해서 팀원과 나눠 쓸 수 없고 지금은 시간 기반 일정만 지원하므로 페이지가 추가되는 순간처럼 특정 사건에 반응해 실행하는 일은 할 수 없다.

그래서 팀 단위 자동화에는 [커스텀 에이전트](https://www.notion.com/help/custom-agents)를 쓴다. 커스텀 에이전트는 사이드바의 Agents에서 따로 만들며 반복 일정과 이벤트 트리거를 함께 쓸 수 있다.

이벤트 트리거는 댓글이 달리거나 메시지가 오는 것처럼 정해 둔 일이 생기면 실행을 시작하게 하는 조건이다.

슬랙 채널에 버그 제보가 올라오면 담당자에게 넘기고 주간 보고서를 금요일마다 만들어 주는 식이다. 노션 댓글이 달리거나 데이터베이스에 새 행이 들어오거나 회의록이 끝나는 순간에도 반응한다.

혼자 쓰는 요약과 정리라면 루틴으로 충분하다. 여러 사람이 같은 결과를 봐야 하거나 이벤트에 바로 반응해야 한다면 커스텀 에이전트를 고른다.

## 구체적인 실행 방법과 순서

설정 방법은 두 가지로 나뉜다. 개인 루틴은 채팅에서 말로 만들고 커스텀 에이전트는 Settings에서 접근 범위와 트리거를 확인한 뒤 게시해야 돌기 시작한다.

### 개인 루틴 만들고 Library에서 고치기

- 반복할 일 고르기: 매일이나 매주 같은 방식으로 되풀이되고 결과가 맞는지 바로 알 수 있는 일부터 고른다. 공식 문서는 매일 요약과 주간 정리처럼 정해진 주기의 작업을 권한다.
- 요금제 확인하기: 루틴은 Business와 Enterprise 요금제에서 쓸 수 있다. 결제 화면에서 내 요금제부터 확인한다.
- 채팅으로 요청하기: 노션 에이전트에게 "리마인드해 줘"처럼 말을 걸고 무엇을 언제 해야 하는지 적는다. 지금은 시간 기반 일정만 지원하니 요일과 시각을 분명히 적는다.
- 결과 형식과 자리 정하기: 어떤 형태로 정리할지, 결과를 어느 페이지나 데이터베이스에 남길지, 누가 볼지까지 함께 부탁한다.
- Library에서 다듬기: 만든 루틴은 Library에 모여 있고 지시문과 시간표를 언제든 열어 고친다.
- 크레딧 채워 두기: 루틴은 노션 AI 작업에 쓰는 사용량인 소유자의 Select 크레딧을 쓴다. 크레딧이 떨어지면 루틴이 멈추고 작업을 공유하는 채팅에 안내가 올라온다.
- 모바일에서도 돌리기: 루틴은 휴대폰에서도 만들고 실행할 수 있다.

### 커스텀 에이전트 만들고 일정과 트리거 걸기

- Agents에서 새로 만들기: 사이드바의 Agents에서 +를 누른다. AI 채팅으로 초안 만들기, 템플릿 고르기, 빈 에이전트에서 시작하기 중 하나를 고른다.
- 지시문 쓰기: 원하는 결과를 먼저 적고 실제 예시를 붙인다. 결과를 어디에 보낼지, 하지 말아야 할 일, 새 소식이 없을 때 어떻게 할지까지 적어 두면 결과가 달라지지 않는다.
- Tools and access에서 범위 정하기: 에이전트가 읽을 노션 페이지와 데이터베이스, 슬랙 채널, 캘린더, 메일, 그리고 외부 도구를 노션 AI에 연결하는 규격인 MCP를 직접 고른다. 지시문에 페이지 링크를 걸어 두는 것만으로는 접근 권한이 생기지 않는다.
- 웹 접근 정하기: 바깥 정보가 필요한 작업이면 Web access를 켜고 회사 문서만 다룬다면 꺼 둔다.
- 반복 일정 걸기: Settings의 Triggers에서 Recurring을 더해 매일·매주·매월·매년과 시각, 시간대를 고른다. 다음 실행 시각을 확인한 뒤 저장한다.
- 이벤트 트리거 추가하기: 댓글 추가, 데이터베이스 행 추가·삭제·속성 변경, 노션의 자동 회의록 기능인 노테이커의 회의 종료, 슬랙 메시지·이모지 반응·멘션을 고른다. 필터로 특정 상태값이나 키워드만 받게 좁힌다.
- 다른 에이전트에 일 넘기기: Tools and access에 일을 맡길 커스텀 에이전트를 더하고 Instructions에 어떤 일을 넘길지 적는다.
- 모델 고르고 게시하기: Settings의 Model에서 Auto를 두거나 작업에 맞는 모델을 고른 뒤 Publish로 게시한다. 관리자가 막아 둔 모델은 Restricted models 항목으로 보이고 고를 수 없다.
- Run으로 먼저 시험하기: 트리거를 켜기 전에 Run을 눌러 결과를 본다. 결과가 괜찮을 때 일정과 트리거를 켠다.
- Activity로 확인하기: 시계 아이콘의 Activity에서 무엇이 실행을 시작했고 어디서 실패했는지 본다. 잘못된 결과는 지시문을 더 구체적으로 쓰고 빠진 데이터는 Tools and access에 페이지와 데이터베이스를 더한다.

### 슬랙과 묶어 쓰기

- 슬랙 워크스페이스 먼저 연결: 슬랙 관리자가 Slack AI 커넥터로 슬랙 워크스페이스를 노션과 먼저 연결해야 한다. 비공개 채널을 보려면 내 슬랙 계정도 따로 인증한다.
- 같은 이메일로 승인: 노션 계정과 같은 이메일을 쓰는 슬랙 계정으로 요청 권한을 승인하고 에이전트가 사용할 채널을 고른다.
- 멘션 트리거의 조건: 슬랙에서 에이전트를 이름으로 부르려면 슬랙 워크스페이스 관리자가 구성원의 사용자 그룹 생성을 먼저 허용해야 한다.
- 타이핑 표시 끄기: 슬랙 트리거의 More settings에서 Show typing indicator in Slack을 끈다.

### 다 만든 뒤에는 운영하며 고치기

운영 규칙은 [공식 모범 사례 문서](https://www.notion.com/help/best-practices-for-creating-and-optimizing-a-custom-agent)를 기준으로 삼는다.

- 버전 기록으로 되돌리기: Version history에서 누가 언제 무엇을 바꿨는지 보고 이전 버전으로 되돌린다.
- 메모리 켜기: Settings의 Advanced에서 Memories를 켜면 대화에서 배운 맥락을 다음 작업에 이어 간다. 꺼도 저장된 내용은 남는다.
- 자주 멈추는 실행 줄이기: 처음에는 주간 일정과 채널 하나부터 시작하고 결과가 안정되면 주기를 늘린다. 같은 페이지를 자꾸 다시 읽거나 같은 동작을 반복하면 지시문을 다시 써야 한다는 뜻이다.

## 적용 시 주의할 점

루틴과 커스텀 에이전트는 요금제, 권한, 크레딧이라는 세 가지 조건에서 막히기 쉽다. 맡기기 전에 아래 항목부터 확인한다.

- **크레딧이 끊기면 루틴은 멈춘다**

  루틴은 소유자의 Select 크레딧을 쓰고 모델도 항상 Auto만 써서 채팅에서 고른 모델은 적용하지 않는다. 크레딧이 떨어지면 루틴이 멈추고 작업을 공유하는 채팅에 안내가 올라온다.

  소유자에게 크레딧이 다시 채워지면 루틴이 스스로 돌기 시작한다. 따로 재개 버튼을 찾을 필요가 없다.

  커스텀 에이전트는 기본적으로 소유자의 Select 크레딧을 쓰고 워크스페이스 크레딧을 허용하면 그쪽에서도 쓴다. Credits 탭에서 크레딧을 쓸 곳을 바꾸고 꼭 돌아야 하는 에이전트는 한도를 Unlimited로 두어 멈추지 않게 한다.

- **루틴은 개인 전용이고 팀 업무에는 커스텀 에이전트를 쓴다**

  루틴은 한 사람에게 속하고 팀원과 공유할 수 없으니 팀 전체가 같은 주기로 돌려야 하면 커스텀 에이전트를 만든다.

  커스텀 에이전트는 노션 에이전트와 달리 만든 사람이나 부른 사람의 권한을 물려받지 않는다. 그래서 내가 직접 못 보는 페이지나 데이터베이스 행도 에이전트가 보고 있으면 답변에 담아 줄 수 있다.

  재무팀이 만든 BudgetBot 예시가 대표적이다. 예산 문서가 비공개여도 BudgetBot에 접근 권한을 준 부서장은 그 문서 내용을 물어볼 수 있다.

- **권한 상속이 없다는 뜻을 정확히 알기**

  권한 상속은 다른 사람의 권한을 그대로 물려받는 것이다.

  커스텀 에이전트는 [자기 권한](https://www.notion.com/help/custom-agents-sharing-and-permissions)으로만 움직여서 접근 권한을 주지 않은 페이지를 읽지 못한다. 지시문에 페이지를 링크해도 Tools and access에 올리지 않으면 접근 권한이 생기지 않는다.

  새 에이전트는 워크스페이스 전체 접근 권한 없이 시작하고 전체 공개는 Can view까지만 줄 수 있다. 게스트와 제한된 멤버는 커스텀 에이전트를 만들거나 질문하지 못한다.

  페이지나 데이터베이스 소유자는 Share 메뉴에서 에이전트를 빼는 것으로 언제든 접근을 끊는다. 에이전트 관리자가 Tools and access에서 접근 대상을 빼도 접근이 곧바로 끊긴다.

- **권한 등급 세 가지를 구분하기**

  Can view and interact는 에이전트를 실행하고 설정과 지시문을 읽기 전용으로 본다. Can edit는 지시문과 설정을 고치고 모든 사용자의 대화를 읽으며 페이지와 데이터베이스를 더하거나 뺀다.

  Full access는 공유와 삭제까지 한다. 에이전트를 넓게 공유하기 전에 Tools and access에 무엇이 들어 있는지 먼저 확인한다.

- **요금제와 플랫폼 제한**

  루틴과 커스텀 에이전트는 둘 다 Business와 Enterprise 요금제에서 쓸 수 있다. 커스텀 에이전트는 데스크톱이나 웹에서만 만들고 편집하며 루틴은 모바일에서도 만들고 실행한다.

  루틴은 아직 시간 기반 일정만 지원한다. 이벤트에 반응하는 자동화가 필요하면 커스텀 에이전트의 트리거를 쓴다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">에이전트를 공유했더니 내가 못 보는 비공개 페이지 내용을 답으로 꺼냈다</span></summary>
    <div class="qa-a"><p>커스텀 에이전트는 부른 사람이 아니라 자기 권한으로 답한다. 그래서 에이전트가 볼 수 있는 비공개 페이지나 데이터베이스 행은 사용자도 에이전트를 통해 볼 수 있다.</p><p>페이지나 데이터베이스 소유자는 Share 메뉴에서 그 에이전트를 빼는 것으로 즉시 접근을 끊는다. 에이전트 관리자는 Tools and access에서 접근 대상을 빼거나 그 사람의 에이전트 접근을 거둔다.</p><p>사람을 비공개 페이지에서 빼도 그 사람이 에이전트를 계속 쓸 수 있으면 에이전트를 통해 정보를 얻는다. 완전히 막으려면 접근 대상이나 에이전트 접근을 끊고 Enterprise 관리자는 <a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">Agent Directory</a>에서 권한을 고친다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">복제한 커스텀 에이전트에서 슬랙 연결과 실행 기록이 사라진 이유는</span></summary>
    <div class="qa-a"><p>Duplicate는 내 권한 기준으로 지시문과 내가 볼 수 있는 페이지·데이터베이스·트리거만 가져간다. 내 접근 권한이 없는 페이지 링크는 no-access 표시로 남고 접근 대상에 더하지 않는다.</p><p>슬랙 같은 연결 도구와 Worker 설정, 실행 기록, 크레딧 한도는 사본에 따라오지 않는다. 모델은 원본과 같은 것을 쓰므로 크레딧을 많이 쓰는 모델이면 사본도 같은 방식으로 크레딧을 쓴다.</p><p>슬랙은 사본에서 다시 인증하고 트리거가 옮겨졌는지 확인한다. 사본은 비공개로 시작하므로 공유는 준비가 끝난 뒤에 한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">에이전트를 만든 사람이 워크스페이스를 떠나면 자동 실행은 어떻게 되나</span></summary>
    <div class="qa-a"><p>Enterprise 관리자는 Settings &gt; Members의 Recently Left 탭에서 떠난 사용자의 비공개 에이전트를 찾아 새 소유자에게 넘긴다. 소유자 없이 7일이 지나면 에이전트가 멈춘다.</p><p>Enterprise 관리자는 <a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">소유권 이전과 권한 관리</a> 문서에 적힌 대로 권한 변경과 삭제까지 할 수 있고 Public API로도 소유자를 넘긴다. Business 관리자는 소유자가 없는 비공개 에이전트의 크레딧 사용량을 보고 한도를 정하거나 일시정지한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">루틴이 Select 크레딧 부족으로 멈췄는데 다시 켜는 버튼이 보이지 않는다</span></summary>
    <div class="qa-a"><p>루틴은 소유자에게 Select 크레딧이 다시 채워지면 스스로 돌기 시작한다. 멈추면 작업을 공유하는 채팅에 안내가 올라오니 그 채팅에서 상태를 확인한다.</p><p>루틴은 모델을 항상 Auto로 쓰기 때문에 채팅에서 다른 모델을 골라 두어도 소용없다. 크레딧을 아끼려면 <a href="https://www.notion.com/help/set-a-routine-for-notion-agent">Library</a>에서 주기를 늘리거나 필요 없어진 루틴을 정리한다.</p></div>
  </details>
</div>
