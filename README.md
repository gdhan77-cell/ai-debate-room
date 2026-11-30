# AI 대장 단톡방 · 토론실

클로드 대장, 연과장, 챗주임, 퍼대리, 제미니 팀원 다섯 명이 한 방에서 3라운드로 토론하고
최종 답변 초안과 매뉴얼(.md)을 만들어 주는 단일 HTML 웹앱입니다.

- 주소: https://gdhan77-cell.github.io/ai-debate-room/
- 대화창 아래 **📎 파일 첨부 (TXT·DOCX)** 버튼으로 원고·자료를 올리면 AI들이 그 내용까지 읽고 토론합니다.
- API 키는 브라우저(localStorage)에만 저장되고, 대화할 때 해당 회사 서버로만 전송됩니다.
  이 저장소에는 키·개인정보가 들어 있지 않습니다.
- 키 없이도 [▶ 데모 시연해 보기]로 전체 흐름을 체험할 수 있습니다.

## 파일 구성

- `index.html` — 앱 전체(HTML·CSS·JS 1장)

## 직접 고칠 때

`index.html` 하나만 수정해 커밋·푸시하면 몇 분 뒤 GitHub Pages에 반영됩니다.
TXT는 UTF-8을 먼저 읽고 실패하면 euc-kr로 다시 읽으며, DOCX는 브라우저 표준
`DecompressionStream('deflate-raw')`으로 `word/document.xml`만 풀어 읽습니다(외부 라이브러리 없음).

### 사용법

⚙️ 설정 → **2. 무료 AI 자동 전환**에서 [이 앱에서 무료 AI 자동 전환 사용]을 켜고, 아래 [무료 AI 키 풀]에 키를 추가합니다.

## 무료 AI 자동 전환 (2026-11-25 추가)

- **Gemini · Groq · OpenRouter 무료 키**를 여러 개 넣어 두면 순서대로 호출하고, 한도(HTTP 429)·키 오류·서버 오류가 나면 **다음 무료 키로 자동 전환**합니다.
- 키 묶음은 브라우저 `localStorage`의 **`han_free_ai_pool_v1`** 한 곳에 저장되어, 같은 주소(gdhan77-cell.github.io)의 다른 앱과 `free-ai-hub`가 함께 씁니다.
- 옵션 **“무료 AI가 모두 한도 초과일 때만 내 클로드 키로 자동 보완”**(기본 켜짐)을 끄면 100% 무료 AI만 순환합니다.
- 어느 AI가 답했는지 메시지·보고서·상태 표시에 작게 나옵니다.
- 클로드 기본 모델을 **`claude-sonnet-5-5`** 로 올렸습니다. `claude-sonnet-4-5`는 **2026-12-01부로 기본값·후보 목록에서 삭제**했습니다(하루 뒤 자동 재시도 목록에서도 제거). 기본 → `claude-sonnet-4-6` 순으로만 재시도합니다.

## 2026-12-01 업그레이드 — 방 · 참여자 · @지목 · 연지 작업함

- **다중 방(멀티 룸)**: 헤더 아래 방 바에서 `메인 토론방`·`한솔명리` 처럼 방을 나눕니다. `＋ 새 방`으로 추가, 활성 방의 `✎` 이름 바꾸기 · `✕` 지우기. **방마다 대화 기록이 따로 저장**됩니다(`aidj.rooms.v1` 목록 + `aidj.room.<id>.v1` 기록, 기존 `aidj.thread.v1`은 메인 방으로 자동 이전).
- **참여자 관리 · 잠깐 빼기**: 팀원 칩의 `빼기`/`부르기`, 상단 `👥` 패널에서 연지(피클)·클로드·연과장·챗GPT·퍼플렉시티·제미나이를 한눈에 켜고 끕니다(`aidj.settings.v1`의 `muted`). 클로드 대장을 빼면 다음 참여자가 대장 역할(검토·최종 정리)을 맡습니다.
- **@지목 호출**: 입력창 위 `@연지 @클로드 @연과장 @챗GPT @제미나이 @퍼플렉시티 @전체` 칩. 지목한 AI만 답하고(1회), `@연지`는 그 지시를 **작업함(구글 시트)**으로 올립니다.
- **🥒 연지 사단 작업함**: AI 말풍선의 `🥒 연지에게`, 최종 초안 카드의 `🥒 연지 작업함에 보내기`로 시트에 `pending` 등록. 상단 `🥒` 패널에서 상태·답변·상세 결과를 조회(전체/대기/진행/완료 필터).
- **짙은 밤색 다크 테마**: 🌙 토글 시 밤색 바탕·흰 글자.
- 설정 **5. 🥒 연지 작업함**에서 브리지 주소·시트 주소·토큰을 바꿀 수 있습니다(기본값 내장, 별도 설정 없이 바로 작동).

### 연동 정보(2026-12-01)

| 항목 | 값 |
|---|---|
| 작업함 시트 | `연지 AI 사단 작업함` · https://docs.google.com/spreadsheets/d/1Q2XvANmoPaQUM1F7-NDQ_g-U5f9C3gmEc-v7MlYWkGI/edit |
| 시트 탭·범위 | `Tasks` · `A1:I` (Id, Task, Status, Category, Assignee, Reply, Result, CreatedAt, UpdatedAt) |
| 브리지(Apps Script 웹앱) | https://script.google.com/macros/s/AKfycbw3GZZnJbExmLHdsbxZ59zNW-GhmryFFx-Nn3SCdlq-o5eJCMUG5qAF5PNCY5ZnA3E/exec |
| 브리지 동작 | `GET ?action=ping\|list`, `POST {action:'add'\|'update'\|'delete'\|'list'\|'ping'}` (Content-Type: text/plain) |
| 공유 토큰 | `yeonji-squad-2026` (앱·시트 내부용, 외부 공개 자료 아님) |
| Apps Script 프로젝트 | `연지 AI 사단 작업함 브리지` (scriptId `10Cmj4Mk1K9RMFwYpGrEcMu8TlaECXgPwRUqv25e5SEyBggckUuKjikcH`) · 실행: 나 · 액세스: 모든 사용자 |

브리지 소스는 이 저장소가 아니라 작업공간 `work/clasp/squad/`에 있습니다(`Code.gs`, `appsscript.json`, 배포 스크립트 `deploy.py`).
