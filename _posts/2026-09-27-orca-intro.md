---
title: "Orca 소개: 작업마다 worktree 하나, 에이전트 하나"
description: "작업마다 git worktree를 하나씩 만들고 AI 코딩 에이전트를 붙여 여러 일을 동시에 진행하는 방법. 데스크톱 앱 Orca의 구조와 사용 순서를 정리했어요."
date: 2026-09-27 21:30:00 +0900
categories: [개발 탐구]
tags: [orca, ai, claude-code, codex, git-worktree]
mermaid: true
---

[herdr 글](/posts/herdr-guide/)에서 터미널 하나에 에이전트 여러 명을 앉히는 법을 이야기했어요.
그런데 에이전트를 진짜 **병렬로** 돌리다 보면 결국 이 문제에 부딪혀요.

<span class="emo emo-big doubt"></span>"에이전트 둘이 **같은 폴더에서** 동시에 코드를 고치면 어떻게 되지?"

네, 서로 덮어쓰고 꼬여요. 😱
이걸 **git worktree**로 깔끔하게 풀어주는 앱이 [Orca](https://onorca.dev)예요.
이 글은 **v1.4.215(2026년 9월 27일)** 기준이에요. 거의 매일 업데이트되는 앱이라 화면은 조금 다를 수 있어요.

## Orca가 뭐예요? <span class="emo professor"></span>

Claude Code, Codex, OpenCode, Pi 같은 **터미널 에이전트를 나란히 돌리는 데스크톱 앱**이에요. macOS, Windows, Linux 모두 돼요.

![Orca 실행 화면](/assets/img/posts/orca-screenshot.jpg)
_Orca 실행 화면. 왼쪽에 작업(worktree) 목록, 가운데에 Claude Code와 Codex 터미널, 오른쪽에 파일 트리와 모바일 컴패니언 앱이 보여요. (출처: [Orca 공식 저장소](https://github.com/stablyai/orca), MIT)_

핵심 아이디어는 한 줄이에요.

> **작업 하나 = worktree 하나 = 에이전트 하나**

### 잠깐, worktree가 뭐예요?

git worktree는 **한 저장소를 여러 폴더로 동시에 꺼내 쓰는** 기능이에요.
브랜치마다 폴더가 따로 생기니까, 에이전트 A는 `feat-login` 폴더에서, 에이전트 B는 `fix-payment` 폴더에서 일해도 **서로 전혀 안 부딪혀요.** 🙌

```mermaid
flowchart TD
  R["저장소 하나"] --> A["폴더: feat-login"]
  R --> B["폴더: fix-payment"]
  A --> CA["Claude Code"]
  B --> CB["Codex"]
```
_저장소는 하나지만 작업 폴더는 브랜치마다 따로예요. 에이전트도 폴더마다 한 명씩 앉아요._

원래는 이런 명령을 직접 치고 관리해야 해요.

```bash
# 저장소 옆에 feat-login 브랜치용 폴더를 새로 만들기
git worktree add ../feat-login -b feat-login

# 지금 꺼내 둔 worktree 목록 보기
git worktree list

# 다 쓴 worktree 정리하기
git worktree remove ../feat-login
```

작업이 늘면 이 폴더들을 일일이 챙기기가 귀찮은데, Orca는 이걸 **버튼 하나**로 해줘요.

## 설치

```bash
# macOS
brew install --cask stablyai/orca/orca
```

[onorca.dev](https://onorca.dev)에서 직접 받아도 되고, 앱을 설치하면 `orca` CLI도 같이 들어와요.

## 이렇게 써요

**1. 프로젝트 등록**
저장소를 Add Project로 등록해요.

**2. 작업마다 worktree 만들기**
할 일 하나마다 새 worktree(와 브랜치)를 만들어요. GitHub 이슈, Linear, Jira 이슈에서 바로 만들 수도 있어요.
**메인 작업 폴더는 건드리지 않으니** 안심이에요.

**3. 에이전트 실행**
worktree 안의 터미널에서 `claude`나 `codex`를 띄우고 일을 맡겨요.
터미널을 나눠서 테스트나 로그용 창을 옆에 둘 수도 있어요.

**4. 다른 일 하다가 알림 받기**
사이드바에 worktree별 상태(작업 중 / 완료 / 입력 필요)가 떠요. 그동안 다른 worktree 작업을 하면 돼요.

<span class="emo emo-side peace"></span>**5. 리뷰하고 다시 시키기**
diff 화면에서 **줄마다 코멘트**를 달아서 에이전트한테 그대로 보낼 수 있어요(Annotate AI Diffs).

![Orca diff 화면에서 줄에 코멘트를 달아 에이전트에게 보내는 모습](/assets/img/posts/orca-intro/01-annotate-ai-diffs.jpg)
_diff의 27번 줄에 "특급 배송이면 사서함 주소는 막아줘"라는 메모를 달자, 오른쪽 에이전트가 그 메모를 받아 바로 고치기 시작해요. (출처: [Orca 공식 저장소](https://github.com/stablyai/orca), MIT)_

웹 화면 작업이면 **내장 브라우저**에서 요소를 콕 집어서 "이거 고쳐줘" 할 수도 있고요(Design Mode).

**6. PR 만들고 정리**
커밋하고, 앱 안에서 PR(GitLab이면 MR)까지 만들고, 머지하면 worktree를 정리해요.

## 같은 일을 두 에이전트에게 시켜 보기 <span class="emo thief"></span>

worktree가 따로라서 재미있는 걸 할 수 있어요.
**같은 작업을 Claude Code와 Codex한테 동시에** 맡기고, 결과를 비교해서 **더 나은 쪽을 머지**하는 거죠.

어려운 버그나 설계가 갈리는 작업에서 특히 쓸 만해요. 한 모델이 놓친 걸 다른 모델이 잡기도 하거든요.

## 한 단계 더: 오케스트레이션 🎼

익숙해지면 **에이전트가 에이전트한테 일을 나눠주는** 방식도 써볼 수 있어요.
설정의 Experimental에서 켜는 기능이고, 용어는 이래요.

| 용어 | 의미 |
|---|---|
| Coordinator | 내 지시를 받아 일을 나누는 에이전트 |
| Task | 나눠진 개별 작업 |
| Worker | Task를 맡아 처리하는 에이전트 |

에이전트가 Orca를 다룰 줄 알게 하려면 스킬을 설치해요.

```bash
orca skills install --skill orca-cli --skill orchestration
```

그러면 "오른쪽에 터미널 열고 Codex 띄워서 리뷰 맡겨줘"처럼 **말로** Orca를 조작할 수 있어요.
[서브에이전트와 에이전트 팀](/posts/subagents-and-agent-teams/)이 한 도구 안의 팀이라면, Orca 오케스트레이션은 **서로 다른 도구(Claude, Codex)를 한 팀으로** 묶는 느낌이에요.

## 이건 조심하세요 <span class="emo inspector"></span>

- **에이전트를 너무 많이 띄우면 앱이 무거워져요.** 3~4개 정도부터 시작해요
- **에이전트끼리 나누는 일은 경계가 분명하게.** worktree가 달라도 같은 파일을 고치면 머지할 때 충돌해요
- **완료 알림 ≠ 정답.** diff는 꼭 사람이 보고 머지해요
- **계정을 바꿨다면 에이전트를 새로 띄우기.** 이미 떠 있는 세션은 예전 로그인 정보를 들고 있을 수 있어요

## herdr vs Orca, 뭘 쓸까?

| | herdr | Orca |
|---|---|---|
| 형태 | 터미널 안에서 도는 가벼운 TUI | 데스크톱 앱 |
| 강점 | 가볍고 빠름, 원격 서버에서도 OK | worktree 관리, diff 리뷰, 이슈 연동, 브라우저 |
| 이런 분께 | 터미널이 편한 분 | 작업 여러 개를 화면으로 관리하고 싶은 분 |

둘 중 하나만 써야 하는 건 아니에요. 저는 **작업 관리는 Orca, 가볍게 띄울 땐 herdr**로 섞어 써요.

## 한 줄 정리

> Orca는 **작업마다 worktree를 나눠서, 에이전트 여러 명이 서로 부딪히지 않고 병렬로 일하게 해주는** 앱이에요.

에이전트를 "한 명씩 차례로"에서 "여러 명 동시에"로 넘어가고 싶을 때, 가장 먼저 추천하는 도구예요. 😄

## 함께 읽으면 좋은 글

- [herdr 사용법: 터미널 하나에서 AI 에이전트 여러 명 부리기](/posts/herdr-guide/)
- [서브에이전트와 에이전트 팀: AI 한 명 말고 AI 팀으로 일하기](/posts/subagents-and-agent-teams/)
