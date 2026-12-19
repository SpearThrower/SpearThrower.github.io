---
title: "Gemini Helium 성능 변화와 토큰 차이: Gemini 4 Hydrogen 대비 좋아진 점과 후퇴한 점"
date: 2026-12-19 16:00:00 +0900
categories: [AI 도구, 모델 비교]
tags: [Gemini Helium, 제미나이 헬륨, 구글 AI, 토큰 비용, 벤치마크]
description: "구글 Gemini Helium이 Gemini 4 Hydrogen보다 달라진 성능을 벤치마크 표와 그래프로 정리한다. 기본 사고 레벨의 출력 토큰 40% 이상 절감과 작업당 비용 37% 절감, 환각률 18%→59% 상승까지 1차 출처 수치로 비교했다."
image:
  path: /assets/img/posts/2026-12-19-gemini-helium-cover.jpg
  alt: "초록빛 헬륨 풍선과 토큰 막대 카드, 위쪽 화살표가 떠 있는 에디토리얼 일러스트"
toc: true
---

구글은 2026년 12월 18일, Gemini 4 Hydrogen을 5주 만에 대체하는 경량·고속 모델 'Gemini Helium'을 공개했다. 숫자 세대명을 떼고 새 이름을 붙였지만 바탕은 Hydrogen이고, 개발자가 외부 프로그램에서 모델을 불러 쓰는 통로인 API(Application Programming Interface)의 가격도 입력 100만 토큰(AI가 글을 잘라 이해하는 최소 단위)당 $1.50, 출력 100만 토큰당 $7.50으로 같다. 바뀐 것은 같은 값을 치르고 더 높은 성능을 낸다는 점이다. 기본 사고 레벨(답을 내기 전에 얼마나 오래 생각할지 고르는 단계)인 `high`에서 Hydrogen 최고 설정 `xhigh`와 똑같은 지능 지수(여러 시험을 묶어 매긴 종합 점수) 50을 내면서 출력 토큰은 40% 이상 적게 쓴다. 작업당 비용도 $3.61에서 $2.28로 약 37% 낮아졌다. 다만 환각률(모르는 내용을 그럴듯하게 지어내는 비율)은 8%에서 18%로 두 배 넘게 올라, 좋아진 면과 나빠진 면이 또렷하게 갈린다.

두 모델의 차이를 먼저 한 표로 줄이면 다음과 같다.

| 구분 | Gemini 4 Hydrogen | Gemini Helium |
| --- | --- | --- |
| 출시 시점 | 5주 전 출시 | 12월 18일 출시 |
| 모델 ID | `gemini-4-hydrogen` | `gemini-helium` |
| 사고 레벨 | 4단계 (minimal 없음) | 5단계 (minimal 추가) |
| 지능 지수 (xhigh) | 50 | 55 |
| 긴 문맥 정확도 | 58.5% | 86.8% |
| 기본 출력 토큰 | 기준 | 40% 이상 절감 |
| 작업당 비용 | $3.61 (xhigh) | $2.28 (high) |
| 환각률 | 8% | 18% (xhigh) |
| API 가격 | $1.50 / $7.50 | 동일 |

이 글의 수치는 [Google 공식 블로그](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [DeepMind Gemini Helium 모델 카드](https://deepmind.google/models/model-cards/gemini-helium/), [Artificial Analysis 보고서](https://artificialanalysis.ai/articles/gemini-helium), [Google AI Studio 문서](https://aistudio.google.com/docs/whats-new-gemini-helium)에 적힌 2026년 12월 18일 기준 값만 옮겼다. 벤치마크(모델 실력을 재는 표준 시험)는 점수를 매기는 하네스(모델을 돌리는 평가 틀)에 따라 같은 시험도 숫자가 달라지므로, 비교표에는 모델 카드와 Artificial Analysis가 밝힌 값을 그대로 적었다.

## 무엇이 달라졌나: 성능 변화 한눈에 보기

가장 크게 오른 곳은 25만~100만 토큰짜리 긴 문맥을 끝까지 따라가는 능력과 여러 단계 업무를 스스로 처리하는 자동화다. 그러나 이미지·영상처럼 글자가 아닌 입력을 읽는 멀티모달(글·그림·영상 같은 여러 입력 형태를 함께 다루는 능력) 영역과 터미널 작업 일부는 오차 범위 안에서 제자리걸음을 했다. 지능 점수는 전반적으로 올랐지만, 모르는 것을 지어내는 환각률은 도리어 커졌다.

| 벤치마크 | 측정 영역 | Hydrogen | Helium | 다른 모델 |
| --- | --- | --- | --- | --- |
| GraphWalks (256k~1M) | 긴 문맥 추적 | 58.5% | 86.8% | Sonnet 5.5 77.9% · Terra 76.0% |
| AA Index v5.1 (xhigh) | 종합 지능 지수 | 50 | 55 | Opus 5.5 55 · Sonnet 5.5 52 · Terra 47 |
| AutomationBench v1.5 | 다단계 업무 자동화 | 44.0% | 52.0% | Sonnet 5.5 35.0% · Terra 24.0% |
| Agents' Last Exam v1.1 | 지식 작업 | 67.3% | 74.3% | Sonnet 5.5 68.8% · Terra 65.0% |
| HLE-Diamond | 과학·추론 | 58.8% | 64.7% | Sonnet 5.5 53.3% · Terra 47.3% |
| Terminal-Bench Science | 과학 추론 (터미널) | 52.9% | 61.0% | Sonnet 5.5 59.9% · Terra 58.3% |
| SWE-sweep (mini-SWE) | 에이전틱 코딩 | 5.3% | 9.1% | Terra 6.2% · Sonnet 5.5 6.1% |
| AA-Briefcase (Elo) | 지식 작업 산출물 | 1,563 | 1,753 | GPT-6.3 Astra 1,751 |
| AA-Omniscience 정확도 | 아는 것 정확도 | 50% | 56% | - |
| AA-Omniscience 환각률 | 모르는 것 지어냄 | 8% | 18% (xhigh) · 30% (low) · 59% (minimal) | Opus 5.5 50% · GPT-6.2 Sol 55% |
| MKA | 멀티모달 이해 | 53.4% | 53.8% | - |
| Video-MME-v2 | 영상 이해 | 64.1% | 64.6% | - |
| Terminal-Bench 4.1 | 터미널 작업 | 59.7% | 60.0% | Sonnet 5.5 63.9% · Terra 53.3% |

표에서 Sonnet 5.5는 Claude Sonnet 5.5, Opus 5.5는 Claude Opus 5.5, Terra는 GPT-6.1 Terra다. Elo(체스처럼 실력 점수를 매기는 방식)와 AA Index(Artificial Analysis가 여러 시험을 묶어 매기는 종합 점수)는 %가 아니라 점수로 적었다. Terminal-Bench 4.1은 모델 카드 기준 수치이고, Artificial Analysis는 다른 하네스로 Hydrogen 55%→Helium 62%로 측정해 숫자가 다르다. AA-Omniscience의 정확도와 환각률은 Artificial Analysis가 공개한 평가 값이다.

![Gemini Hydrogen과 Helium의 주요 벤치마크 비교 막대그래프](/assets/img/posts/2026-12-19-gemini-helium-benchmark-chart.png)

*Gemini Helium(xhigh)과 Gemini Hydrogen(xhigh)의 주요 벤치마크 비교. 연회색 막대가 Hydrogen, 청록색 막대가 Helium이다.*

### 크게 오른 영역

**긴 문맥 추적**이 가장 눈에 띈다. 25만~100만 토큰을 넣고 앞부분과 뒷부분의 관계를 따라가는 GraphWalks에서 Hydrogen 58.5%에서 Helium 86.8%로 28.3%p 뛰었고, Claude Sonnet 5.5(77.9%)와 GPT-6.1 Terra(76.0%)도 앞섰다. Helium은 입력·사고·출력이 104만 토큰 안팎의 컨텍스트 윈도우(한 번에 넣을 수 있는 입력과 출력의 전체 길이) 하나를 나눠 쓰도록 바뀌어, 긴 문서를 통째로 넣는 작업에서 차이가 크게 벌어졌다.

**종합 지능**은 xhigh에서 50에서 55로 올랐다. Claude Opus 5.5(55)와 같은 점수이고, Claude Sonnet 5.5(52)와 GPT-6.1 Terra(47)를 웃돈다. Artificial Analysis는 GPT-6.2 Sol(max 54)보다 1점 앞선다고 적었다.

**업무 자동화와 지식 작업**에서는 격차가 더 벌어졌다. Zapier의 AutomationBench v1.5(Pass^5)는 44.0%에서 52.0%로 8%p 올라 GPT-6.1 Terra(24.0%)와 Claude Sonnet 5.5(35.0%)의 두 배 안팎이다. Agents' Last Exam v1.1은 67.3%에서 74.3%로, AA-Briefcase는 1,563 Elo에서 1,753 Elo로 190점 올랐다. 같은 지식 작업 평가의 Presentation Elo(보고서·발표자료의 시각적 완성도를 재는 점수)는 1,884로 GPT-6.3 Astra(1,802)보다 82점 앞선 1위다. Hydrogen 대비로는 presentation 항목이 262점, analytical 항목이 239점 올랐다.

**과학·추론**도 HLE-Diamond가 58.8%에서 64.7%로, Terminal-Bench Science가 52.9%에서 61.0%로 올랐다. **코딩**은 SWE-sweep(저장소 전체에서 버그를 찾아 고치는 평가)에서 mini-SWE 하네스 5.3%→9.1%, Antigravity CLI 하네스 13.5%→18.9%다. Arena의 Code Arena WebDev 순위는 1,699에서 1,755로 56점 올라 상위 10개 모델 중 가장 빠른 모델이 됐고, 보안 코드를 처음부터 안전하게 쓰는지 보는 TrustyWebBench v1.8은 1.5%에서 7.5%로 다섯 배가 됐다. Google 내부 라이브 코딩 테스트에서는 요청하지 않은 코드 변경을 절반 이상, 근거 없는 주장을 거의 절반으로 줄였고, 개발자가 수정을 취소하거나 되돌리는 비율도 40% 줄었다.

### 제자리이거나 오히려 나빠진 영역

모든 지표가 우상향한 것은 아니다. **멀티모달**은 MKA 53.4%→53.8%, Video-MME-v2 64.1%→64.6%로 0.5%p 안쪽 변화라 사실상 그대로다. **터미널 작업**도 Terminal-Bench 4.1이 모델 카드 기준 59.7%→60.0%로 제자리이고 Claude Sonnet 5.5(63.9%)보다 낮다. Artificial Analysis의 별도 하네스 측정(55%→62%)으로는 올랐지만, 모델 카드만 보면 개선이 거의 없다.

더 신경 쓰이는 곳은 **환각률**이다. AA-Omniscience에서 정확도는 50%에서 56%로 6%p 올랐지만, 모르는 것을 지어내는 비율은 Hydrogen xhigh의 8%에서 Helium xhigh의 18%로 두 배 넘게 뛰었다. 사고 레벨을 낮추면 더 심해진다. Helium low는 30%, minimal은 59%다. Artificial Analysis는 18%가 최고 노력 레벨 기준으로 Gemini 4 모델 어느 것보다 높다고 짚었다. 다만 Claude Opus 5.5(max) 50%, GPT-6.2 Sol(max) 55%보다는 여전히 훨씬 낮다.

## 토큰과 비용 차이를 그래프와 표로 보기

토큰 절감은 '같은 지능을 더 싸게'라는 모양으로 나타난다. 기본값 `high`가 Hydrogen 최고 설정 `xhigh`와 같은 지수 50을 내면서 작업당 비용을 $3.61에서 $2.28로 약 37% 낮추고 출력 토큰을 40% 이상 아낀다. 반대로 `xhigh`는 토큰을 아끼는 설정이 아니라, 돈과 시간을 조금 더 내고 지능 5점을 사는 설정이다.

출력 토큰은 입력 토큰보다 다섯 배 비싸다($7.50 대 $1.50). 게다가 사고 과정에서 쓰는 토큰(thinking tokens)도 출력 쪽에 붙어 과금되므로, 출력 토큰을 40% 이상 줄이는 설정이 청구서에 바로 반영된다.

| 비교 항목 | Gemini Hydrogen | Gemini Helium |
| --- | --- | --- |
| 입력 / 출력 가격 (100만 토큰) | $1.50 / $7.50 | 동일 |
| 캐시 입력 할인 | 95% ($0.075) | 95% ($0.075) |
| 기본 설정 출력 토큰 | 기준 | 40% 이상 적음 |
| 지수 50 작업당 비용 | $3.61 (xhigh) | $2.28 (high, 6.4분) |
| 최고 지수 작업당 비용 | $3.61 (xhigh, 지수 50) | $3.80 (xhigh, 지수 55, 11.0분) |
| xhigh 작업당 출력 토큰 | 약 169K | 약 166K |
| 컨텍스트 윈도우 | 1M | 1M 통합 (입력·사고·출력) |

![토큰 사용량 절감률과 작업당 비용 비교 그래프](/assets/img/posts/2026-12-19-gemini-helium-tokens-chart.png)

*왼쪽은 Hydrogen 대비 토큰 절감률, 오른쪽은 Artificial Analysis Intelligence Index의 작업 1건당 비용이다.*

### high·xhigh·minimal은 어떻게 다른가

사고 레벨은 품질, 지연 시간, 토큰 사용량을 한 손에 잡는 주 조절 장치다. Helium은 `minimal`, `low`, `medium`, `high`(기본), `xhigh` 다섯 단계를 두고, 개발자 요청으로 Hydrogen에서 빠져 있던 `minimal`을 다시 넣었다. 이름만 보면 헷갈리니 단계별로 무엇을 뜻하는지 풀어 둔다.

- `minimal`: 거의 생각을 끄는 수준(near-off thinking)으로 지연이 가장 짧다. 빠른 대화, 추출, 분류, 지연에 민감한 턴에 맞다. 지연에 민감한 라우팅과 대용량 작업을 예전 Flash 모델에서 Helium으로 옮기기 쉽게 재도입했다.
- `low`: 적은 토큰과 낮은 지연. 비용과 지연에 민감하면서 약간의 추론은 필요한 대용량 처리에 쓴다.
- `medium`: 더 적은 토큰으로 더 빠른 응답. 대화형 코딩, 라이브 UI 프로토타이핑, 반응이 빨라야 하는 대화, 지연에 민감한 도구 호출에 어울린다.
- `high`(기본값): 지능과 속도의 균형을 잡은 기본값이다. 복잡한 코딩, 에이전트 실행, 도구 호출, 멀티모달 지식 작업에 권장된다. Hydrogen `xhigh`와 같은 지수 50을 내면서 출력 토큰을 40% 이상 줄이고, 작업당 $2.28·6.4분이 든다.
- `xhigh`: 가장 많은 토큰을 쓰고 가장 깊게 추론한다. `high`로 부족한 어려운 다단계 코딩·에이전트 문제에만 쓴다. 지수 55에 작업당 $3.80·11.0분으로, Claude Opus 5.5 `max`($11.99)의 약 32% 수준이다.

두 가지를 기억하면 헷갈리지 않는다. 첫째, 같은 지능(지수 50)을 기준으로 보면 Helium `high`($2.28)가 Hydrogen `xhigh`($3.61)보다 37% 싸다. 둘째, `xhigh`끼리 비교하면 작업당 평균 출력 토큰이 Helium 약 166K, Hydrogen 약 169K로 비슷하고 비용은 $3.80 대 $3.61로 Helium이 조금 더 비싸다. 즉 `xhigh`에서는 토큰 절감보다 지능 상승이 본체이고, 절감 효과는 기본값 `high`에서 나온다.

### 실전에서 줄어든 토큰과 시간

벤치마크 밖의 실제 작업 기록도 방향은 같다. 다만 이 수치들은 Google 내부 테스트와 자체 플랫폼 실험이라 외부에서 똑같이 재현된다고 단정하기는 어렵다.

| 테스트 | 줄어든 항목 | 수치 |
| --- | --- | --- |
| Google 내부 라이브 코딩 (medium) | 비용 | 20~30% 절감 |
| Google 내부 라이브 코딩 (xhigh) | 코딩 턴 속도 | 최대 2배 |
| 내부 코딩 테스트 | 반복 파일 읽기 | 54% 감소 |
| 내부 코딩 테스트 | 수정 취소·되돌리기 | 40% 감소 |
| Google Playground 3D 게임 생성 | 입력 토큰 / 시간 | 56.7% / 36.1% 절감 |
| Parking Bench (3D 퍼즐 5개) | 총 토큰 / 시간 | 30.2% / 15.9% 절감 |
| Arena Agent Arena | 중앙 소요시간 / 비용 | 43% / 17% 절감 |
| 처리 속도 | 생성 속도 | 약 251 tokens/sec |

Arena의 Agent Arena Index에서는 Helium이 1,284로 Hydrogen(1,265)을 앞섰고, 작업당 중앙 소요시간을 43%, 비용을 17% 줄여 큰 경쟁 모델과 비슷한 성능을 약 절반 비용($1.25 대 $2.42)에 냈다고 Google은 밝혔다.

[여기에 직접 써 본 2줄 메모를 넣어 주세요]

## 구체적인 실행 방법과 순서

Gemini 앱을 쓰는 사람은 자동 모델 선택에 맡기면 되고, API나 AI Studio로 직접 부르는 사람은 모델 ID를 `gemini-helium`으로 바꾼 뒤 사고 레벨을 `high`에서 시작해 낮춰 가는 순서가 가장 안전하다. 먼저 확인할 것은 지금 쓰는 통로에서 Helium이 열려 있는지와 무료 등급 여부다.

### 어느 통로에서 열려 있는지 확인하기

1. 지금 쓰는 제품이 Gemini 앱, Google 검색 AI 모드, Gemini API, Google AI Studio, Google Antigravity 중 어디인지 확인하기
2. Gemini 앱을 쓴다면 전체 사용자에게 열려 있으니 자동 모델 선택이 켜져 있는 상태인지 확인하기 (무료 사용자는 적합한 질문일 때 Helium이 자동으로 선택된다)
3. 검색 AI 모드에서 Helium을 쓰려면 Google AI Pro나 Ultra 구독 상태인지 확인하기
4. 개발자라면 Google AI Studio에서 모델 목록에 `gemini-helium`이 뜨는지 확인하기 (무료·유료 등급 모두 제공된다)
5. 비즈니스 구독이라면 Gemini for business(API·에이전트), Google Antigravity, 일부 Google Workspace 기능 중 어디에서 열렸는지 관리자에게 확인하기

출시 당일 기준으로 Gemini 앱의 새 Gemini 에이전트도 Helium을 기본 모델로 쓴다. 검색의 AI 모드와 일부 Workspace 기능은 Google AI Pro·Ultra 구독자에게 순차적으로 배포 중이다.

### API·AI Studio에서 모델 ID 바꾸고 요청 다듬기

1. 기존 요청에서 모델 문자열 `gemini-4-hydrogen` 또는 `gemini-3.8-flash` 찾기
2. 모델 ID를 `gemini-helium`으로 바꾸기 (Hydrogen과 핵심 요청 스키마가 같고, Gemini API의 GenerateContent와 Interactions API 둘 다에서 쓸 수 있다)
3. `max_output_tokens`를 낮게 박아 둔 곳이 있으면 65,536 이상으로 올리기 (Helium은 입력·사고·출력이 1,048,576토큰 창 하나를 나눠 쓰고, Google AI Studio 문서는 한 요청의 기본·상한을 65,536토큰으로 안내한다. 모델 카드는 기본 동기 출력 한도를 최대 128K, 백그라운드 장문 디코딩 시 최대 1M으로 적는다)
4. 64K를 넘는 장문 출력이 필요하면 `background: true`와 65,536을 넘는 `max_output_tokens`를 함께 설정하기 (또는 최신 SDK의 클라이언트 이어쓰기 쓰기)
5. 기본 사고 레벨이 `high`로 올라간 점 반영하기 (Gemini 3.8 Flash는 `medium`이 기본이었다)
6. 사고 레벨을 바꾸려면 요청의 `generation_config` 안에 `thinking_level` 값으로 `minimal`, `low`, `medium`, `high`, `xhigh` 중 하나를 넣기

### 사고 레벨을 high에서 시작해 낮춰 가기

1. 대부분의 작업은 기본값 `high`로 두기 (복잡한 코딩, 에이전트 실행, 도구 호출, 멀티모달 지식 작업의 권장 기본값이다)
2. 속도와 토큰을 줄여야 하면 `medium` → `low` → `minimal` 순서로 내려 시험하기 (`medium`은 대화형 코딩·UI 프로토타이핑·지연 민감한 도구 호출, `low`는 가벼운 추론이 붙는 대용량 처리, `minimal`은 거의 생각을 끄는 빠른 채팅·추출·분류에 맞다)
3. `high`로 품질이 부족한 어려운 다단계 코딩·에이전트 문제에만 `xhigh` 올리기 (가장 많은 토큰과 가장 긴 지연을 쓴다)
4. 내 평가 질문 세트로 레벨별 결과를 비교하기 (이때 `max_output_tokens`를 크게 잡아 출력 한도 때문에 답이 잘리지 않게 한다)
5. 품질 기준을 넘는 가장 낮은 `thinking_level`을 최종값으로 고르기 (Google AI Studio 문서가 권하는 순서다)

### 캐싱과 토큰 한도 챙기기

1. 입력이 4,096토큰을 넘는 반복 요청이면 묵시적 캐싱(implicit caching, 최근에 보낸 같은 내용을 서버가 기억해 재사용하는 방식)이 기본으로 돌아 캐시 적중 토큰을 95% 할인해 주는지 확인하기 (입력 100만 토큰당 $0.075)
2. 예전 코드에 `cached_content` 필드나 `cachedContents`·`caches.create` 호출이 남아 있으면 빼기 (Helium은 명시적 캐싱을 지원하지 않는다)
3. 사고 토큰과 그라운딩(검색 결과를 근거로 붙이는 기능)용 내부 시스템 지침·함수 선언 토큰까지 과금 대상에 들어가는 점을 반영해 예산 잡기
4. Google 검색 그라운딩이 필요하면 유료 등급에서 월 5,000회 무료(모든 Gemini 3 이상 모델이 나눠 씀), 그 뒤 1,000회당 $14, 하루 1,500회 상한을 확인하기 (무료 등급은 그라운딩 미제공)

### 계획과 실행을 다른 모델로 나누기

1. 계획·설계 턴은 `gemini-4-neon`이나 `gemini-4-carbon`에 맡기고 실행·편집 턴은 `gemini-helium`으로 넘기기
2. 한 대화 세션에서 이어 가려면 `previous_interaction_id`를 넘겨 대화 상태와 사고 단계를 유지하기
3. 병렬 서브에이전트(하위 작업을 나눠 동시에 돌리는 작은 에이전트) 작업에서는 상위 모델이 계획을 잡고 Helium이 조사·파일 조회·구현을 나눠 맡게 구성하기

Helium은 어려운 열린 문제를 처음부터 설계하는 용도보다, 큰 모델이 잡아 둔 계획을 빠르게 실행하고 검증하는 쪽에 맞다. 그래서 Neon과 Helium을 한 세션에서 짝지어 쓰는 조합이 실전에서 자주 나온다.

## 적용 시 주의할 점

가장 먼저 볼 숫자는 환각률이다. Helium은 AA-Omniscience 정확도를 50%에서 56%로 올렸지만, 같은 평가에서 모르는 것을 지어내는 비율이 xhigh 18%, low 30%, minimal 59%까지 뛰었다. Hydrogen xhigh가 8%였으니 최고 설정에서도 두 배 넘게 오른 셈이다.

- **사고 레벨을 낮추면 환각이 급증한다.** xhigh 18%도 Claude Opus 5.5(max) 50%와 GPT-6.2 Sol(max) 55%보다는 낮지만, Hydrogen보다는 확실히 후퇴했다. 숫자·날짜·인용이 중요한 질문은 `high` 이상으로 두고, `minimal`은 추출·분류·라우팅에만 쓴다. 답의 근거는 원문과 대조하고, 필요하면 유료 등급의 검색 그라운딩으로 근거를 묶는다.
- **지식 기준일은 2026년 3월이다.** 모델 카드는 지식 컷오프가 2026년 3월이고 일부 영역은 더 오래됐을 수 있다고 밝힌다. 최신 뉴스·가격·정책은 검색 그라운딩이나 최신 자료를 따로 넣어야 한다.
- **`xhigh`를 기본처럼 쓰지 않는다.** 모델 카드는 높은 사고 레벨에서 성능을 위해 토큰을 더 쓸 때가 있다고 경고한다. 같은 작업 기준 `high` $2.28·6.4분, `xhigh` $3.80·11.0분이라 비용이 67%, 시간이 73% 더 든다. `high`로 부족할 때만 `xhigh`로 올리고, 단계별 평가 뒤 가장 낮은 레벨을 고르는 편이 낫다. 드물게 느려지거나 시간 초과가 나는 문제도 모델 카드가 한계로 적어 두고 있다.
- **무료 등급은 데이터가 제품 개선에 쓰인다.** AI Studio 가격표는 무료 등급의 'Used to improve our products'가 Yes, 유료 등급은 No로 적는다. 민감한 문서는 유료 등급에서 다루는 편이 안전하다.
- **무료 Gemini 앱은 Helium이 자동으로 붙는다.** Google 블로그는 무료 사용자가 자동 모델 선택을 통해 적합한 질문에서 Helium을 쓴다고 설명한다. 항상 Helium이 답한다고 가정하지 말고 모델 표시를 확인하는 편이 좋다.
- **입력은 여러 형태, 출력은 글자다.** Artificial Analysis는 Helium이 글·이미지·영상·음성 입력을 받고 텍스트만 출력한다고 적었다. 그림이나 표가 결과로 필요하면 이미지 생성 모델이나 도구를 따로 붙여야 한다.
- **호환성 문제가 남아 있다.** 이전 Hydrogen이나 3.8 Flash 코드에서 샘플링 설정과 명시적 캐싱을 그대로 두면 값이 무시되거나 `400` 오류가 난다. 구체적인 항목은 아래 Q&A 첫 질문에 정리했다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Hydrogen에서 Helium으로 옮긴 뒤 400 오류가 나거나 도구 호출이 깨질 때 무엇을 지워야 하나</span></summary>
    <div class="qa-a"><p>가장 흔한 원인은 예전 코드에 남은 샘플링 설정이다. Helium은 요청에서 <code>temperature</code>, <code>top_p</code>, <code>top_k</code>를 빼도록 안내한다. 범위 안의 <code>temperature</code>와 <code>top_p</code> 값은 서버가 무시하지만 범위를 벗어나면 <code>400</code> 검증 오류를 돌려주고, <code>top_k</code>는 Interactions API에서 지원하지 않아 값과 상관없이 <code>400</code> 오류가 난다.</p><p>명시적 캐싱도 뺀다. Helium은 <code>cachedContents</code>와 <code>caches.create</code>를 지원하지 않으므로 요청의 <code>cached_content</code> 필드를 지운다. 대신 4,096토큰 이상 입력에서 묵시적 캐싱이 기본으로 돌고 적중한 입력 토큰은 95% 할인된다.</p><p>도구 호출이 <code>MALFORMED_FUNCTION_CALL</code>로 깨진다면 선언한 도구 없이 시스템 지침으로 원시 텍스트 JSON 도구 호출을 출력하게 한 경우다. 함수 호출 도구를 네이티브로 선언하거나 구조화된 출력으로 JSON 응답을 제한하면 된다. 대화 상태는 상태 저장 모드에서 <code>previous_interaction_id</code>로 서버가 유지하고, 무상태 <code>step_list</code> 모드에서는 돌려받은 <code>thought</code>, <code>processing_call</code>, <code>processing_result</code> 단계를 모든 턴에 그대로 다시 보내야 한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">PDF와 영상 파일을 넣을 때 토큰 처리 기본값은 어떻게 달라졌나</span></summary>
    <div class="qa-a"><p>영상은 지원 Google GenAI SDK 버전의 동기 요청에서 영상 파트의 <code>processing</code>을 생략하면 기본값이 <code>"auto"</code>가 된다. 서버가 짧은 클립은 정적(static)으로, 긴 영상은 에이전트(agentic) 방식으로 라우팅하며 긴 녹화본에서는 최대 88% 토큰을 아낀다. <code>"processing": "static"</code>이나 <code>"agentic"</code>으로 직접 고를 수도 있다. 다만 <code>background: true</code> 요청은 <code>processing</code>을 생략하면 <code>"static"</code>으로 떨어지므로 백그라운드 영상 작업에는 <code>"auto"</code>를 명시해야 한다.</p><p>1 FPS 고정 샘플링이 필요하거나 무상태 <code>step_list</code> 세션을 쓴다면 <code>"processing": "static"</code>을 명시하고, 무상태 세션에서는 <code>processing_call</code>과 <code>processing_result</code> 단계를 턴 사이에 보존한다.</p><p>PDF는 <code>processing</code> 옵션을 생략하면 내장 텍스트를 따로 추출해 보내지 않고 288 DPI로 렌더링한 페이지 이미지(<code>page_image</code>)만 보낸다. Gemini는 그 이미지에서 글을 시각적으로 읽는다. 추출 텍스트도 함께 보내야 하면 <code>content_layers</code>를 <code>["page_image", "page_text"]</code>로 설정한다. <code>["page_text"]</code>만 넘기면 페이지 이미지가 빠지고, <code>page_text</code>를 명시하면 추출 텍스트 토큰이 과금된다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Helium과 Neon·Carbon·3.5 Flash-Lite는 언제 나눠 쓰고, 한 작업에서 섞을 수 있나</span></summary>
    <div class="qa-a"><p>역할 분담이 분명하다. Helium은 Hydrogen을 잇는 대용량·고속 모델로, 대용량 작업, 병렬 서브에이전트, 컴퓨터 사용, 코딩, 복잡한 일상 업무에 맞다. Google은 Gemini Neon 같은 큰 모델이 어려운 열린 문제를 계획·조정하고, Helium이 병렬 서브에이전트로 조사·파일 조회·구현을 맡는 구성을 내세운다.</p><p>어려운 아키텍처 설계, 디버깅, 과학, 보안 검증은 Gemini Carbon에 맡긴다. 복잡한 소프트웨어 엔지니어링과 지식 작업에서 최전선 지능과 빠른 종단간 완료가 필요하면 Gemini Neon이다. 대용량 분류, 라우팅, 1초 미만 지연이 목표인 작업은 계속 Gemini 3.5 Flash-Lite가 맡는다.</p><p>섞어 쓰는 것도 된다. 한 멀티턴 세션에서 <code>previous_interaction_id</code>로 계획 턴은 <code>gemini-4-neon</code>(장기 검증은 <code>gemini-4-carbon</code>), 실행 턴은 <code>gemini-helium</code>으로 보내는 방식이다. Google AI Studio 문서가 'Pair models' 절에서 소개하는 조합이다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">간접 주입 공격이나 생물·사이버 위험 같은 안전성은 Hydrogen보다 나아졌나</span></summary>
    <div class="qa-a"><p>간접 주입 공격은 확실히 나아졌다. Gray Swan의 간접 인젝션 평가 2.0에서 15번의 주입 시도 중 성공률이 1.3%로, Hydrogen의 3.7%와 같은 등급 경쟁 모델의 3.1~9.0%보다 낮았다.</p><p>생물 위험도 마찬가지다. Gray Swan 생물 레드팀 평가에서 성공한 생물 공격을 Hydrogen보다 약 3분의 1로 줄였고, 반면 정상적인 대학원 수준 과학 질의를 거절하는 비율은 3.9%로 Hydrogen(6.3%)보다 낮아졌다. 불가능한 작업에 대한 제한을 우회하려는 시도는 절반으로, 코딩 지름길 선택은 1.2%(Hydrogen 3.2%)로 줄었고, 다단계 에이전트 실행 1,000회 중 잘못된 행동은 1회 미만이었다. 실시간 모니터가 실행 전에 막은 사례에서는 Helium이 재시도하지 않고 멈췄다.</p><p>모델 카드의 Gemini 3.8 Flash 대비 안전 평가에서는 이미지-텍스트 안전성이 +3.50%p, 불필요한 거절은 −6.00%p(줄어듦), 다국어 안전성은 −0.40%p, 거절 어조는 −2.00%p(나빠짐)로 나왔다. Frontier Safety 평가에서는 Gemini Argon 대비 일반 능력이 늘었지만 임계치(MCC) 아래여서 전체 핵심 능력 평가는 필요하지 않았다. 다만 생물(CBRN)과 사이버보안의 핵심 능력 임계치(CCL)는 추가 표적 평가 뒤에도 배제할 수 없었다고 모델 카드가 적고 있다.</p></div>
  </details>
</div>
