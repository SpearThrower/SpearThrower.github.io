---
title: "구글 Docs·Sheets에서 Gemini 에이전트와 미니(Minis) 쓰는 법: 권한 설정과 실전 워크플로우"
date: 2026-12-20 18:00:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Google Workspace, Gemini 에이전트, Google Docs, Google Sheets, Minis]
description: "구글 Docs와 Sheets에서 Gemini 에이전트와 미니를 쓰는 법부터 댓글 멘션 권한, 시트 교차 앱 트래커, Workspace Studio 승인·취소 관리까지 정리해보았다."
image:
  path: /assets/img/posts/2026-12-20-google-workspace-gemini-agent-minis-docs-sheets-cover.jpg
  alt: ""
toc: true
lang: ko
translation_key: google-workspace-gemini-agent-minis-docs-sheets
---

구글 Docs와 Sheets에서 Gemini 에이전트(목표를 하나 주면 여러 앱을 오가며 단계별 작업을 처리하는 AI 비서)와 미니(특정 역할이나 프로젝트에 맞춰 만드는 맞춤 에이전트)를 쓰려면, 내 Workspace에 기능이 열렸는지와 문서에 어떤 권한을 줄지만 먼저 정하면 된다. Google은 2026년 12월 9일 Gemini agent와 minis를 Workspace 전반으로 확대해 발표했고, 12월 16일에는 Business 요금제 고객을 위한 관리자 옵트인(관리자가 설정을 직접 켜는 절차)을 열었으며, 12월 18일에는 Google Chat 대화 목록에 에이전트만 따로 모아 보는 Agents 섹션까지 추가했다. 기능이 여러 문서와 앱에 흩어져 있어 복잡해 보이지만, 실제 흐름은 계정 확인, Docs 권한 선택, Sheets 교차 앱 정리, Workspace Studio 승인·취소 관리로 단순하게 이어진다.

| 항목 | 기존 수작업·일반 사이드 패널 | Gemini 에이전트·미니 |
| --- | --- | --- |
| 작업 범위 | 한 화면 안에서만 | 앱 넘나드는 다단계 |
| 맥락 기억 | 대화 닫으면 끝 | 앱 전반에 유지 |
| 문서 협업 | 복사해 붙여넣기 | 권한대로 본문 반영 |
| 시트 정리 | 손으로 복사·정리 | 메일·파일 추출 |
| 승인·통제 | 사람이 전부 확인 | 승인 카드로 확인 |
| 작업 추적 | 창 닫으면 종료 | Studio Tasks 통합 |

## 무엇을 할 수 있나

Gemini 에이전트와 미니는 문서 한 칸을 고쳐 주는 데서 멈추지 않고, Gmail·Drive·Docs·Sheets·Chat·Calendar에 흩어진 맥락을 한 흐름으로 이어 붙인다. 일반 Gemini 사이드 패널이 열린 창 안에서 질문에 답하는 데 머문다면, 에이전트는 내 Workspace 계정과 같은 권한 범위에서 자료를 읽고, 백그라운드 작업(창을 닫아도 뒤에서 계속 도는 일)을 돌리고, 필요한 지점에서 사람의 승인을 받는 방식으로 움직인다. 다만 아무 계정에서나 바로 열리는 기능은 아니다. Gemini Beta로 Enterprise Standard·Plus와 Business Standard·Plus 조직에 순차 배포 중이고, 관리자가 Gemini Beta 접근 권한을 켜야 사용자 화면에 나타난다.

에이전트는 세 종류로 나뉘고, 각각 계정 주체와 데이터 경계가 다르다. 이 차이를 모르면 개인 메일이 팀원에게 새거나 반대로 팀 자료를 못 읽는 일이 생기므로 처음에 한 번 정리해 두는 편이 좋다. 자세한 비교는 [Google Workspace Studio 도움말](https://support.google.com/workspace-studio/answer/18991145?hl=en)에 정리돼 있다.

| 구분 | Gemini agent (기본) | Personal minis | Team minis |
| --- | --- | --- | --- |
| 성격 | 기본 제공 비서 | 개인용 맞춤 에이전트 | 팀 공용 맞춤 에이전트 |
| 계정 주체 | 내 Workspace 계정 | 내 Workspace 계정 | 전용 Workspace 계정·메일 |
| 데이터 접근 | 내 권한과 동일 | 내 권한과 동일 | 명시 공유분만 |
| 외부 커넥터 | 관리자 승인 시 지원 | 관리자 승인 시 지원 | 미지원 |
| Skills | 개인 라이브러리 공유 | 개인 라이브러리 공유 | 독립 라이브러리 |
| 생성 수 | 기본 1개 | — | 최대 8개 |
| 제공 시점 | 기본 제공 | 순차 제공 예정 | 프리뷰 |

- **Gemini agent(기본 에이전트)**는 사용자 개인 Google Workspace 계정으로 동작한다. 내 계정이 접근할 수 있는 Gmail·Drive·Docs·Sheets·Calendar·Chat·Voice 콘텐츠를 앱 전반에서 공유하고 기억하며, Workspace Studio(에이전트 작업과 설정을 모아 관리하는 화면)의 Tasks에서 백그라운드 작업을 한곳에서 관리한다. 에이전트 하나당 최대 10개 작업을 동시에 돌릴 수 있고, 창을 닫아도 작업은 계속된다.
- **Personal minis(개인용 맞춤 에이전트)**는 내 개인 계정의 확장으로 동작한다. 개인 Skills 라이브러리를 공유하고 관리하며, 관리자가 승인한 외부 커넥터(다른 업무 앱과 연결해 주는 통로)를 붙일 수 있다. Jira, Slack, Confluence, OneDrive, Outlook, SharePoint, Microsoft Teams 등이 대표적이다. 내 권한 안에서 편하게 쓰기 좋지만, 그만큼 내가 볼 수 있는 자료는 원칙적으로 에이전트도 볼 수 있다.
- **Team minis(팀 협업용 맞춤 에이전트)**는 고유한 Workspace 계정과 이메일(`mini_name@yourdomain.com`)을 가진다. 개인 정보 보호를 위해 자동 접근 제로(zero automatic access, 처음에는 아무 자료에도 스스로 닿지 못하는 원칙)가 적용돼 개인 메일·드라이브·채팅·Voice 내용에는 접근할 수 없고, 사용자가 명시적으로 공유한 파일·폴더·Chat 스페이스·메일·캘린더 일정만 본다. 외부 커넥터는 지원하지 않고 독립된 Skills 라이브러리를 쓰며, 최대 8개까지 만들 수 있다. 계정을 만든 뒤 Gmail로 이 미니에 메일을 보내기까지는 약 10분이 걸린다. Docs 댓글 멘션, Drive 뷰어 댓글, Chat 1:1 DM과 스페이스, Gmail 메일·참조, Calendar 초대에서 사람처럼 함께 일한다.

여기서 말하는 Skills(스킬)는 에이전트가 반복 작업에 불러 쓰는 지시 묶음이다. 웹 검색, CSV·스프레드시트 분석, Docs·Gmail·Calendar 공유 검색은 기본 스킬로 들어 있고, 양식 채우기나 팀 문체 적용처럼 자주 쓰는 절차는 Workspace Studio의 Skills에서 직접 만들 수 있다. 스킬 지시가 에이전트의 핵심 지시와 충돌하면 그 작업에서는 스킬이 우선한다.

Docs에서 에이전트는 두 가지 방식으로 등장한다. 사이드 패널에서 `Ask Gemini`를 열면 문서 전체 공동 편집이 내 계정 명의로 본문에 바로 반영되고, Chat 스페이스·최근 Gmail·Drive 자료를 함께 읽어 초안을 쓰거나 타임라인을 동기화할 수 있다. 반대로 댓글에서 `@Gemini`나 `@팀미니`를 멘션하면 지정한 문단을 중심으로 지시가 들어가고, 내가 고른 문서 권한에 따라 제안만 하거나 직접 고쳐 쓴다.

Sheets에서는 빈 시트에 예산·프로젝트 트래커·재무 모델을 처음부터 만드는 일부터 복잡한 수식 생성, 데이터 정리, 대규모 데이터 심층 분석, 차트·대시보드 생성까지 맡길 수 있다. 더 실용적인 쪽은 교차 앱(앱 여러 개를 넘나드는) 흐름이다. Gmail 스레드나 Drive 파일에서 담당자·금액·마감일·승인 상태를 추출해 Google Sheets 트래커로 자동 정리하는 식이다. 다만 에이전트가 만든 CSV·코드·이미지 같은 작업 파일은 우선 비공개 폴더에 저장되므로, 팀에 공유하려면 폴더를 옮기는 단계를 따로 거쳐야 한다.

## 구체적인 실행 방법과 순서

실제 순서는 관리자 활성화 확인, Docs 댓글 권한과 협업 방식 정하기, Sheets 교차 앱 트래커 구축, Workspace Studio에서 승인·취소 관리하기로 이어진다. 중간에 가장 자주 막히는 곳은 문서 권한 선택과 백그라운드 작업 취소다. 이 두 가지를 미리 기준으로 잡아 두면 시행착오가 줄어든다. 전체 앱별 동작은 [Use agents across Google Workspace 도움말](https://support.google.com/workspace-studio/answer/18992393?hl=en)을 기준으로 확인했다.

### 내 조직에 문이 열렸는지 확인하기

- 최고 관리자 계정으로 `admin.google.com`에 로그인해 `AI and agents > Settings > Gemini for business` 열기
- 옵트인 항목이 보이면 도메인 준비 완료, `Manage service`가 보이면 활성화 상태로 확인하기
- 기존 고객은 관리자 옵트인, 신규 직접 셀프서비스 고객은 기본 켜짐으로 구분해 확인하기
- 옵트인 뒤 조직 단위(OU)나 그룹으로 접근 범위 조정하기
- `gemini.admin.google.com`에서 커넥터·사용량·지출 한도·승인 정책 확인하기
- 사용자는 Google 앱 메뉴에서 Gemini 에이전트 열어 시작하기
- Google Chat 대화 목록의 새 Agents 섹션과 `Gemini`로 바뀐 이름 확인하기
- 모바일에서 Agents 섹션이 안 보이면 Chat 또는 Gmail 앱 최신 버전으로 업데이트하기

기존 Business Starter·Standard·Plus 고객은 2026년 12월 16일부터 관리자가 한 번 옵트인해야 열린다. 반면 신규 직접 셀프서비스 Business 고객은 12월 11일부터 시작된 순차 배포에 따라 기본 켜짐 상태로 열린다. 이 가운데 Business Starter에는 웹·모바일의 Gemini for business만 포함되고, Gmail·Docs·Drive·Calendar·Chat 1:1 DM·Workspace Studio 안에서 쓰는 같은 에이전트는 Business Standard·Plus에 들어간다. 배포는 2027년 1월까지 이어지고, 옵트인하면 조직 전체에 열리므로 뒤에 OU나 그룹으로 조정한다. 옵트인 항목도 `Manage service`도 보이지 않으면 아직 순차 배포가 닿지 않았거나 대상이 아닌 조직이다. 이 일정과 관리자 설정 절차는 [Google Workspace Updates 공지](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html)에 실려 있다.

커넥터·사용량·지출 한도·관리자 승인 정책은 `gemini.admin.google.com`에서 다루며, 이 페이지는 먼저 옵트인해야 접근할 수 있다. 사용자는 Google 앱 메뉴에서 Gemini 에이전트를 열어 사용을 시작하고, 이미 옵트인한 계정은 이전 대화와 Gems를 위해 기존 Gemini 앱에도 그대로 들어갈 수 있다. Chat 데스크톱·Android·iOS 대화 목록에는 전용 Agents 섹션이 자동으로 생기고 Gemini가 맨 위에 고정된다. 데스크톱에서는 바로가기 아래, 모바일에서는 섹션 탭 맨 위에 나타나며, 새 Gemini 에이전트 권한을 받으면 이름도 `Ask Gemini`에서 `Gemini`로 바뀐다. 이 변경은 [12월 18일 Workspace Updates 공지](https://workspaceupdates.googleblog.com/2026/12/find-and-organize-your-ai-agents-in-new-Agents-section-in-Google-Chat.html)에 정리돼 있다.

### Docs에서 권한 고르고 댓글로 협업하기

- Docs 파일 열고 `Ask Gemini`로 사이드 패널 열기
- 문서 전체 공동 편집은 내 계정 명의로 본문에 바로 반영하기
- 특정 문단은 드래그해 댓글 추가 후 `@Gemini` 또는 `@팀미니` 멘션하기
- 권한 안내가 뜨면 Commenter·Editor·Viewer 중 작업에 맞게 고르기
- 인라인 제안을 하나씩 확인하려면 Commenter, 직접 수정은 Editor, 읽기 전용은 Viewer로 두기
- Chat 스페이스·최근 Gmail·Drive 자료를 참고해 초안 쓰거나 타임라인 동기화하기
- 후속 답글에는 `@[에이전트명]` 다시 멘션하기
- 승인 알림 점은 우측 상단 Gemini 아이콘에서 확인하기
- 취소는 댓글 스레드가 아니라 Workspace Studio Tasks에서 하기

권한 세 단계는 작업 성격에 따라 갈린다. `Commenter`는 인라인 제안 수정(수락·거절 가능)과 댓글 답변만 할 수 있고 직접 수정은 불가능하다. 톤 점검, 계약서 검토, 카피 에디팅, 규정 준수 검토처럼 변경 하나하나를 확인하고 받아들이고 싶을 때 적합하다. `Editor`는 본문·표·새 문서 탭을 직접 수정하고 댓글에도 답한다. 다만 제안 수정은 아직 지원하지 않고 항상 바로 고쳐 쓰므로 새 섹션 초안 작성, 표 생성, 문서 탭 생성·채우기, 문단 통째 재작성에 어울린다. `Viewer`는 수정·제안·댓글 어느 것도 할 수 없어 내용을 바꾸지 않는 읽기 전용 참고 자료로만 쓴다.

사이드 패널에서 문서 전체를 맡기면 문서 공동 편집이 내 계정 명의로 본문에 바로 반영되고, Chat 스페이스·최근 Gmail·Drive 자료를 함께 읽어 최신 결정에 맞춰 타임라인 절을 고치는 식으로 활용할 수 있다. 댓글에서 작업을 시킬 때는 이미 열린 스레드의 후속 답글에도 `@[에이전트명]`을 매번 다시 넣어야 움직인다. 멘션 없이 쓴 답글은 사람에게 남긴 일반 댓글로만 처리된다. 승인이 필요한 작업이면 우측 상단 Gemini 아이콘에 알림 점이 뜬다. 실행 중인 댓글 스레드를 해결(Resolve)하거나 삭제해도 백그라운드 작업은 취소되지 않고, 작업이 끝나면 에이전트가 스레드를 다시 연다. 취소는 반드시 Workspace Studio의 Tasks에서 해야 한다.

### Sheets에서 교차 앱 트래커와 분석 맡기기

- 시트 사이드 패널에서 예산 템플릿·프로젝트 트래커·재무 모델 구축 맡기기
- 기존 시트는 특정 탭과 기간을 정해 수식 생성·데이터 정리·분석·차트 맡기기
- Gmail 스레드나 Drive 파일에서 담당자·금액·마감일·승인 상태 추출해 트래커로 옮기기
- 기간·보낸 사람·라벨·파일 이름 조건 좁혀 누락 줄이기
- 추출 결과는 예시 몇 행 먼저 확인한 뒤 전체 반영하기
- Drive의 비공개 `Agents [Agent name] [Task]` 폴더에서 작업 파일 확인하기
- 팀 공유는 Drive 웹 `Share`의 `Move and share`로 `My Drive Artifacts`로 옮기기
- Studio 산출물은 Drive에 업로드해 달라고 요청하기

빈 시트에 예산·프로젝트 트래커·재무 모델을 처음부터 만드는 일부터 복잡한 수식 생성, 데이터 정리, 대규모 데이터 심층 분석, 차트·대시보드 생성까지 맡길 수 있다. 더 실용적인 쪽은 교차 앱(앱 여러 개를 넘나드는) 흐름이다. Gmail 스레드나 Drive 파일에서 담당자·금액·마감일·승인 상태를 추출해 Google Sheets 트래커로 자동 정리하는 식이다. 스레드가 길수록 조건을 좁혀 주는 편이 누락을 줄이고, 추출 결과가 맞는지 예시 몇 행을 먼저 확인한 뒤 전체를 채우게 하는 것도 안전하다.

에이전트가 CSV·코드·이미지 같은 작업 파일을 만들면 우선 Drive의 비공개 `Agents [Agent name] [Task]` 폴더에 저장된다. 이 폴더는 공유와 검색이 꺼져 있으므로, 팀에 공유하려면 Drive 웹에서 파일의 `Share`를 누르고 `Move and share`로 `My Drive Artifacts`로 옮긴다. Workspace Studio에서 오디오·영상·이미지·코드·CSV를 만들면 에이전트의 임시 가상 환경에 먼저 저장되므로, 직접 열거나 공유하려면 Google Drive에 업로드해 달라고 요청해야 한다.

### Workspace Studio에서 승인·취소·기록 관리하기

- Workspace Studio의 Tasks에서 모든 앱에서 시작한 작업 확인하기
- 작업을 눌러 완료 단계·예정 단계·참고 중인 문서 확인하기
- 진행 중 작업에는 답하거나 새 지시를 보내 방향 조정하기
- 멈추려면 작업 카드 `Cancel` 또는 Chat 1:1 DM의 `Stop` 누르기
- 승인 대기는 Workspace Studio Approvals에서 처리하기
- `Gemini agent settings > Activity`에서 지난 7일 행동 점검하기
- `Memory`에서 구조화된 기억 검토·수정하거나 잊어 달라 요청하기
- Skills 탭에서 기존 스킬을 다시 `Turn on` 해 확인하기
- 반복 작업은 Routines로 예약 실행하기

Workspace Studio의 Tasks 페이지는 Workspace Studio, Gmail AI Inbox, 각 앱 사이드 패널, Chat, Docs·Drive 댓글, 이메일에서 시작한 작업을 한 목록으로 보여 준다. 상태별로 거르고, 작업을 클릭해 완료한 단계·다음 예정 단계·참고 중인 문서와 스프레드시트를 확인할 수 있다. 빠진 정보가 있으면 작업 스레드에서 답하거나 새 지시를 보내 계획을 조정한다. 에이전트당 최대 10개 작업이 동시에 돌고 창을 닫아도 계속된다.

`Gemini agent settings > Activity`에서는 에이전트가 방문한 외부 URL, Gmail·Drive·Docs·Calendar·Chat 검색어, 표를 정리하려고 돌린 계산 스크립트, 승인 대기 중인 초안까지 지난 7일간의 실제 행동을 볼 수 있다. 항목을 누르면 원본 파일이나 자료가 바로 열린다. 스킬은 기본 스킬을 자동으로 쓰고, Workspace Studio의 Skills에서 직접 만든 스킬을 켜고 끈다. 기존 Workspace 제품에서 만든 스킬은 다시 켜야 할 수 있으므로 Skills 탭에서 `Turn on`을 눌러 확인한다. 예약 시각이나 특정 이벤트 때 반복 실행하는 Routines도 만들 수 있고, 기본으로 들어 있는 Core 루틴은 수정할 수는 있어도 끌 수는 없다. 루틴이 시작한 민감한 작업도 사람의 승인을 거쳐야 실행된다.

## 적용 시 주의할 점

가장 먼저 지켜야 할 선은 권한 경계다. Gemini agent와 personal minis는 내 계정 권한 그대로 움직이고, team minis는 자동 접근이 0이라 명시적으로 공유한 자료만 본다. 이 원칙을 잊으면 접근이 안 되는 이유를 찾지 못하거나, 반대로 내가 열어 둔 자료가 에이전트를 통해 멀리까지 흘러갈 수 있다. 데이터 접근 제한의 자세한 기준은 [What controls Gemini's access to Workspace data](https://support.google.com/a/users/answer/17010577?hl=en)에 정리돼 있다.

- **소유자 제한과 위임 메일은 뚫리지 않는다.** Drive 파일 소유자가 다운로드·복사·인쇄를 막아 둔 파일은 나에게 공유돼 있어도 Gemini가 읽지 못한다. 타인에게 위임받은(다른 사람 메일함을 대신 관리하도록 권한을 받은) Gmail함의 메일도 접근할 수 없고 내 받은편지함만 본다. 관리자는 보안 설정으로 Gemini 접근 자체를 막거나, Workspace 데이터 일부·전부에 대한 접근을 제한하거나, 공유한 대화 열람을 막을 수 있다.
- **소스 잠금 때문에 대화 도중 소스를 바꿀 수 없다.** 새 채팅을 시작하면 접근 가능한 암시적 소스(Gmail, Drive, Chat, Google Search)가 기본으로 켜지고 대화가 시작된 뒤에는 끌 수 없다. Google은 추후 암시적 소스 관리 기능을 추가하겠다고 안내하지만, 지금은 소스를 바꾸려면 새 채팅을 열어야 한다. 그래서 작업 성격이 바뀌면 같은 대화를 억지로 잇기보다 새 대화로 끊는 편이 깔끔하다.
- **민감한 실행은 반드시 승인 카드를 거친다.** 메일 발송, 파일 공유, 게스트가 포함된 캘린더 변경, 취소할 수 없는 Gmail 대량 작업, 외부 앱 데이터 수정은 승인 카드(실행 전에 허용 여부를 묻는 카드)에서 `Allow once`, `Allow for this task`, `Allow always`, `Deny` 중 하나를 눌러야 실행된다. 채팅창에 "yes"나 "go ahead"라고 적어도 승인으로 인정되지 않는다. 카드에 표시된 받는 사람, 링크, 변경 내용을 읽고 내가 요청한 일이 맞을 때만 허용한다.
- **Beta라서 Gems와 인용 표시에 제한이 있다.** 웹의 이 Gemini Beta 화면에서는 기존 Gems를 쓸 수 없고, Gems를 실행하면 이전 Gemini 화면으로 돌아간다. PDF와 영상 인용은 전체 파일을 가리킬 뿐 특정 페이지나 타임스탬프로 걸리지도 않는다.
- **팀 미니는 별도 계정이라 한계가 분명하다.** 팀 미니가 쓰는 전용 메일 주소가 활성화되기까지 약 10분이 걸리고, 외부 커넥터는 지원하지 않으며 Skills도 따로 관리한다. 사용자가 자기 설정에서 스마트 기능이나 개인 데이터 처리 토글을 꺼 두더라도, 그 선택이 팀 미니의 공유 작업 공간 처리나 작업을 막거나 제한하지는 않는다. 팀 미니는 먼저 프리뷰(정식 출시 전 시험 제공)로 풀렸고, 개인 미니는 순차 제공 예정이다.
- **취소는 원래 출처에서 하지 않는다.** 댓글 스레드를 해결하거나 삭제하기, AI Inbox 할 일을 Google Tasks에서 완료하기, Chat 메시지를 수정하거나 삭제하기, Chat 기록을 24시간 뒤 사라지게 설정하기는 백그라운드 작업을 취소하지도, Studio와 Gemini에 저장된 작업·요청 기록을 지우지도 않는다. 원치 않는 작업은 Workspace Studio Tasks에서 취소해야 동시 작업 한 칸도 비워진다.
- **도입 전 확인 사항.** Business 요금제에는 에디션별 사용 한도가 포함되고, 서드파티 모델과 선불 종량제 크레딧은 모든 조직에서 기본 꺼짐이라 관리자가 명시적으로 켜야 한다. 출시 시점에는 Google Vault, 데이터 지역, 셀프서비스 Google Takeout이 적용되지 않고 수동 내보내기는 지원팀을 거쳐야 하므로, 슈퍼 관리자는 옵트인 전에 약관과 보존 요구사항을 먼저 확인하는 편이 좋다. 글로벌 확장과 미니 프리뷰의 배경은 [Google 공식 블로그](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)에서 확인할 수 있다.

## Q&A

여기서는 본문에서 다루지 않은 예외와 트러블슈팅만 다룬다. 관리자 설정과 승인 정책이 맞물리는 네 가지 질문이 실전에서 가장 자주 걸린다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">외부 앱 커넥터(Jira·Slack 등)는 누가 준비하고, 언제 승인 카드가 뜨나</span></summary>
    <div class="qa-a"><p>조직 관리자가 먼저 허용한 커넥터만 쓸 수 있다. 커넥터는 Google Workspace Marketplace의 Connectors 카탈로그와 Workspace Studio에 있으며, 관리자가 조직에서 허용할 통합을 미리 승인한다. 그다음 사용자가 Workspace Studio에서 <code>Agents</code>의 Gemini agent를 선택하고 <code>Manage &gt; Connectors</code>로 들어가 허용된 커넥터를 직접 켠다. 이때 Google 계정 비밀번호가 아니라 그 외부 서비스 계정 자격 증명으로 로그인해야 하며, 그 서비스의 개별 계정을 가지고 있어야 한다.</p><p>에이전트는 내 개인 계정이 이미 접근 권한을 가진 외부 레코드가 아니면 보고·검색·수정하지 못한다. 외부 시스템의 데이터를 바꾸거나 지우는 작업은 기본적으로 작업이 멈추고 승인 카드가 뜬 뒤 허용해야 진행된다. 다만 team minis는 외부 커넥터를 지원하지 않고, Google Chat에서도 커넥터가 아직 지원되지 않아 커넥터가 필요한 작업은 Workspace Studio에서 해야 한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">에이전트가 읽은 메일·문서·웹에 숨은 지시가 들어 있으면 어떻게 막나</span></summary>
    <div class="qa-a"><p>에이전트가 읽는 내용은 모두 신뢰할 수 없는 데이터라고 가정해야 한다. Gmail, 문서, Chat 메시지, Voice의 문자·통화 메모·음성사서함, 웹페이지에는 에이전트를 엉뚱하게 움직이도록 설계된 숨은 지시(간접 주입, indirect prompt injection)가 숨어 있을 수 있다. 그래서 승인 카드는 내용을 직접 읽고, 내가 요청하지 않은 작업이면 거부한다.</p><p>승인은 카드의 버튼으로만 이뤄지며 대화창에 "yes", "no", "go ahead" 같은 글을 적어도 승인으로 등록되지 않는다. 에이전트가 메일·문서·Chat·Calendar·외부 앱에 끼워 넣은 링크도 누르거나 승인하거나 보내기 전에 직접 확인하는 편이 안전하다. 설계상 막혀 있는 작업도 있다. 금융 거래·결제, 외부 계정 생성, 파일 영구 삭제, 계약 서명이나 약관 동의처럼 법적 결과가 따르는 행동은 에이전트가 수행하지 않도록 되어 있다. 스킬은 Gemini Agent가 악성 내용과 취약점을 검사하지만 일부는 통과할 수 있어 검사가 완전한 보장은 아니다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">팀 미니와 나눈 대화·작업 기록은 어디에 남고, 내 Chat 기록 설정을 따르나</span></summary>
    <div class="qa-a"><p>Chat 대화와 에이전트 작업 기록은 서로 다른 곳에 저장된다. 내가 Chat에 보낸 메시지는 Google Chat에, 에이전트의 작업과 활동은 Workspace Studio, Gemini, Gemini 사이드 패널에 남는다. 한쪽을 바꿔도 다른 쪽은 자동으로 바뀌지 않는다.</p><p>Chat에서 메시지나 스레드를 지워도 Workspace Studio와 Gemini에는 그대로 저장되고, Chat 메시지를 수정해도 백그라운드에서 돌고 있는 작업은 바뀌지 않는다. Chat 기록을 24시간 뒤 사라지게 설정해도 작업 기록은 Workspace Studio와 Gemini에 남는다. Chat에서 시작한 요청은 Workspace Studio에 보이지만, Workspace Studio에서 시작한 대화는 Chat에 나타나지 않는다.</p><p>또한 조직에 Gemini Beta가 꺼지면 사용자는 대화 기록에 접근하지 못하게 되지만, Google Takeout으로 내보내는 길은 남아 있다. 관리자가 승인한 커넥터를 통한 도구 승인 기록은 Workspace Studio의 <code>Approvals</code>에서 읽기 전용으로 확인할 수 있다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">승인 카드에서 Allow always를 누르면 어디까지 자동으로 열리고 언제 풀리나</span></summary>
    <div class="qa-a"><p>저장되는 자동 승인 규칙은 좁게 제한된다. 메일 발송·파일 공유 같은 외부로 나가는 작업은 지정한 수신자나 대상에게만 적용되고, 다른 사람에게 보내려면 다시 승인을 묻는다. 문서·시트·캘린더 일정 수정은 그 특정 파일이나 이벤트 ID에만 적용되지 내 드라이브 전체 파일에 열리지 않는다. 휴지통으로 옮기는 작업은 매번 확인해야 하고 자동 승인으로 설정할 수 없으며, 파일 영구 삭제는 아예 막혀 있다.</p><p>에이전트마다 자동 승인 규칙을 최대 500개까지 저장할 수 있고, 저장된 규칙은 90일 뒤 자동으로 만료된다. 검토와 해지는 <code>Gemini agent settings &gt; Permissions</code>에서 항목 옆 메뉴를 눌러 제거하면 된다. 서드파티 MCP 도구 승인은 Workspace Studio 설정의 <code>Non-Google</code> 탭에서 같은 방식으로 해지한다.</p></div>
  </details>
</div>
