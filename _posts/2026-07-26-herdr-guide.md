---
title: "herdr 사용법: 터미널 하나에서 AI 에이전트 여러 명 부리기"
description: "터미널 하나에서 Claude Code, Codex 같은 코딩 에이전트 여러 개를 나눠 돌리고, 누가 일하고 누가 기다리는지 한눈에 보는 herdr 사용법이에요."
date: 2026-07-26 21:20:00 +0900
categories: [개발 탐구]
tags: [herdr, ai, claude-code, codex, terminal]
mermaid: true
---

<span class="emo emo-big doubt"></span>Claude Code 한 창, Codex 한 창, 테스트 돌리는 창 하나.
에이전트를 두세 개만 같이 돌려도 터미널 탭이 금방 난장판이 돼요. 😵
게다가 **누가 일하는 중이고 누가 내 승인을 기다리는지** 탭을 하나하나 눌러봐야 알 수 있죠.

이 문제를 푸는 도구가 [herdr](https://herdr.dev)예요.
이 글은 **v0.7.5(2026년 7월 21일 릴리스)** 기준으로 정리했어요.

## herdr가 뭐예요? <span class="emo professor"></span>

공식 소개는 "agent multiplexer that lives in your terminal"이에요.
tmux 같은 **터미널 멀티플렉서**인데, **코딩 에이전트를 위해** 만들어졌어요.

- Rust로 만든 **단일 실행 파일**이라 가볍고, 쓰던 터미널(Ghostty, iTerm2 등) 안에서 돌아요
- 화면을 **Workspace > Tab > Pane** 세 단계로 나눠요
- 사이드바에서 에이전트마다 **지금 상태**를 보여줘요

![herdr 실행 화면](/assets/img/posts/herdr-screenshot.jpg)
_herdr 실행 화면. 왼쪽 사이드바에 워크스페이스와 에이전트 상태(idle, working)가 보이고, 오른쪽에 Codex와 Claude Code가 나란히 떠 있어요. (출처: [herdr 공식 저장소](https://github.com/herdrdev/herdr), Apache-2.0)_

구조는 이렇게 생각하면 쉬워요.

| 단위 | 의미 | 예시 |
|---|---|---|
| Workspace | 프로젝트 하나 | `blog`, `api-server` |
| Tab | 작업 종류별 화면 | `agents`, `logs`, `review` |
| Pane | 실제 터미널 한 칸 | Claude Code, Codex, 테스트 셸 |

## 가장 좋은 기능: 에이전트 상태 표시 🚦

사이드바에 에이전트마다 상태가 떠요.

| 상태 | 의미 |
|---|---|
| `working` | 일하는 중 |
| `blocked` | 승인이나 질문에 대한 답을 기다리는 중 |
| `done` | 끝났는데 아직 내가 안 봄 |
| `idle` | 대기 중 |

에이전트 하나가 일을 받으면 상태는 대략 이렇게 돌아요.

```mermaid
flowchart LR
  I[idle] -->|일을 맡김| W[working]
  W -->|승인·질문| B[blocked]
  B -->|내가 답함| W
  W -->|일 끝남| D[done]
  D -->|내가 확인| I
```
_에이전트 상태가 바뀌는 흐름. 내가 손댈 곳은 `blocked`와 `done` 두 군데뿐이에요._

이게 정말 편해요. 에이전트 화면을 계속 지켜볼 필요 없이, **`blocked`나 `done`이 뜬 것만** 눌러서 처리하면 되거든요.
Claude Code, Codex, OpenCode, Pi, Copilot CLI, Cursor Agent 등 여러 에이전트를 알아봐요.

## 설치

```bash
# macOS / Linux
curl -fsSL https://herdr.dev/install.sh | sh

# 또는
brew install herdr
```

설정 파일은 `~/.config/herdr/config.toml`에 있어요.

## 단축키는 이 5개만 먼저

prefix 키는 기본 `ctrl+b`예요. **누르고 뗀 다음** 아래 키를 눌러요.

| 단축키 | 동작 |
|---|---|
| `prefix` → `v` | 오른쪽으로 화면 나누기 |
| `prefix` → `-` | 아래로 화면 나누기 |
| `prefix` → `h/j/k/l` | 칸 이동 |
| `prefix` → `c` | 새 탭 |
| `prefix` → `q` | 빠져나오기 (에이전트는 계속 돌아요) |

나머지는 `prefix` → `?`로 언제든 볼 수 있어요.
마우스도 잘 돼서, 클릭으로 칸 이동, 경계 드래그로 크기 조절이 가능해요. 🖱️

## 실제로 이렇게 써요

<span class="emo emo-side peace"></span>**1. 프로젝트 폴더에서 `herdr` 실행**
워크스페이스가 자동으로 만들어져요.

**2. 에이전트 배치**
첫 칸에서 `claude`, `prefix → v`로 나눠서 `codex`, `prefix → -`로 테스트용 셸을 하나 더 열어요.

**3. 사이드바만 보면서 일하기**
`blocked`가 뜨면 가서 승인해 주고, `done`이 뜨면 결과를 확인해요.
설정 파일에 아래처럼 넣으면 **봐야 할 에이전트가 위로** 올라와요.

```toml
[ui]
agent_panel_sort = "priority"
```
{: file="~/.config/herdr/config.toml" }

**4. 같은 저장소를 병렬로 고칠 땐 worktree**

```bash
herdr worktree create --branch feat-login
```

git worktree를 별도 워크스페이스로 열어줘서, 에이전트 둘이 **같은 파일을 동시에 건드리는 사고**를 막을 수 있어요.

**5. 퇴근할 땐 `prefix → q`**
화면만 빠져나오고 에이전트는 계속 돌아요. 다음 날 `herdr`를 다시 치면 그대로 이어져요.
원격 서버에서 돌리고 싶으면 `herdr --remote <ssh-host>`도 돼요.

## 한 단계 더: 에이전트끼리 일 시키기 <span class="emo thief"></span>

v0.7.5부터는 CLI로 **에이전트를 띄우고 일을 맡길 수** 있어요.

```bash
herdr agent start reviewer --kind codex --pane w1:p2
herdr agent prompt reviewer "Review the current diff" --wait
herdr agent read reviewer --source recent-unwrapped --lines 120
```

예를 들어 Claude Code가 구현하고, **다른 모델(Codex)한테 리뷰**를 맡기는 식이죠.
같은 모델끼리 리뷰하면 같은 실수를 놓치기 쉬워서, 리뷰는 다른 모델에 맡기는 게 꽤 쓸 만해요.

## 이건 조심하세요 <span class="emo inspector"></span>

- **`done`은 "볼 차례"라는 뜻이지 "정답"이라는 뜻이 아니에요.** 결과 확인은 꼭 사람이 해요
- **tmux와 prefix가 같아요(`ctrl+b`).** herdr 안에서 tmux를 쓸 거면 tmux prefix를 바꿔 주세요
- **승인(`blocked`)은 사람이 처리하기.** 에이전트가 다른 에이전트의 승인 화면에 대신 답하게 만들지 마세요
- **플러그인은 내 권한으로 그대로 실행돼요.** 설치 전에 어떤 스크립트를 돌리는지 확인하세요
- **나누는 일은 경계가 분명하게.** 조사, 구현, 테스트, 리뷰처럼 겹치지 않는 일만 병렬로 돌려요

## 한 줄 정리

> herdr는 **에이전트 여러 명을 한 터미널에 앉혀 두고, 나를 부르는 에이전트만 골라 보게 해주는** 도구예요.

에이전트를 하나만 쓰다가 둘 이상으로 늘리는 순간, 한 번 써볼 만해요. 😄

## 함께 읽으면 좋은 글

- [Orca 소개: 작업마다 worktree 하나, 에이전트 하나](/posts/orca-intro/)
- [서브에이전트와 에이전트 팀: AI 한 명 말고 AI 팀으로 일하기](/posts/subagents-and-agent-teams/)
