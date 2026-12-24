---
title: "Windows 11에서 Copilot·Recall·Click to Do 등 AI 기능 끄는 법 (2026년 12월 기준)"
date: 2026-12-24 18:05:00 +0900
categories: [AI 도구, 실무 활용]
tags: [Windows 11, Copilot, Recall, Click to Do, 프라이버시]
image:
  path: /assets/img/posts/2026-12-24-disable-windows-11-ai-features-cover.jpg
  alt: ""
toc: true
description: "Windows 11에 흩어져 있는 Copilot과 Recall, Click to Do 같은 AI 기능을 공식 문서 기준으로 끄는 방법을 정리해보았다."
---

Windows 11에서 AI 기능을 한 번에 끄는 마스터 스위치는 2026년 12월 기준으로 존재하지 않는다. 그래서 Copilot 앱 제거, Recall 스냅샷 끄기와 기능 제거, Click to Do 끄기, Edge·Notepad·Paint 안의 AI 설정, Pro 이상의 정책 설정을 각각 따로 손봐야 한다. 대상이 다섯 갈래로 나뉘는 만큼 항목별로 무엇이 꺼지고 무엇이 남는지부터 구분해 두는 편이 빠르다.

| 항목 | 기본 상태 | 끈 뒤 상태 |
| --- | --- | --- |
| Copilot 앱 | 설치·작업 표시줄 고정 | 앱 목록에서 제거 |
| Copilot 키 | 앱 실행 | 검색·다른 앱 |
| Recall | 옵트인 전 기본 꺼짐 | 기능 자체 제거 |
| Click to Do | Copilot+ PC 기본 켜짐 | 단축키 무반응 |
| Paint AI | Cocreator 사용 가능 | 정책으로 차단 |
| Edge Copilot | 툴바 버튼 표시 | 버튼·맥락 차단 |

## 무엇을 할 수 있나

Windows 11의 AI 기능은 한곳에 모여 있지 않다. Copilot은 따로 설치되는 앱이고, Recall과 Click to Do는 시스템 설정에 있으며, Edge·Notepad·Paint 같은 기본 앱 안에도 AI 버튼이 박혀 있다. 그래서 "AI 끄기"는 스위치 하나를 내리는 일이 아니라, 내가 쓰지 않는 기능이 어디에 붙어 있는지 찾아 하나씩 떼어 내는 작업에 가깝다.

먼저 Copilot은 Microsoft 계정으로 쓰는 챗봇 앱이다. 새 Windows 11 PC에는 기본 설치돼 있고 작업 표시줄이나 시작 메뉴에서 열 수 있으며, 키보드의 Copilot 키나 `Win + C`를 눌러도 뜬다. 이 앱을 지우면 작업 표시줄과 시작 메뉴에서 Copilot 아이콘이 사라지고, Copilot 키도 다른 일을 하게 바꿀 수 있다. 다만 앱을 지워도 Edge 안의 Copilot 버튼이나 Notepad, Paint의 AI 메뉴는 따로 남기 때문에 그것들은 별도로 꺼야 한다.

Recall은 Copilot+ PC에서만 쓸 수 있는 기능이다. 화면을 주기적으로 찍어 스냅샷(화면을 찍어 둔 그림 조각)으로 저장해 두고, 나중에 그때 본 내용을 자연어로 검색하게 해 준다. 중요한 점은 스냅샷 저장이 옵트인(사용자가 직접 동의해야 켜지는 방식)이라는 것이다. 동의하지 않으면 기본적으로 꺼져 있고 스냅샷도 저장되지 않는다. 분석은 기기 안에서만 이뤄지고 저장된 스냅샷은 암호화되며, Recall을 열거나 설정을 바꿀 때마다 Windows Hello로 본인 확인을 한다. 오디오를 녹음하거나 연속 동영상을 저장하지도 않는다. 그래도 작업 표시줄에는 Recall 아이콘이 고정돼 보이기 때문에, 아예 기능 자체를 제거해 버리는 선택지도 마련돼 있다.

Click to Do는 화면에 있는 글자와 이미지를 인식해 바로 쓸 수 있는 동작을 띄워 주는 기능이다. Copilot+ PC에서는 기본으로 켜져 있고, `Win + 클릭`, `Win + Q`, 터치 화면의 오른쪽 스와이프로 연다. 화면 분석은 사용자가 직접 실행했을 때만 시작되고 종료하면 끝나며, 기기 안에서만 처리된다. 글자를 읽는 OCR(화면의 글자를 글자로 인식하는 기술)과 기기 안의 소형 언어 모델인 Phi Silica로 요약·목록 만들기·다시 쓰기를 돕는다. 검색이나 시각 검색처럼 밖으로 나가는 동작은 사용자가 그 항목을 골랐을 때만 선택한 내용이 Bing으로 전달된다. 이 기능은 설정에서 끄거나, 통째로 끄지 않고 일부 동작만 골라서 막을 수도 있다.

기본 앱 안의 AI도 손댈 수 있다. Edge에는 툴바의 Copilot 버튼, Copilot 새 탭 페이지, 웹의 맥락 단서(현재 페이지·열린 탭·방문 기록 같은 정보)를 Copilot이 읽도록 허용하는 설정, 기기 안에서 돌아가는 생성형 AI 모델 설정이 있다. Notepad에는 Rewrite, Summarize, Write라는 AI 기능이 있고 설정에서 끌 수 있다. Paint에는 Cocreator, Image Creator, 생성형 채우기(generative fill)가 있는데, 이쪽은 앱 안의 스위치가 아니라 관리 정책으로 막는 방식이 문서화돼 있다.

운영체제 정책으로 한꺼번에 고정하고 싶다면 Pro·Enterprise·Education·IoT Enterprise에서 쓸 수 있는 WindowsAI 정책 묶음이 있다. Copilot 앱 제거, Recall 허용 여부와 스냅샷 저장 차단, Click to Do 차단, Paint의 생성형 기능 차단, Copilot 키가 여는 앱 지정 등이 각각 별도 항목으로 나뉘어 있다.

## 구체적인 실행 방법과 순서

순서는 Copilot 앱과 키부터 정리하고, Copilot+ PC라면 Recall과 Click to Do를 끄거나 제거한 다음, Edge·Notepad·Paint 안의 AI를 닫고, 마지막에 Pro 이상에서 정책으로 고정하는 흐름이다. 설정 창은 `Win + I`로 열면 되고, 일부 항목은 Windows Hello 인증이나 관리자 권한을 요구한다.

### Copilot 앱 제거하고 Copilot 키 바꾸기

- `Settings` > `Apps` > `Installed apps` 열기
- 목록에서 Copilot을 찾아 오른쪽 `…` 메뉴에서 `Uninstall` 선택하기
- Microsoft 365 Copilot 앱이 따로 설치돼 있다면 같은 목록에서 함께 확인하기
- 작업 표시줄에 고정된 Copilot 아이콘은 마우스 오른쪽 버튼 메뉴로 고정 해제하기
- Copilot 키가 있는 키보드라면 `Settings` > `Personalization` > `Text input` > `Customize Copilot key on keyboard` 열기
- 드롭다운에서 `Search`를 고르거나 `Custom`을 골라 원하는 앱 지정하기
- 화면 읽기 프로그램을 쓴다면 `Settings` > `Bluetooth & devices` > `Keyboard`의 `Customise Copilot key on keyboard`에서 같은 항목 열기
- 작업 표시줄 설정의 Ask Copilot 토글이 켜져 있으면 함께 끄기
- `Win + C`를 눌러 앱 대신 검색이나 지정 앱이 뜨는지 확인하기
- Pro 이상에서 키에 특정 앱을 강제하려면 `SetCopilotHardwareKey` 정책에 대상 앱의 AUMID 넣기

Copilot 키 설정에 나오는 선택지와 기본값은 계정 설정과 설치된 앱에 따라 달라질 수 있다고 Microsoft 지원 문서가 적어 두고 있다. 아무것도 선택돼 있지 않으면 `Win + C`가 아무 동작도 하지 않거나 설정을 고르라고 안내할 수 있다. Taskbar 설정에서 Copilot이 켜져 있으면 키 설정보다 그쪽이 우선하므로, 키를 바꿨는데도 Copilot이 뜬다면 작업 표시줄 쪽 토글을 먼저 확인해야 한다.

이 밖에 `SetCopilotHardwareKey` 정책은 사용자가 Copilot 키를 눌렀을 때 열 앱을 AUMID(Windows가 앱을 구분하는 식별자)로 지정한다. 위치는 `User Configuration` > `Administrative Templates` > `Windows Components` > `Windows Copilot`이고, 레지스트리 값은 `SOFTWARE\Policies\Microsoft\Windows\CopilotKey`다. 이 정책을 설정하지 않으면 해당 국가·지역에서 Copilot을 쓸 수 있을 때 Copilot이 열린다.

### Recall 끄기 또는 기능 제거하기

- Copilot+ PC인지 먼저 확인하기 (40 TOPS NPU(신경망 처리 장치), 16GB 램, 8 논리 프로세서, 256GB 저장 공간)
- `Settings` > `Privacy & security` > `Recall & snapshots` 열기
- `Save snapshots` 토글 끄기 (변경 시 Windows Hello 인증)
- 저장된 스냅샷이 남아 있으면 같은 화면에서 삭제하기
- 기능을 완전히 빼려면 `Turn Windows features on or off`에서 Recall 선택 해제하기
- 또는 관리자 PowerShell에서 `Disable-WindowsOptionalFeature -Online -FeatureName "Recall" -Remove` 실행하고 재부팅하기
- Pro 이상에서 정책으로 막으려면 `Allow Recall to be enabled` 정책을 `Disabled`로 설정하기
- 스냅샷 저장만 막고 싶다면 `Turn off saving snapshots for use with Recall` 정책을 `Enabled`로 설정하기

Recall은 스냅샷 저장을 허용할 때 위의 하드웨어 요건을 갖춘 Copilot+ PC여야 하고, 50GB 이상의 여유 공간이 있어야 한다. 남은 공간이 25GB 아래로 떨어지면 저장이 자동으로 일시 중지된다. 기기 암호화나 BitLocker가 켜져 있어야 하고, Windows Hello에 얼굴 인식이나 지문 중 적어도 하나의 생체 인증을 등록해야 실행할 수 있다.

정책 이름은 `AllowRecallEnablement`와 `DisableAIDataAnalysis`이고, 그룹 정책 편집기에서는 `Computer Configuration` > `Administrative Templates` > `Windows Components` > `Windows AI` 아래에 있다. `Allow Recall to be enabled`를 `Disabled`로 두면 Recall 구성 요소가 비활성 상태가 되고 비트까지 기기에서 제거되며, 저장돼 있던 스냅샷은 삭제되고 재시작이 필요하다. `Turn off saving snapshots for use with Recall`을 `Enabled`로 두면 새 스냅샷 저장을 막고 이미 저장된 스냅샷도 삭제한다. 반대로 이 정책을 `Disabled`로 두면 사용자가 스냅샷 저장 여부를 고를 수 있게 된다.

[여기에 직접 써 본 2줄 메모를 넣어 주세요]

### Click to Do 끄기

- `Settings` > `Privacy & security` > `Click to Do` 열기
- `Click to Do` 설정을 `Off`로 바꾸기
- 일부 동작만 막고 싶다면 `Settings` > `Apps` > `Actions` 열기
- Bing 시각 검색이나 사진 배경 흐리게·지우기 같은 개별 액션 토글 끄기
- Snipping Tool 메뉴에 남는 Click to Do 항목을 눌렀을 때 `Couldn't open Click to Do` 오류가 나는지 확인하기
- Pro 이상에서 정책으로 막으려면 `Disable Click to Do` 정책을 `Enabled`로 설정하기
- 정책 경로는 `Computer Configuration` 또는 `User Configuration` > `Administrative Templates` > `Windows Components` > `Windows AI` 열기
- Recall 안에서 열리는 Click to Do는 Recall 화면 아래쪽에서 따로 끄기

Click to Do는 Copilot+ PC에서 기본으로 켜져 있고 기능 자체는 제거할 수 없다. `Off`로 바꾸면 `Win + 클릭`, `Win + Q`, 터치 화면의 오른쪽 스와이프로 열리지 않는다. 다만 Snipping Tool처럼 다른 위치에 열기 항목이 남아 있을 수 있고, 누르면 오류만 뜬다. 개별 액션은 `Settings` > `Apps` > `Actions`에서 끌 수 있는데, Microsoft Learn 문서는 사용자가 원하지 않는 액션을 이 화면에서 끄라고 안내한다.

Click to Do는 화면의 글자와 이미지를 식별할 뿐 내용 자체를 분석하지는 않으며, 최소화된 앱처럼 화면에 없는 내용은 다루지 않는다. 다른 앱으로 정보를 보내면 그 전달이 끝날 때까지 `C:\Users\{사용자 이름}\AppData\Local\Temp`에 임시 파일을 만들지만 오래 보관하지는 않는다. 지능형 텍스트 액션은 현재 영어에서 전체가 제공되고 프랑스어·스페인어에서는 일부만 제공된다.

### Edge·Notepad·Paint의 AI 끄기

Edge에서는 오른쪽 위 `…` 메뉴에서 `Settings`를 열고 `Copilot and AI`로 들어간다. 주소창에 `edge://settings/ai`를 쳐도 같은 화면이 열린다.

- `Show Copilot button in toolbar` 끄기
- `Copilot new tab page` 끄기
- `Allow Copilot to read context clues on the web` 끄기
- `On-device AI` 끄기
- Edge를 재시작하고 툴바의 Copilot 버튼이 사라졌는지 확인하기

맥락 단서를 끄면 Copilot이 현재 페이지, 페이지 제목, 열린 탭, 방문 기록을 바탕으로 답하지 않는다. 기기 안 AI를 끄면 내려받아 둔 모델 파일이 삭제되고, 설정을 켤 때까지 새 모델을 내려받지 않는다. 반대로 다시 켜면 다음에 지원 기능이 모델을 요청할 때 다시 내려받는다.

Notepad는 오른쪽 위 설정(톱니)에서 AI 기능을 끈다. Microsoft 지원 문서는 Rewrite와 Summarize를 포함한 AI 기능을 쓰지 않으려면 Notepad 설정에서 끌 수 있다고 안내한다. 다만 문서 기준으로 Notepad의 AI 기능은 현재 Windows Insider Canary·Dev 채널용이고, Microsoft 계정으로 로그인해야 쓸 수 있는 클라우드 기반 기능이다. 로그인하지 않으면 애초에 쓸 수 없으니, 로그인해서 쓰는 사람만 설정에서 한 번 더 꺼 두면 된다.

Paint의 Cocreator, Image Creator, 생성형 채우기는 공식 문서에 앱 안의 끄기 스위치가 안내돼 있지 않다. 대신 정책으로 막는다. `gpedit.msc`를 실행해 `Computer Configuration` > `Administrative Templates` > `Windows Components` > `Paint`로 가서 `Disable Cocreator`, `Disable Image Creator`, `Disable generative fill`을 각각 `Enabled`로 바꾸면 된다. 이 세 정책이 지원된다고 명시된 에디션은 Pro·Enterprise·Education·IoT Enterprise이고, Home에는 그룹 정책 편집기가 들어 있지 않다. 정책 문서에 적힌 레지스트리 키는 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Paint`이고 값 이름은 `DisableCocreator`, `DisableImageCreator`, `DisableGenerativeFill`이다. 설정한 뒤 Paint를 다시 열어 Copilot 메뉴에서 해당 항목이 빠졌는지 확인하면 된다.

### Pro·Enterprise에서 정책으로 고정하기

- `gpedit.msc` 실행해 `Administrative Templates` 열기
- `Turn off Windows Copilot` 항목은 deprecated 상태이므로 주 수단으로 삼지 않기
- Enterprise·Education·IoT Enterprise에서는 `RemoveMicrosoftCopilotApp` 정책을 `Enabled`로 설정하기
- Recall은 `Allow Recall to be enabled`와 `Turn off saving snapshots for use with Recall`을 함께 설정하기
- Click to Do는 `Disable Click to Do` 정책으로 막기
- Paint는 `Disable Cocreator`, `Disable generative fill`, `Disable Image Creator` 세 정책으로 막기
- Intune 같은 MDM을 쓴다면 `./Device/Vendor/MSFT/Policy/Config/WindowsAI/...` CSP(기기 관리용 정책 설정 경로)로 같은 항목 적용하기

`TurnOffWindowsCopilot`는 Windows 10·11에서 쓸 수 있는 오래된 정책으로, 켜면 작업 표시줄의 Copilot 아이콘이 사라지고 사용자가 Copilot을 쓰지 못한다. 그러나 Learn 문서는 이 정책이 deprecated(지원 중단 예정)이며 향후 릴리스에서 제거될 수 있다고 표시하고, 새 Copilot 환경에는 적용되지 않는다고 못 박는다.

`RemoveMicrosoftCopilotApp`은 조건에 맞는 기기에서 Microsoft Copilot 앱을 제거하는 정책이다. Microsoft 365 Copilot과 Microsoft Copilot이 둘 다 설치돼 있고, 사용자가 직접 설치한 것이 아니며, 최근 28일 동안 실행한 적이 없는 경우에만 적용된다. 정책을 켜면 앱이 제거되지만 사용자가 원하면 다시 설치할 수 있다. 지원 에디션 표에는 Enterprise·Education·IoT Enterprise만 체크돼 있고 Pro는 빠져 있지만, 같은 문서의 본문에는 Professional이 언급돼 있어 표기와 본문이 어긋난다. 조직에서 적용한다면 대상 빌드에서 먼저 시험해 보는 편이 좋다.

### 적용 결과 확인하기

- `Settings` > `Apps` > `Installed apps`에서 Copilot이 사라졌는지 보기
- Copilot 키와 `Win + C`를 눌러 검색이나 지정 앱이 뜨는지 확인하기
- `Settings` > `Privacy & security` > `Recall & snapshots`에서 Save snapshots가 꺼져 있고 알림 영역의 Recall 아이콘이 없는지 확인하기
- `Win + Q`와 `Win + 클릭`으로 Click to Do가 열리지 않는지 확인하기
- Edge 툴바의 Copilot 버튼, Notepad의 Copilot 메뉴, Paint의 Copilot 메뉴가 사라졌는지 확인하기

## 적용 시 주의할 점

가장 큰 함정은 모든 AI 기능을 한 번에 끄는 공식 스위치가 없다는 점과, Copilot을 막는 옛 정책이 새 Copilot 앱에는 제대로 먹지 않는다는 점이다. 여기에 더해 기능마다 적용 범위와 에디션 제한이 달라서, 하나를 껐다고 나머지가 같이 꺼지지 않는다.

- **마스터 스위치는 없다.** 2026년 11월 14일 Microsoft Q&A에서 Microsoft 외부 스태프로 답한 Thomas4-N은 Windows 11에서 모든 AI 기능을 끄는 Microsoft 지원 마스터 스위치나 레지스트리 설정이 없다고 밝혔다. 앞서 언급된 Turn off Windows Copilot 정책도 새 독립형 Copilot 앱을 제대로 제어하지 못하며, 모든 AI 기능은 아직 개별적으로 관리해야 한다고 적었다. 보편적 옵트아웃은 Microsoft가 그런 기능을 도입해야 가능하다는 설명도 붙였다.
- **TurnOffWindowsCopilot는 deprecated다.** Learn 문서는 이 정책이 지원 중단 예정이며 향후 릴리스에서 제거될 수 있다고 표시한다. 새 Copilot 환경에는 적용되지 않고, 업그레이드 시나리오에서 Copilot 패널이 들어 있던 이미지로부터 Copilot 앱이 설치되는 것을 막는 용도도 겸한다. 이 정책 하나만 켜 두고 Copilot이 꺼졌다고 판단하면 안 된다.
- **Snipping Tool에는 버튼이 남는다.** Click to Do를 꺼도 Snipping Tool 같은 다른 위치에 열기 항목이 남을 수 있고, 누르면 `Couldn't open Click to Do` 오류가 뜬다. 오류가 보인다고 설정이 안 먹은 것이 아니므로 `Settings` > `Privacy & security` > `Click to Do`가 `Off`인지로 확인해야 한다.
- **Recall은 원래 옵트인이다.** 스냅샷 저장은 사용자가 동의하기 전까지 꺼져 있고, 동의하지 않으면 저장되지 않는다. 관리 장치에서는 기본적으로 비활성·제거 상태다. 다만 Copilot+ PC에서는 Recall 아이콘이 작업 표시줄에 고정돼 보일 수 있으니, 아이콘이 보인다는 이유만으로 스냅샷이 저장되고 있다고 단정하지 말고 설정 화면에서 Save snapshots 상태를 직접 확인하는 편이 좋다.
- **제거해도 다시 설치될 수 있다.** `RemoveMicrosoftCopilotApp` 정책은 조건에 맞는 기기의 Copilot 앱을 제거하지만 사용자가 원하면 다시 설치할 수 있다. Copilot 앱을 지워도 Edge·Notepad·Paint 안의 AI 기능은 따로 남는다는 점도 기억해야 한다.
- **업데이트 뒤에는 다시 확인해야 한다.** WindowsAI 정책 문서는 이 CSP의 일부 설정이 Insider Preview 빌드용이며 변경될 수 있다고 경고한다. Recall도 preview 상태이고, Notepad의 AI 기능은 문서상 Windows Insider Canary·Dev 채널용이다. 기능 업데이트로 설정 화면이나 정책이 바뀌면 꺼 둔 토글이나 항목이 초기화되거나 다시 켜질 수 있으므로, 큰 업데이트 뒤에는 설정 위치와 항목 이름, 정책 적용 여부를 다시 확인하는 편이 안전하다.
- **에디션과 빌드 차이를 확인해야 한다.** 그룹 정책 편집기는 Pro·Enterprise·Education 등에 들어 있고 Home에는 없다. 정책마다 지원 에디션이 다르고, `RemoveMicrosoftCopilotApp`처럼 지원 에디션 표와 본문이 서로 어긋나는 항목도 있다. 회사·학교 기기라면 IT 관리자가 정한 정책이 개인 설정보다 우선할 수 있다.

## Q&A

본문에서 다루지 않은 에디션별 레지스트리, Recall 내부의 Click to Do, PowerShell 제거 명령의 되돌리기, Copilot 키가 단축키 조합으로 동작하는 문제만 따로 모았다.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Windows 11 Home인데 그룹 정책 편집기가 없다. 정책 항목은 어떻게 써야 하나</span></summary>
    <div class="qa-a"><p>Home에는 <code>gpedit.msc</code>가 없어서 관리 템플릿을 열 수 없다. 대신 Recall·Click to Do·Copilot 키는 설정 화면의 토글로 끌 수 있고, Copilot 앱은 <code>Installed apps</code>에서 제거하면 된다. <a href="https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai">WindowsAI 정책 문서</a>의 지원 에디션 표를 보면 <code>DisableClickToDo</code>, <code>DisableCocreator</code>, <code>DisableGenerativeFill</code>, <code>DisableImageCreator</code>, <code>AllowRecallEnablement</code>는 Pro·Enterprise·Education·IoT Enterprise에 체크돼 있고, <code>RemoveMicrosoftCopilotApp</code>은 Enterprise·Education·IoT Enterprise만 체크돼 있다. Home은 어느 쪽에도 들어 있지 않아서, 같은 레지스트리 값을 직접 넣는 방법은 문서상 보장되지 않는다.</p><p>그래도 Paint 쪽 정책의 레지스트리 위치는 문서에 적혀 있다. <code>HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Paint</code> 아래에 <code>DisableCocreator</code>, <code>DisableImageCreator</code>, <code>DisableGenerativeFill</code> DWORD 값을 두고 1로 설정하는 방식이다. Home에서 이 값을 넣어도 정책이 반영되는지는 빌드마다 다를 수 있으니 반드시 Paint를 다시 열어 확인해야 한다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Recall 안의 Click to Do는 메인 Click to Do를 꺼도 왜 계속 보이나</span></summary>
    <div class="qa-a"><p><a href="https://learn.microsoft.com/en-us/windows/client-management/manage-click-to-do">Manage Click to Do</a> 문서는 <code>DisableClickToDo</code> 정책이 Recall 내부의 Click to Do에는 영향을 주지 않는다고 명시한다. Recall 안의 Click to Do는 저장된 스냅샷 위에서 동작하고, 스냅샷을 넘겨볼 때 자동으로 활성화된다. 그래서 메인 Click to Do 설정이나 정책으로 막아도 Recall을 열면 스냅샷 위에 계속 뜬다. 이쪽은 Recall 화면 아래쪽의 Click to Do 항목을 따로 끄거나, Recall 자체를 제거해야 함께 사라진다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">PowerShell로 Recall을 제거했다가 다시 켤 수 있나</span></summary>
    <div class="qa-a"><p>관리자 권한 PowerShell에서 <code>Disable-WindowsOptionalFeature -Online -FeatureName "Recall" -Remove</code>를 실행하면 Recall 비트가 기기에서 제거되고 재부팅이 필요하다. <a href="https://learn.microsoft.com/en-us/windows/client-management/manage-recall">Manage Recall</a> 문서에는 반대로 다시 켜는 <code>Enable-WindowsOptionalFeature -Online -FeatureName "Recall"</code> 명령도 함께 안내돼 있다. 다만 이 명령은 IT 관리자가 Allow Recall 정책을 켜 둔 관리 장치를 전제로 설명된 것이고, Recall 지원 문서는 설정의 <code>Turn Windows features on or off</code>에서 Recall 선택을 해제하는 방법도 안내한다. 정책으로 <code>Allow Recall to be enabled</code>를 끄면 기존 스냅샷이 삭제되고 재시작 뒤 비트까지 제거된다.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Copilot 키를 PowerToys로 바꾸려는데 'Remap a key'에서 Copilot 키가 안 잡히는 이유는 무엇인가</span></summary>
    <div class="qa-a"><p>Copilot 키는 별도의 물리 키 코드를 쓰지 않고 <code>Win(Left) + Shift(Left) + F23</code> 단축키 조합을 보내는 방식이라, 키 하나를 바꾸는 <code>Remap a key</code>에는 잡히지 않는다. Microsoft Q&A의 Microsoft 외부 스태프 답변은 PowerToys Keyboard Manager에서 <code>Remap a shortcut</code>을 고르고 단축키를 <code>Win(Left) + Shift(Left) + F23</code>으로 지정한 뒤 <code>Exact Match</code>를 켜라고 안내한다. 이렇게 하면 Copilot 키를 Ctrl 같은 다른 키로 바꿔 쓸 수 있다.</p><p>PowerToys 대신 설정의 <code>Customize Copilot key on keyboard</code>에서 제공하는 검색·다른 앱 선택을 쓰는 편이 확실하고, 기업·학교 지급 기기라면 관리자가 <code>SetCopilotHardwareKey</code> 정책으로 키 동작을 고정해 두었을 수 있다.</p></div>
  </details>
</div>
