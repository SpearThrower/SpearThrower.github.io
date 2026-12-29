---
title: "엑셀에서 Python과 Copilot 쓰는 법: 지원 기기 한계와 =PY·xl() 수식 워크플로우"
date: 2026-12-18 18:00:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Excel, Python, Copilot, 데이터분석, Microsoft365]
description: "엑셀에서 =PY 수식과 Copilot 고급 분석으로 파이썬 분석을 돌리고, Power Query로 외부 데이터를 넘기는 순서와 기기별 한계를 정리해보았다."
image:
  path: /assets/img/posts/2026-12-18-python-in-excel-copilot-cover.jpg
  alt: "스프레드시트 격자와 막대 차트, 점선 컨테이너 안의 클라우드가 연결된 모습을 그린 에디토리얼 일러스트"
toc: true
lang: ko
translation_key: python-in-excel-copilot
---

엑셀에서 파이썬 분석을 돌리려면 PC에 파이썬을 설치할 필요가 없다. 셀에 `=PY`를 입력하거나 Copilot 채팅창에 질문을 던지면 계산은 마이크로소프트 클라우드의 격리된 컨테이너에서 돌아가고, 결과만 시트로 입력된다. 다만 이 구조 때문에 인터넷 연결이 끊기면 수식이 멈추고, 아이폰·아이패드·안드로이드용 엑셀에서는 파이썬 수식이 오류를 낼 수 있다. 이 글에서는 공식 문서에 적힌 지원 범위와 한계부터 짚고, 실제로 따라 할 실행 순서를 정리해 보았다.

| 구분 | 기존 엑셀 수작업 | Copilot·Python 인 엑셀 |
| --- | --- | --- |
| 반복 집계 | 함수 복사·붙여넣기 | `=PY` 한 셀 |
| 복잡한 통계 | 애드인·수동 계산 | 내장 분석 라이브러리 |
| 차트 제작 | 서식 하나씩 조정 | 코드로 재현 |
| 데이터 탐색 | 직접 필터링 | 자연어 질문 |
| 외부 데이터 | 직접 가져오기 | Power Query 연동 |
| 모바일 작업 | 그대로 가능 | 편집 불가 |

## 무엇을 할 수 있나

엑셀 시트 안에서 파이썬의 데이터 분석 도구를 그대로 쓸 수 있고, 코드를 몰라도 Copilot에게 질문해 같은 파이썬 분석을 시킬 수 있다. 무거운 통계와 반복적인 데이터 정리를 별도 프로그램 없이 통합 문서(엑셀 파일 하나) 안에서 끝내는 것이 핵심이다.

파이썬 인 엑셀에는 라이브러리가 기본으로 들어 있다. 이름만 대면 pandas(표 형태 데이터를 다루는 도구), NumPy(숫자 배열 계산), Matplotlib·seaborn(그래프), statsmodels(통계 모델) 다섯 가지가 처음부터 로딩된다. 여기에 scikit-learn(머신러닝), SciPy(과학 계산), beautifulsoup4(웹 문서 파싱), wordcloud 같은 라이브러리를 필요할 때 불러와 쓸 수 있다. 그러니 "여러 시트를 합쳐 지역별 중앙값을 내고", "매출 추이에서 이상치를 찾고", "고객을 비슷한 소비 성향끼리 묶어 주는" 등의 작업까지 셀 하나에서 처리할 수 있다.

결과는 두 가지 형태로 돌려받는다. 하나는 엑셀 값이고, 다른 하나는 파이썬 객체(계산 결과를 파이썬 형태로 그대로 쥐고 있는 값으로, 셀에 카드 아이콘이 붙는다)다. 표 형태 결과를 담는 DataFrame(판다스의 표 데이터 객체)을 파이썬 객체로 남겨 두면 다음 파이썬 계산에서 그대로 이어 쓰기 편하다. 반대로 결과를 일반 숫자·문자열로 시트에 펼쳐 놓으면 엑셀의 조건부 서식이나 함수, 차트를 그 위에 바로 얹을 수 있다. Matplotlib으로 그린 그래프는 이미지로 돌아와 시트에 그림처럼 붙는다. 물론 계산이 내 PC가 아니라 클라우드에서 돌아가는 만큼, 오프라인 상태에서는 아무것도 움직이지 않는다.

## 구체적인 실행 방법과 순서

생각보다 과정은 짧다. 지원되는 마이크로소프트 365 구독과 최신 엑셀을 갖추고, 시트에 데이터를 올린 뒤 `=PY` 셀이나 Copilot으로 분석을 돌리면 된다. 다만 외부 파일은 반드시 Power Query(엑셀에 들어 있는 데이터 가져오기·변환 도구)를 거쳐야 하므로 그 통로를 처음부터 열어 두는 편이 좋다.

### 준비하기: 구독·업데이트·인터넷 연결 확인

가장 먼저 막히는 곳이 여기다. 파이썬 인 엑셀은 유료 마이크로소프트 365 구독(소비자·상업·교육용)에서만 돌고, 무료 소비자 계정이나 한 번 사서 계속 쓰는 영구(단품) 라이선스, 기기 단위로 붙는 디바이스 기반 라이선스, 여러 사용자가 같은 컴퓨터를 나눠 쓰는 공유 컴퓨터 활성화(SCA) 환경은 지원하지 않는다. 여기에 해당한다면 기능 자체가 열리지 않는다.

1. 내 구독이 지원 대상인지 확인하기 (기업·비즈니스는 Windows Current Channel 2408 이상, Mac 16.96 이상과 웹용 엑셀에서 지원되고, 가족·개인 구독은 웹과 Windows Current Channel 2405 이상에서 미리보기로 제공된다)
2. 엑셀 업데이트 채널을 Current Channel로 맞추고 최신 빌드로 업데이트하기
3. 인터넷에 연결된 상태인지 확인하기 (계산이 마이크로소프트 클라우드에서 돌기 때문에 연결이 없으면 수식이 실행되지 않는다)
4. 마이크로소프트 365 연결된 환경(클라우드 계산처럼 인터넷으로 마이크로소프트 서버와 주고받는 기능)이 켜져 있는지 확인하기
5. 새 빈 통합 문서에서 `수식` 탭을 열고 `Python 삽입`을 누르거나, 셀에 `=PY`를 입력한 뒤 자동완성 목록에서 `PY`를 고르기

`=PY`를 입력한 뒤 아래 방향키와 Tab으로 자동완성 항목을 고르거나 여는 괄호를 붙여 `=PY(`까지 치면 셀이 파이썬 편집기로 바뀐다. 그 상태에서 셀에 파이썬 코드를 바로 쓰면 된다. 이때 셀에는 PY 아이콘이 붙고, 수식 입력줄에도 같은 아이콘이 표시된다.

### 셀 범위 참조하고 반환 형태 고르기

파이썬 코드 안에서 엑셀 데이터를 부르는 통로는 `xl()` 함수 하나다. 범위, 이름, 표, 이미지, Power Query 연결을 모두 참조할 수 있고, 첫 행이 머리글인지 알려 주는 `headers` 인자를 선택으로 붙일 수 있다. 예를 들어 `xl("A1:Z10", headers=True)`라고 쓰면 A1:Z1을 머리글로 보고 나머지 열을 표 데이터로 가져온다. 표라면 `xl("MyTable[#All]", headers=True)`처럼 표 이름과 전체 범위 지정자를 함께 쓰는 방식이 안전하다.

1. 파이썬 셀을 편집 모드로 두고 참조할 셀이나 범위를 마우스로 선택하기 (선택한 범위의 주소가 셀에 자동으로 채워진다)
2. 필요하면 `F2` 키로 편집 모드와 입력 모드를 오가며 주소를 직접 손보기
3. 수식 입력줄의 파이썬 출력 메뉴나 셀 오른쪽 클릭 메뉴의 `Python 출력`에서 반환 타입 고르기 (0이면 엑셀 값, 1이면 파이썬 객체)
4. DataFrame 결과를 시트에 펼치려면 셀 옆의 `데이터 삽입` 아이콘을 눌러 `arrayPreview` 같은 값을 고르기
5. 코드가 길어지면 수식 입력줄을 펼치거나(Ctrl+Shift+U) `Python in Excel 코드 편집기`로 색상 강조와 자동완성을 켜기

파이썬 객체로 돌려받은 결과는 카드 아이콘을 눌러 미리보기를 열 수 있어서, 큰 표를 다룰 때 어떤 모양인지 확인하기 좋다. 반면 엑셀 값으로 돌려받으면 결과가 셀에 그대로 펼쳐지므로 조건부 서식이나 일반 엑셀 함수를 곧바로 적용할 수 있다. 다만 이때 값이 여러 셀로 넘쳐 흐르다가 아래 칸에 이미 내용이 있으면 `#SPILL!` 오류가 나니, 결과를 펼칠 자리는 비워 두는 편이 좋다.

### 외부 데이터는 Power Query로 먼저 들여오기

파이썬 코드에서 `pandas.read_csv()`나 `pandas.read_excel()`을 쓰고 싶어도 이 컨테이너에서는 실행되지 않는다. 컨테이너가 네트워크와 외부 API 호출, 로컬 파일 접근을 완전히 차단하고 있어서, 그런 함수를 부르면 곧바로 `#PYTHON!` 오류가 뜬다. 외부 데이터는 엑셀의 `데이터` 탭에 있는 가져오기 및 변환(Power Query)으로 먼저 연결해 두고, 파이썬에서는 그 연결 이름을 `xl()`로 부르는 방식이 정석이다.

1. `데이터` 탭에서 `데이터 가져오기`를 눌러 CSV·데이터베이스·웹 서비스 등 원본을 고르기
2. 미리보기 창에서 표를 고르고 `로드` 옆 화살표를 눌러 `Load To...`로 들어가 `연결만 만들기`를 선택하기 (시트에 표를 펼치지 않아도 파이썬에서 쓸 수 있다)
3. `쿼리 및 연결` 창에 생긴 쿼리 이름을 확인하기
4. 파이썬 셀에 `xl("쿼리이름")`을 입력해 DataFrame으로 받아 오기
5. `데이터 삽입` 아이콘에서 `arrayPreview`를 눌러 가공한 결과를 시트로 펼치기

여기서 한 가지 걸리는 점이 있다. 외부 데이터를 Power Query로 가져와 파이썬에 넘기는 이 경로는 웹용 엑셀에서는 지원되지 않는다. 웹에서 작업 중이라면 데스크톱 엑셀에서 쿼리를 만들어 두거나, 이미 시트에 올라와 있는 표를 `xl()`로 참조하는 쪽으로 방향을 틀어야 한다.

### Copilot으로 질문해서 파이썬 분석 돌리기

Copilot 인 엑셀은 질문을 해석할 때도 파이썬 기반 분석을 쓴다. 통합 문서 안에서 표처럼 생긴 데이터를 찾아 계산하고, 직접 답과 함께 필요하면 코드 블록까지 보여 준다. 다만 구조화되지 않은 데이터는 지원하지 않는다.

1. 엑셀에서 Copilot 아이콘을 눌러 채팅 창 열기
2. 질문할 데이터가 있는 표를 고르거나 범위 안에 커서를 두기
3. 채팅 창에 자연어로 질문을 입력하고 답변 확인하기 (답과 함께 코드 블록을 펼쳐 어떤 계산을 했는지 보고, 필요하면 코드 요약을 요청해 논리를 검증할 수 있다)
4. 답변 아래의 후속 질문으로 이어 가기
5. 결과가 마음에 안 들면 답변 아래 후속 제안 `Get deeper results using advanced analysis mode`를 누르거나 채팅에 `Enter advanced analysis mode`를 입력하기
6. 새 시트에 만들어진 파이썬 셀을 직접 고치고 필요할 때 새로고침하기 (끝내려면 `Stop advanced analysis` 선택)

일반 채팅 답변에서 나오는 표나 차트는 시트에 정적으로 끼워 넣는 것이라 나중에 자동으로 새로고침되지 않는다. 반면 고급 분석 모드는 새 시트에 편집 가능한 파이썬 셀을 만들어 주기 때문에, 원본 데이터가 바뀌어도 같은 코드를 다시 돌려 최신 결과를 얻을 수 있다. 여기서 꼭 기억할 조건이 하나 있는데, Copilot의 편집 기능은 계산 옵션이 `자동`으로 설정돼 있을 때만 동작한다.

## 적용 시 주의할 점

가장 먼저 부딪히는 벽은 기기와 환경이고, 그다음이 클라우드 컨테이너의 차단벽이다. 지원되지 않는 기기에서 파이썬 수식이 든 파일을 열면 통합 문서 자체는 볼 수 있지만, 파이썬 셀을 다시 계산하는 순간 오류가 표시된다. 아이패드·아이폰·안드로이드용 엑셀은 공식적으로 미지원 목록에 올라가 있으니, 이동 중에는 읽기만 하고 수정은 데스크톱이나 웹에서 하는 편이 안전하다.

수식 문법 쪽에도 만만치 않은 제약이 있다. `=PY` 함수는 수식 입력줄에서 직접 입력하거나 볼 수 없고, 파이썬 편집기가 대신 만들어 셀에 넣어 준다. 다른 엑셀 함수와 함께 쓸 수 없어서 `IF`나 `SUM` 안에 파이썬 수식을 중첩하는 식의 조합은 아예 입력되지 않는다. 함수 인자인 파이썬 코드와 반환 타입도 반드시 고정된 값이어야 한다. 대신 `FORMULATEXT` 함수로 셀에 들어 있는 파이썬 수식을 읽어 확인할 수 있고, 추가 기능(add-in)은 이 함수를 읽고 쓸 수 있다.

자주 마주치는 오류도 정리해 둔다. 계산이 클라우드에서 돌고 있어서 결과가 늦게 오면 `#BUSY!`가 뜨고, 60초가 넘어가면 `수식` 탭의 `Python 그룹`에서 `런타임 초기화`를 누르거나 Ctrl+Alt+Shift+F9로 연결을 다시 잡아야 한다. `#CONNECT!`도 같은 방법으로 푼다. 실행 시간이 모자라 `#TIMEOUT!`이 뜨면 `파일 > 옵션 > 고급`의 이 통합 문서를 계산할 때 항목에서 파이썬 수식 시간 제한을 늘릴 수 있다. `RAND` 함수처럼 값이 수시로 바뀌는 셀을 파이썬 수식이 참조하면 `#CALC!`가 나고, 한 번에 처리할 수 있는 데이터가 100MB를 넘어도 같은 오류가 난다. `#PYTHON!`은 문법 오류일 가능성이 커서 자동으로 열리는 진단 창에서 표준 출력과 오류 메시지를 확인하면 원인이 금방 드러난다.

보안 면에서 알아 둘 점은 데이터가 클라우드에 저장되지 않는다는 것이다. 컨테이너는 통합 문서가 열려 있는 동안이나 시간 제한에 걸릴 때까지 유지되다가, 쓰임이 끝나면 파기되고 세션과 사용자 사이에 데이터가 남지 않는다. 파이썬 코드는 내 컴퓨터나 계정에 접근하지 못하고, 네트워크나 사용자 토큰에도 손대지 못한다. 데이터는 제3자와 공유되지 않고 Copilot의 AI 학습에도 쓰이지 않는다. 다만 Copilot이 만든 답변과 코드는 틀릴 수 있으므로 숫자를 그대로 믿기 전에 계산 과정을 검토하는 습관이 필요하고, Copilot이 워크북을 직접 고치는 경우 공동 작성 중인 사람에게도 저장된 변경이 그대로 보이니 버전 기록으로 되돌릴 여지를 기억해 두는 게 좋다.

## Q&A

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">스탠더드 계산과 프리미엄 계산은 무엇이 다르고, 수동·부분 재계산 모드는 왜 선택이 안 되나요?</span></summary>
    <div class="qa-a"><p>유료 마이크로소프트 365 구독자는 기본으로 스탠더드 계산과 자동 재계산만 쓸 수 있고, 매달 정해진 한도까지는 더 빠른 프리미엄 계산이 함께 제공된다. 이 한도를 다 쓰면 그달 나머지 기간에는 스탠더드로 내려가고, 다음 달 초에 다시 리셋된다. 계산이 느려졌다면 <code>Limit Exceeded: You're using standard Python in Excel calculation speeds.</code> 같은 안내가 떴는지부터 확인하면 된다.</p><p>수동·부분 재계산까지 쓰려면 Python in Excel 애드온 라이선스가 따로 있어야 한다. 애드온이 없는데 수동이나 부분 모드를 고르면 <code>#BLOCKED!</code>와 함께 계산 모드가 지원되지 않는다는 안내가 뜬다. 애드온을 사고 여러 대의 컴퓨터에서 쓰는 중이라면 라이선스가 반영되기까지 24~72시간이 걸릴 수 있고, 그때는 <code>파일 &gt; 계정 &gt; 라이선스 업데이트</code>를 눌러 직접 갱신한다.</p><p>수동·부분 모드에서는 자동 재계산이 멈춰 개발 중 속도가 좋아지지만, 대신 값이 낡은 셀은 취소선으로 표시된다. 이때는 F9 키, <code>수식 &gt; 지금 계산</code>, 또는 낡은 셀 옆 오류 아이콘의 <code>Calculate Now</code> 중 한 가지로 직접 다시 계산해야 숫자가 맞는다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">인터넷에서 받은 파일에서 파이썬 수식이 실행되지 않거나 #BLOCKED!가 뜰 때는 어떻게 하나요?</span></summary>
    <div class="qa-a"><p>인터넷이나 신뢰할 수 없는 출처에서 받은 통합 문서는 엑셀의 다른 파일과 똑같은 보안 정책을 따른다. 보호된 보기(Protected View, 파일을 열 때 편집을 막아 두는 안전 화면)에서는 파이썬 수식이 실행되지 않고, Microsoft Defender Application Guard로 연 통합 문서에서도 기본적으로 돌지 않는다. 먼저 파일을 신뢰할 수 있는 위치로 옮기고 편집을 허용한 뒤 다시 열어야 한다.</p><p><code>#BLOCKED!</code>는 원인이 여러 갈래다. 마이크로소프트 365 연결된 환경이 꺼져 있으면 개인정보 설정에서 허용해야 하고, 라이선스나 버전 조건을 못 채웠거나 지원되지 않는 계정 유형으로 로그인했을 때도 같은 오류가 난다. 계산 자원이 재활용됐거나 연결 한도를 넘겼을 때는 <code>수식 &gt; 런타임 초기화</code>로 풀고, <code>Python functions disabled</code>가 뜨면 리본의 <code>콘텐츠 사용</code>을 누르거나 관리자에게 요청한다.</p><p>보안 경고 자체를 정책으로 바꾸려면 관리자 권한 명령 프롬프트에서 <code>HKCU\software\policies\microsoft\office\16.0\excel\security</code> 아래의 <code>PythonFunctionWarnings</code> 값을 조정한다. 값 0은 모든 보안 경고를 끄는 기본값, 1은 파이썬 수식이 든 파일을 열 때 경고 표시줄을 띄우는 설정, 2는 해당 통합 문서의 파이썬 함수를 전부 막아 <code>#BLOCKED!</code>로 돌려보내는 설정이다. 예를 들어 <code>reg add HKCU\software\policies\microsoft\office\16.0\excel\security /v PythonFunctionWarnings /t REG_DWORD /d 1 /f</code>처럼 실행한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">여러 시트에 파이썬 셀을 흩어 놨더니 변수를 못 찾는데, 계산 순서와 초기 설정은 어떻게 잡아야 하나요?</span></summary>
    <div class="qa-a"><p>파이썬 인 엑셀은 시트에서 행 우선 순서로 계산한다. 한 행을 A열에서 XFD열까지 왼쪽에서 오른쪽으로 훑은 다음, 그다음 행으로 내려가는 방식이다. 이 순서는 시트를 넘어가도 워크북 안 시트 순서를 그대로 따르기 때문에, 분석에 쓸 데이터와 변수를 담은 시트가 그것을 계산하는 시트보다 앞에 있어야 한다. 변수를 정의하는 셀이 참조하는 셀보다 뒤에 있으면 이름을 찾지 못해 오류가 난다.</p><p>그래서 공식 문서는 import 문과 각종 설정을 통합 문서의 첫 번째 워크시트에 몰아 넣으라고 권한다. 첫 시트를 초기화 전용으로 비워 두어도 좋다. 라이브러리 불러오기는 셀에 직접 쓰는 것 말고도 <code>수식 &gt; 초기화</code>로 여는 작업 창에서 관리할 수 있는데, 이 창은 로컬 파이썬 프로젝트의 <code>init.py</code>와 비슷한 역할을 하고 워크북마다 따로 적용된다.</p><p>이 창에는 NumPy·pandas·Matplotlib·statsmodels·seaborn을 불러오는 문장과 함께 <code>import excel</code>, <code>import warnings</code>, <code>warnings.simplefilter('ignore')</code>, <code>excel.set_xl_scalar_conversion(...)</code>, <code>excel.set_xl_array_conversion(...)</code>가 기본으로 들어 있다. 앞의 라이브러리 문장은 고치거나 지워도 되지만, 뒤의 다섯 문장은 지우면 계산이 틀어질 수 있으니 그대로 두는 편이 안전하다. 초기 설정을 바꾸면 Copilot 인 엑셀의 파이썬 분석에도 똑같이 영향을 준다는 점도 기억해 둔다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">기존 VBA 매크로나 피벗 테이블을 파이썬 수식으로 대체하거나, 함께 쓸 수는 있나요?</span></summary>
    <div class="qa-a"><p>결론부터 말하면 대체는 안 되고 공존만 된다. 파이썬 함수는 매크로나 VBA 코드, 다른 수식 같은 개체를 반환할 수 없고, 파이썬 코드는 워크북 안의 수식·차트·피벗 테이블·매크로·VBA 속성에 접근하지 못한다. 읽고 쓸 수 있는 것은 <code>xl()</code>로 지정한 셀 값과 Power Query 연결을 통해 들어온 데이터뿐이다. 버튼을 누르면 보고서를 자동으로 만들고 파일을 저장하는 식의 매크로 자동화는 그대로 VBA에 남겨야 한다.</p><p>피벗 테이블도 마찬가지로 파이썬 셀이 직접 만들거나 필드를 바꿀 수 없다. 다만 파이썬 결과를 엑셀 값으로 반환해 시트에 펼치면, 그 범위를 피벗 테이블이나 엑셀 차트의 원본으로 쓰는 일은 가능하다. 반대로 이미 만들어 둔 피벗 테이블의 결과 셀을 범위로 지정해 <code>xl()</code>로 읽어 오는 조합도 된다. 즉 집계·분석 계산은 파이썬 셀이 맡고, 자동화 트리거와 보고서 틀은 VBA와 피벗이 맡는 식으로 역할을 나누는 쪽이 현실적이다.</p></div>
  </details>
</div>
