---
title: "옵시디언에 Ollama 로컬 AI 연결하기: 노트 요약·질문·검색을 Notion AI와 비교"
date: 2026-12-16 18:00:00 +0900
categories: [AI 도구, 실무 활용]
tags: [옵시디언, Ollama, 로컬AI, NotionAI, 개인정보보호]
description: "옵시디언에 Ollama와 임베딩 모델을 붙여 노트를 외부 전송 없이 요약하고 볼트 전체에 질문하는 순서를 Notion AI와 비교해 정리해보았다."
image:
  path: /assets/img/posts/2026-12-16-obsidian-local-ai-cover.jpg
  alt: "노트 더미와 보랏빛 결정, 칩, 채팅창이 한 패널 안에서 연결되고 바깥 클라우드와는 선이 끊긴 모습을 그린 에디토리얼 일러스트"
toc: true
lang: ko
translation_key: obsidian-local-ai
---

노트 내용을 외부 서버로 보내지 않고 AI로 요약하고 질문하려면 옵시디언에 Ollama(오라마, 내 컴퓨터에서 언어 모델을 돌리는 실행 프로그램)를 붙이면 된다. 노트와 모델이 전부 내 PC 안에서 움직인다.

| 구분 | Notion AI | 옵시디언 + Ollama |
| --- | --- | --- |
| 노트 저장 | 클라우드 워크스페이스 | 내 PC 볼트 |
| AI 실행 | 외부 모델 서버 | 내 컴퓨터 GPU |
| 데이터 전송 | 요청 시 전송 | 외부 전송 없음 |
| 검색 색인 | 클라우드 벡터DB | 로컬 임베딩 색인 |
| 준비 난이도 | 가입 즉시 | 플러그인 설정 필요 |
| 인터넷 없이 | 사용 불가 | 요약·질의 가능 |
| 모바일 | 앱에서 바로 | PC 서버 연결 필요 |

Notion AI는 워크스페이스 페이지를 색인으로 만들고, 질문이 들어오면 임베딩(Embedding, 문장 뜻을 숫자 좌표로 바꾼 것)이 가까운 페이지를 추려 외부 대규모 언어 모델에 넘긴다. 데이터는 클라우드로 나간다. Notion 공식 문서는 기본 설정에서 학습에 쓰지 않고, Free·Plus·Business 요금제에서는 AI 제공자가 데이터를 30일 이하로 보관한 뒤 지운다고 밝힌다. 반대로 Ollama는 기본값으로 `127.0.0.1`의 11434 포트(컴퓨터 안에서 프로그램을 구분하는 번호)에만 요청을 받는다. 로컬 요청에는 API 키가 없다. 프롬프트와 응답은 ollama.com으로 돌아가지 않고, `OLLAMA_NO_CLOUD=1`로 클라우드 기능도 끈다. Notion AI도 편리하다. 데이터 통제가 우선이면 로컬이 답이다.

## 무엇을 할 수 있나

일기·강의록·업무 메모를 외부로 보내지 않고 요약하고, 볼트 전체에 질문하고, 흩어진 기록을 잇는 일을 옵시디언 창 안에서 끝낼 수 있다. 외부 전송은 없다. 옵시디언은 마크다운 파일을 내 폴더에 그대로 두는 앱이고, 볼트(Vault, 옵시디언이 읽는 노트 폴더)의 모든 글이 내 디스크에만 있다. 인터넷을 끊어도 돌아간다. Ollama가 이 PC의 CPU나 GPU로 로컬 LLM(내 컴퓨터에서 직접 돌리는 언어 모델)을 실행하니, 민감한 메모도 외부 API 없이 다룬다.

노트 전체 질문은 RAG(검색 증강 생성, 질문과 관련된 노트 조각을 먼저 찾아 근거로 붙여 답하는 방식)로 돌아간다. 노트를 잘게 나눠 임베딩으로 색인해 두고, 질문이 오면 뜻이 가까운 조각을 골라 모델에 넘긴다. 색인 파일도 내 PC에만 남는다.

커뮤니티 디렉터리의 대표 주자는 Local LLM Hub다. 이 플러그인은 Ollama 같은 로컬 서버에 붙어 로컬 임베딩 RAG, 파일 암호화, 편집 이력, 워크플로 자동화를 한데 묶었다. 채팅 기록은 볼트 안 마크다운 파일로 저장되고 RAG 색인은 로컬 작업 폴더에 남는다. 채팅에서 `@` 멘션으로 노트를 부르고 PDF 글자층과 이미지까지 첨부해 후속 질문을 이어갈 수 있다. 사이드바 채팅은 Ollama Notes Chat을 고른다. 현재 노트, 선택 영역, 연결 노트, 폴더, 볼트 검색 조각 중 문맥을 고르고 답의 `[[Note#Heading]]` 인용으로 원문을 연다. 가벼운 문장 다듬기용 Ollama 플러그인은 3년 전에 업데이트가 멈췄다.

아침에는 일기와 강의록을 요약해 데일리 노트에 붙이고, 시험 전에는 과목 폴더를 RAG로 검색해 개념을 인용과 함께 따라간다.

## 구체적인 실행 방법과 순서

Ollama 설치, 모델 내려받기, 옵시디언 플러그인 연결, 임베딩 색인 만들기 순서로 진행하면 하루 안에 내 노트 질의까지 돌려볼 수 있다.

### Ollama 설치하고 모델 내려받기

먼저 PC에서 모델 서버를 띄운다.

- `ollama.com/download`에서 운영체제에 맞는 Ollama 설치 파일 내려받아 설치하기
- Linux는 터미널에 `ollama serve`를 입력하고, macOS와 Windows는 앱을 열어 서버 띄우기
- `ollama pull gemma4:e2b`로 7.2GB 첫 모델 내려받기
- `ollama ps`로 GPU 사용 여부 확인하기
- `ollama pull nomic-embed-text`로 274MB 임베딩 전용 모델 내려받기
- `~/.ollama/server.json`에 `disable_ollama_cloud: true`를 넣거나 `OLLAMA_NO_CLOUD=1`을 설정하고 재시작해 클라우드 기능 끄기

로컬 서버 주소는 `http://localhost:11434`로 잡힌다. 로컬 요청에는 API 키가 필요 없다. 기본 API는 `http://localhost:11434/api`이고, OpenAI 규격을 따르는 앱은 `http://localhost:11434/v1`을 대신 넣어 둔다. VRAM이 모자라면 시스템 RAM으로 돌지만 느려진다. Ollama 공식 문서가 첫 모델로 권하는 `gemma4:e2b`는 8GB VRAM(그래픽 메모리)이나 Mac 통합 메모리를 권장한다.

### 옵시디언에 로컬 AI 플러그인 붙이기

옵시디언은 기본이 제한 모드(Restricted Mode)라 커뮤니티 플러그인을 켜야 설치할 수 있다.

- 설정에서 Community plugins를 열고 Turn on community plugins 누르기
- Browse에서 `Local LLM Hub` 검색·설치·활성화하기
- 오른쪽 사이드바에서 노트와 대화하는 형태가 좋으면 `Ollama Notes Chat` 설치하기
- 웹 검색을 곁들이려면 `Local Ollama with Web Search` 설치하기
- Ollama 주소 `http://localhost:11434`를 넣고 Test 버튼을 눌러 연결 확인하기

`Ollama Notes Chat`은 Base URL에 로컬 주소를 넣고 Test를 눌러 `Connected — N models available`가 뜨면 연결된다. `Local LLM Hub`는 Ollama 외에 LM Studio, vLLM, AnythingLLM도 붙인다.

### 임베딩 모델 연결하고 RAG 색인 만들기

RAG 색인을 만들면 볼트 전체 질문이 열리고 노트가 바뀌어도 자동으로 최신 상태를 따라간다.

- 플러그인 설정의 Retrieval 또는 RAG에서 임베딩 모델로 `nomic-embed-text` 고르기
- `Reindex vault`를 누르거나 `rag-sync` 노드로 색인 만들기
- 검색 범위나 색인 폴더를 정해 민감한 노트 빼기
- `Local LLM Hub`의 Hybrid search로 BM25와 벡터 검색 함께 쓰기

색인은 `.obsidian/plugins/ollama-notes-chat/index.json`에 저장된다. 임베딩 모델을 바꾸면 색인이 무효화되고 질문에도 같은 모델을 써야 한다.

### 노트 요약과 볼트 질의 실행하기

색인이 끝나면 노트 요약과 볼트 질의를 채팅창에서 바로 처리하고, 답의 인용 링크로 원문을 확인한다.

- 채팅 아이콘을 눌러 오른쪽 사이드바 채팅 열기
- 요약할 노트를 열거나 문장을 선택하고 컨텍스트에서 현재 노트·선택 영역·연결 노트 고르기
- 볼트 전체 질문은 컨텍스트를 Retrieved passages로 바꿔 질문 입력하기
- 답 아래 `[[Note#Heading]]` 인용 링크로 원문 열기
- 대화를 마크다운 파일로 저장하거나 현재 노트 커서에 답 붙여넣기
- `Local LLM Hub`에서는 `@` 멘션으로 노트를 부르고 필요하면 Vault tools를 Read only로 제한하기
- `ollama ps`로 모델이 GPU에 남았는지 확인하고 `ollama stop`으로 메모리 비우기

컨텍스트 모드는 현재 노트, 선택 영역, 한 홉 연결 노트, 폴더, 볼트 검색 조각, 문맥 없음 중에 고른다. 슬래시 명령으로 요약·확장·다듬기를 돌릴 수 있다.

### 워크플로로 요약과 색인 자동화하기

버튼을 매번 누르기 싫으면 `Local LLM Hub`의 이벤트 트리거로 시작 시 색인을 맞춘다.

- Workflow 탭에서 새 워크플로에 `rag-sync` 노드 붙이기
- Event triggers에서 Startup이나 파일 생성·수정·이름 변경 켜기
- History에서 입력·출력·걸린 시간 확인하기

워크플로 노드는 23종이고 RAG 동기화 노드도 있다. 노트가 바뀔 때 이벤트를 걸면 색인이 뒤처지지 않고 실행 기록에서 실패 단계를 고칠 수 있다.

## 적용 시 주의할 점

로컬 AI는 데이터가 밖으로 안 나가는 대신 PC 자원과 모델 한국어 실력, 기기 간 동기화 제약을 떠안는다. 모델을 키울수록 메모리가 빨리 동난다. Ollama 공식 문서는 `gemma4:e2b`에 8GB VRAM을 권장하고, 컨텍스트 길이(한 번에 읽는 글자 분량)는 VRAM 24GiB 미만이면 4k, 24~48GiB면 32k, 48GiB 이상이면 256k로 잡는다. `OLLAMA_CONTEXT_LENGTH`나 `num_ctx`로 늘리면 메모리도 더 든다. 모델은 기본 5분간 메모리에 남고, `ollama ps`로 `100% GPU`인지 `100% CPU`인지 확인한다. 끝나면 `ollama stop`으로 비운다.

한국어 모델은 이름이나 크기만 보고 고르지 않는다. 커뮤니티 플러그인 설명들은 7B·8B급이 12B급보다 환각이 잦다고 적고, `Local LLM Hub`는 도구 호출 모델로 Qwen, Llama 3.1, Mistral을 꼽는다. 강의록과 한국어 질의를 실제 노트로 시험해 고르고, 임베딩 모델은 색인과 질문에 같은 것을 쓴다.

휴대폰에서 옵시디언을 써도 Ollama 모델은 내 PC에만 있다. 노트는 기기에 마크다운 파일로 저장되고, Obsidian Sync나 Git으로 동기화한다. `Ollama Notes Chat`과 Ollama 플러그인은 데스크톱 전용이고, Local Ollama with Web Search만 모바일을 지원한다. 같은 와이파이의 다른 기기에서 PC의 Ollama를 쓰려면 `OLLAMA_HOST=0.0.0.0:11434`와 `OLLAMA_ORIGINS=app://obsidian.md`를 설정한 뒤 재시작한다. `OLLAMA_ORIGINS=*`는 제한이 느슨하다. LAN에 열린 PC에서는 `app://obsidian.md`만 허용하고 인증 없는 서버를 터널로 인터넷에 노출하지 않는다. 모델 파일은 동기화되지 않으니 다른 기기에서는 서버와 색인을 따로 설정해야 한다. 모바일만 쓴다면 요약을 노트로 저장해 동기화한다.

커뮤니티 플러그인 보안도 따져야 한다. Obsidian 공식 보안 문서는 플러그인이 권한을 세밀하게 제한하지 못해 파일 접근, 인터넷 연결, 프로그램 설치가 가능하다고 경고한다. 자동 검사와 Scorecard가 있어도 인터넷 접근 항목은 직접 본다. 웹 검색 플러그인은 DuckDuckGo로 질의를 보낸다. 민감한 노트에서는 웹 검색을 끄고 `OLLAMA_NO_CLOUD=1`과 Read only 볼트 도구로 범위를 좁힌다. Notion AI도 기본 학습 미사용, 30일 이하 보관, TLS 1.2 이상 암호화를 공식 문서에서 확인할 수 있다. 기기 간 협업이 중요하면 클라우드를, 노트 위치 통제가 중요하면 로컬을 고른다.
