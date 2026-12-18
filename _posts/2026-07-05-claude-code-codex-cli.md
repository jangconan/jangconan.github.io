---
title: "Claude vs Claude Code, ChatGPT vs Codex? 그리고 CLI가 대체 뭐예요"
description: "Claude와 Claude Code, ChatGPT와 Codex는 뭐가 다를까요? 대화형 AI와 코딩 에이전트의 차이, 그리고 CLI가 뭔지(뭐에요?) 쉽게 설명해요."
date: 2026-07-05 21:00:00 +0900
categories: [AI 궁금증]
tags: [ai, claude, claude-code, chatgpt, codex, cli]
---

요즘 개발하는 친구들 얘기를 들으면 이런 말이 나와요.

"요즘 Claude 말고 **Claude Code** 써."
"난 ChatGPT 말고 **Codex** 쓰는데?"
"그거 **CLI**로 돌리면 편해."

<span class="emo emo-big doubt"></span>"Claude랑 Claude Code는 다른 거야? CLI는 또 뭐야?" 😵

오늘은 이 세 가지를 차근차근 정리해 볼게요.

## 먼저, 회사와 AI 이름 정리 <span class="emo professor"></span>

| 회사 | 대화하는 AI | 일하는 AI (코딩 에이전트) |
|---|---|---|
| Anthropic | **Claude** | **Claude Code** |
| OpenAI | **ChatGPT** | **Codex** |

같은 회사의 같은 AI 두뇌를 쓰지만, **쓰는 방식이 달라요.**

## '대화하는 AI' vs '일하는 AI'

**Claude, ChatGPT (대화형)** 💬
- 웹사이트나 앱에서 **채팅**으로 써요
- 질문하면 **답을 글로** 줘요
- 코드를 짜달라고 하면 코드를 **보여주고**, 붙여넣는 건 내가 해요

**Claude Code, Codex (에이전트형)** 🛠️
- 내 컴퓨터의 **프로젝트 폴더 안에서** 일해요
- 파일을 **직접 읽고, 고치고, 만들어요**
- 명령을 **직접 실행**하고, 오류가 나면 **스스로 고쳐요**

비유하면 이래요.

- 대화형 AI = **전화로 조언해 주는 전문가** ☎️ "거기 나사를 이렇게 돌려보세요"
- 에이전트형 AI = **집에 와서 직접 고쳐주는 기사님** 🧰 "제가 돌려볼게요"

그래서 "웹사이트 하나 만들어줘"라고 하면,
대화형은 **코드를 알려주고**, 에이전트형은 **폴더에 파일을 만들고 실행까지** 해봐요.

## 그럼 CLI는 뭐예요? ⌨️

<span class="emo emo-side peace"></span>**CLI(Command Line Interface)**는 **글자로 명령을 입력해서 컴퓨터를 쓰는 방식**이에요.

우리가 평소에 쓰는 건 **GUI(Graphical User Interface)**예요. 아이콘을 **마우스로 클릭**하는 방식이죠.

| | GUI | CLI |
|---|---|---|
| 조작 | 마우스로 클릭 | 키보드로 명령 입력 |
| 생김새 | 버튼, 아이콘, 창 | 검은 화면에 글자 |
| 예시 | 폴더 더블클릭 | `cd 내폴더` 입력 |
| 프로그램 | 파인더, 탐색기 | 터미널(맥), 명령 프롬프트(윈도우) |

영화에서 해커가 검은 화면에 초록 글씨 막 치는 장면, 그게 CLI예요. 😎
무서워 보이지만, 사실은 **"말로 시키는 컴퓨터"** 에 가까워요.

## 왜 코딩 AI는 CLI로 쓸까?

<span class="emo emo-side-left inspector"></span>Claude Code와 Codex는 기본적으로 **터미널에서 실행하는 CLI 프로그램**이에요. 이유가 있어요.

1. **개발자들이 원래 터미널에서 일해요.** 코드 실행, 테스트, 설치를 다 터미널로 하거든요
2. **AI가 명령을 직접 실행하기 좋아요.** 클릭보다 글자 명령이 AI에게 훨씬 다루기 쉬워요
3. **어느 폴더에서든 바로** 불러서 쓸 수 있어요

```bash
cd 내프로젝트
claude      # Claude Code 시작
codex       # Codex 시작
```

이렇게 치면 그 폴더 안에서 AI와 대화하면서 일을 시킬 수 있어요.

참고로 요즘은 CLI가 부담스러운 분들을 위해 **데스크톱 앱, VS Code 같은 편집기 확장, 웹 버전**도 나와 있어요. 겉모습만 다르고 하는 일은 비슷해요.

## 나는 뭘 쓰면 돼요?

- **질문, 글쓰기, 아이디어, 공부** → Claude, ChatGPT (대화형)
- **코드 파일을 실제로 만들고 고치기** → Claude Code, Codex (에이전트형)
- **코딩은 처음인데 해보고 싶다** → 대화형으로 감 잡고, 작은 프로젝트부터 에이전트형으로

에이전트형은 내 파일을 **직접 고칠 수 있다**는 게 장점이자 주의할 점이에요. 처음엔 **중요한 파일이 없는 연습용 폴더**에서 시작하세요.

## 한 줄 정리

> Claude·ChatGPT는 **대화로 알려주는 AI**, Claude Code·Codex는 **내 폴더에서 직접 일하는 AI**, 그리고 CLI는 **글자로 명령하는 화면**이에요.

다음 글부터는 Claude Code와 Codex를 실제로 어떻게 쓰는지 하나씩 알려드릴게요. 😄

## 함께 읽으면 좋은 글

- [Claude Code 처음 써보기: 설치부터 잘 쓰는 습관까지](/posts/claude-code-guide/)
- [Codex 처음 써보기: Claude Code와 뭐가 다를까](/posts/codex-guide/)
