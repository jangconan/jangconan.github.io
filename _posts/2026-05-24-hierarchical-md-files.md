---
title: "md 파일을 계층으로 쌓으면 AI가 덜 헤매는 이유"
description: "CLAUDE.md, AGENTS.md를 계층으로 나눠 쓰면 AI 에이전트가 덜 헤매고 토큰도 아끼는 이유, 그리고 실제 구성 예시를 정리했어요."
date: 2026-05-24 21:10:00 +0900
categories: [개발 탐구]
tags: [ai, claude-code, markdown, context-engineering]
mermaid: true
---

[지난 글](/posts/md-files-for-ai-agents/)에서 md 파일을 용도별로 나누는 법을 이야기했어요.
그런데 프로젝트가 여러 개가 되면 또 고민이 생겨요.

<span class="emo emo-side doubt"></span>"모든 프로젝트에 같은 규칙을 복사해야 하나?"
"이 프로젝트만 다른 규칙은 어디에 쓰지?"

답은 **계층**이에요. 회사 규칙 → 팀 규칙 → 개인 메모처럼, md 파일도 **넓은 것부터 좁은 것까지 층층이** 쌓는 거죠. 🏢

## 계층은 이렇게 생겼어요 <span class="emo professor"></span>

```text
~/.claude/CLAUDE.md                 ← 전역: 모든 프로젝트 공통 (응답 언어, 작업 원칙)
~/.claude/rules/
    code-conventions.md             ← 전역에서 @로 불러오는 세부 규칙
    git-conventions.md
    security.md

~/workspace/
    docs/project-context.md         ← 워크스페이스: 여러 프로젝트가 공유하는 맥락
    api-server/
        CLAUDE.md                   ← 프로젝트: 빌드 명령, 구조, 금지사항
        docs/project-context.md     ← 프로젝트 상세 맥락
        src/payment/CLAUDE.md       ← 하위 폴더: 이 영역에서만 필요한 규칙
```
{: file="폴더 구성 예시" }

Claude Code는 지금 작업하는 폴더에서 **위로 올라가며** `CLAUDE.md`를 찾아 읽고, 하위 폴더의 `CLAUDE.md`는 **그 폴더 파일을 다룰 때** 불러와요.
`@rules/security.md`처럼 쓰면 다른 md 파일을 **불러오기(import)** 할 수도 있고요.

```mermaid
flowchart TD
  G["전역 ~/.claude/CLAUDE.md"] --> P["프로젝트 CLAUDE.md"]
  G -.->|"@ 불러오기"| R["rules/*.md"]
  P --> S["하위 폴더 CLAUDE.md"]
  S --> W[지금 하는 작업]
```
_위에서 아래로 내려올수록 범위가 좁아지고, 좁은 규칙일수록 구체적이에요._

전역 파일은 이런 식으로 짧게 두고, 세부 규칙은 한 줄씩 불러와요. 아래는 예시예요.

```markdown
# 전역 규칙
- 답변은 한국어로 한다
- 요청 범위 밖은 고치지 않는다

## 세부 규칙
- @~/.claude/rules/code-conventions.md
- @~/.claude/rules/git-conventions.md
- @~/.claude/rules/security.md
```
{: file="~/.claude/CLAUDE.md" }

지금 어떤 파일이 실제로 불려 왔는지는 Claude Code 안에서 `/memory`를 치면 확인할 수 있어요.

```text
/memory
```
{: .nolineno }

규칙이 부딪히면 어떻게 할까요? 저는 이렇게 우선순위를 정해 두고 써요.

> 사용자 요청 → 프로젝트 규칙 → 전역 규칙

**좁고 구체적인 규칙이 이긴다**는 원칙이에요.

## 왜 이게 효율적일까?

### 1. 컨텍스트 창은 한정돼 있어요 📦

[AI의 책상 크기](/posts/does-ai-remember/)에는 한계가 있죠.
카파시도 컨텍스트 엔지니어링을 설명하면서, 정보가 **너무 적으면** 성능이 떨어지고 **너무 많거나 관련 없으면** 비용은 늘고 성능은 오히려 떨어질 수 있다고 짚었어요.

결제 코드를 고칠 때 프론트엔드 규칙까지 읽을 필요는 없잖아요.
계층으로 나누면 **지금 위치에 맞는 규칙만** 올라와요.

### 2. 한 곳만 고치면 돼요 ✏️

"커밋 메시지는 이렇게" 같은 규칙은 전역에 **딱 한 번**만 써요.
프로젝트 10개에 복사해 뒀다면, 규칙이 바뀔 때 10곳을 고쳐야 하고 꼭 하나씩 빠뜨리죠.

### 3. 공유할 것과 내 것을 나눌 수 있어요 🔐

<span class="emo emo-big-left thief"></span>프로젝트 `CLAUDE.md`는 저장소에 커밋해서 **팀이 같이** 써요.
반대로 "답변은 한국어로", "설명은 짧게" 같은 **내 취향**은 전역 파일에 둬요.
팀 규칙에 개인 취향이 섞이지 않고, 내 취향이 모든 프로젝트에 따라다니죠.

### 4. 읽는 순서가 곧 설명 순서예요 🧭

전역 → 워크스페이스 → 프로젝트 순으로 읽으면, 사람한테 온보딩하듯 **큰 그림부터 세부까지** 자연스럽게 전달돼요.
새로 온 동료가 이 md들을 읽어도 똑같이 도움이 되고요.

## 이렇게 하면 다시 엉켜요 <span class="emo inspector"></span>

- **전역 파일에 프로젝트 이야기 쓰기** → 다른 프로젝트에서 엉뚱한 규칙을 따라요
- **하위 파일에 상위 내용 다시 쓰기** → 어느 쪽이 맞는지 AI도 헷갈려요
- **계층을 너무 깊게 만들기** → 3~4단계면 충분해요. 규칙 찾기가 더 일이 되면 안 돼요

전역 파일은 **항상 필요한 짧은 원칙만**, 세부 규칙은 `rules/`로 빼서 불러오는 게 제가 써본 중에 가장 덜 꼬였어요.

## 한 줄 정리

> md 파일을 **넓은 규칙부터 좁은 규칙까지 계층으로** 두면, AI는 필요한 것만 읽고 나는 한 곳만 고치면 돼요.

다음 개발 탐구 글에서는 이 방식을 **지식 관리**로 넓힌 LLM Wiki와 Obsidian 이야기를 해볼게요.

## 함께 읽으면 좋은 글

- [AI 에이전트한테 주는 md 파일, 용도별로 나눠 쓰는 법](/posts/md-files-for-ai-agents/)
- [LLM Wiki를 계층적으로 쌓는 법: 커져도 안 무거운 지식베이스](/posts/hierarchical-llm-wiki/)
