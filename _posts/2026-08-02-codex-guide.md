---
title: "Codex 처음 써보기: Claude Code와 뭐가 다를까"
description: "OpenAI Codex 사용법. 설치와 로그인, AGENTS.md, 승인 단계와 샌드박스, codex exec, 그리고 Claude Code와의 차이까지 정리했어요."
date: 2026-08-02 21:00:00 +0900
categories: [AI 활용법]
tags: [ai, codex, openai, cli, 사용법]
mermaid: true
---

[지난 글](/posts/claude-code-guide/)에서 Claude Code를 써봤으니, 오늘은 OpenAI의 코딩 에이전트 **Codex** 차례예요.

<span class="emo emo-side doubt"></span>"ChatGPT 쓰고 있는데, Codex도 따로 돈 내야 해?"
"Claude Code랑 뭐가 달라?"

하나씩 볼게요.

## Codex는 어디서 쓸 수 있어요? <span class="emo professor"></span>

Codex는 쓰는 곳이 여러 군데예요.

| 어디서 | 어떤 느낌 |
|---|---|
| **터미널 (Codex CLI)** | 내 컴퓨터 폴더에서 바로 일 시키기 |
| **편집기 확장** | VS Code 같은 편집기 옆 창에서 |
| **웹 (클라우드)** | 저장소를 연결해 두고, 클라우드에서 작업시키기 |

ChatGPT 유료 요금제 계정으로 로그인해서 쓸 수 있어요. (요금제별 사용량은 공식 안내를 확인하세요.)
오늘은 **터미널 버전** 위주로 볼게요.

![Codex CLI 실행 화면](/assets/img/posts/codex-guide/01-codex-cli-splash.png){: width="720" .shadow }
_Codex CLI 화면. 왼쪽에서 부탁하고 고친 내용을 보고, 오른쪽에서 만든 문서를 바로 읽어요. (출처: [openai/codex](https://github.com/openai/codex), Apache-2.0)_

## 1. 설치하고 시작하기 ⚙️

```bash
# Node.js가 설치되어 있다면
npm install -g @openai/codex

cd my-first-app
codex
```

처음 실행하면 **ChatGPT 계정으로 로그인**할지 물어봐요. 로그인하면 바로 쓸 수 있어요.

## 2. 첫 부탁 해보기

```text
> 이 폴더에 간단한 가계부 웹페이지 만들어줘.
  수입/지출을 입력하면 합계가 보이게.
```

Codex도 파일을 만들고, 명령을 실행하고, 결과를 확인해요.
화면 구성은 다르지만 흐름은 Claude Code와 거의 같아요.

## 3. 알아두면 좋은 것들 🔑

<span class="emo emo-side-left peace"></span>**① 프로젝트 규칙 파일은 `AGENTS.md`**
Claude Code의 `CLAUDE.md` 역할을 Codex에선 **`AGENTS.md`**가 해요. 폴더에 두면 시작할 때 읽어요.
두 도구를 같이 쓴다면 **공통 규칙은 `AGENTS.md`에** 적고, `CLAUDE.md`에서 그걸 참고하게 하면 관리가 편해요.

```markdown
# 작업 규칙
- 설명은 한국어로 해줘
- 새 라이브러리를 설치하기 전에 먼저 물어봐줘
- 수정이 끝나면 `npm test`를 돌려서 결과를 알려줘
```
{: file="AGENTS.md" }

위 내용은 예시예요. 자주 하는 부탁부터 몇 줄 적어 보세요.

**② 승인(권한) 수준 고르기**
Codex는 **얼마나 알아서 할지**를 단계로 정할 수 있어요. 대략 이런 느낌이에요.
- 읽기만 하고 제안
- 폴더 안에서는 알아서 수정·실행, 바깥은 물어보기
- 거의 다 알아서 (익숙해진 다음에!)

슬래시 명령으로 바꿀 수 있는데, 이름은 버전에 따라 조금씩 달라서 `/`를 쳐서 목록을 확인하세요.

**③ 샌드박스**
Codex는 기본적으로 **작업 폴더 밖이나 네트워크 접근을 제한한 상자(샌드박스)** 안에서 명령을 실행해요. 실수해도 피해 범위가 작아요.

상자의 크기는 시작할 때 `--sandbox` 옵션으로 고를 수도 있어요.

```bash
# 최신 사용법은 공식 문서 확인
codex --sandbox read-only        # 읽기만, 고치지 않기
codex --sandbox workspace-write  # 작업 폴더 안에서만 고치기
```

**④ 한 번에 시키고 끝내기: `codex exec`**
대화 없이 일 하나만 시키고 결과를 받을 수도 있어요.

```bash
codex exec "README.md를 읽고 설치 방법이 빠진 부분을 알려줘"
```

스크립트나 자동화에 넣기 좋아요.

## 4. Claude Code와 비교하면? ⚖️

| | Claude Code | Codex |
|---|---|---|
| 회사 | Anthropic | OpenAI |
| 규칙 파일 | `CLAUDE.md` | `AGENTS.md` |
| 로그인 | Claude 요금제 | ChatGPT 요금제 |
| 확장 기능 | 스킬, 서브에이전트, 훅, 플러그인이 풍부 | 샌드박스·클라우드 작업이 기본 내장 |
| 쓰는 곳 | 터미널, 편집기, 데스크톱, 웹 | 터미널, 편집기, 웹 |

<span class="emo emo-big inspector"></span>둘 중 **누가 더 낫다**보다는 **성격이 조금 달라요.**
제 경우엔 둘 다 써요. 한쪽이 만든 코드를 **다른 쪽에게 리뷰**시키면, 같은 AI가 스스로 검토할 때보다 놓친 걸 더 잘 찾아요. 서로 다른 눈으로 보는 거죠. 👀

```mermaid
flowchart LR
  A[Claude Code가 작성] --> B[Codex가 리뷰]
  B --> C[지적받은 곳 고치기]
  C --> D[직접 실행해서 확인]
```
_서로 다른 AI에게 만들기와 리뷰를 나눠 맡기는 흐름이에요. 반대로 맡겨도 돼요._

## 5. 조심할 것 ⚠️

- 처음엔 **연습용 폴더**에서, **가장 조심스러운 승인 단계**로 시작하기
- **git으로 저장**해 두고 시작하기
- AI가 "다 됐어요"라고 해도 **직접 실행해서 확인**하기
- 비밀번호, API 키가 든 파일은 맡기지 않기

## 한 줄 정리

> Codex는 ChatGPT 계정으로 쓰는 코딩 에이전트예요. `AGENTS.md`로 규칙을 주고, **승인 단계와 샌드박스**로 안전하게 시작하세요.

Claude Code와 Codex, 둘 다 써보고 손에 맞는 쪽을 고르면 돼요. 아니면 둘 다 쓰거나요. 😄

## 함께 읽으면 좋은 글

- [Claude Code 처음 써보기: 설치부터 잘 쓰는 습관까지](/posts/claude-code-guide/)
- [Claude vs Claude Code, ChatGPT vs Codex? 그리고 CLI가 대체 뭐예요](/posts/claude-code-codex-cli/)
