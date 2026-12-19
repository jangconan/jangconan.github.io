---
title: "AI 에이전트한테 주는 md 파일, 용도별로 나눠 쓰는 법"
description: "CLAUDE.md, AGENTS.md 같은 AI 에이전트용 md 파일을 용도별로 나눠 쓰는 방법. 어떤 내용을 어디에 적어야 AI가 잘 따르는지 정리했어요."
date: 2026-04-19 21:30:00 +0900
categories: [개발 탐구]
tags: [ai, claude-code, codex, markdown, context-engineering]
mermaid: true
---

Claude Code나 Codex 같은 AI 코딩 에이전트를 쓰다 보면 이런 순간이 와요.

> "이 프로젝트는 테스트를 이 명령으로 돌리고, 이 폴더는 건드리면 안 되고…"

<span class="emo emo-big doubt"></span>**새 세션을 열 때마다** 같은 설명을 반복하고 있는 나를 발견하죠. 😮‍💨
이 반복을 끝내는 방법이 바로 **md 파일**이에요. 그런데 README 하나에 다 몰아넣으면 또 금방 엉망이 돼요.

오늘은 md 파일을 **용도별로 나눠 쓰는 법**을 정리해 볼게요.

## 영어가 프로그래밍 언어가 됐다

안드레 카파시(Andrej Karpathy)가 2023년에 남긴 유명한 한 줄이 있어요.

> "The hottest new programming language is English"
> — Andrej Karpathy (2023)

그리고 2025년에는 **프롬프트 엔지니어링** 대신 **컨텍스트 엔지니어링**이라는 말을 밀면서 이렇게 설명했어요.

> "filling the context window with just the right information for the next step"
> — Andrej Karpathy (2025)

다음 단계에 **딱 필요한 정보만** 컨텍스트에 채워주는 기술이라는 거예요. 🎯
AI한테 주는 md 파일은 결국 이 **컨텍스트를 미리 설계해 두는 문서**예요. 그러니 아무렇게나 쓰면 안 되겠죠?

## 파일마다 읽는 사람이 달라요 <span class="emo professor"></span>

핵심은 하나예요. **"이 파일을 누가, 언제 읽나?"**

```mermaid
flowchart LR
  P[사람] --> R[README.md]
  A[AI 에이전트] -->|세션마다| C["CLAUDE.md / AGENTS.md"]
  A -->|그 작업 때만| S[SKILL.md]
  P --> D["docs/*.md"]
  A -->|필요할 때| D
```
_읽는 사람과 읽는 때가 다르면 파일도 나눠요._

| 파일 | 누가 읽나 | 무엇을 쓰나 |
|---|---|---|
| `README.md` | 사람 (처음 온 동료) | 프로젝트 소개, 설치·실행 방법 |
| `CLAUDE.md` / `AGENTS.md` | AI 에이전트 (세션 시작마다) | 빌드·테스트 명령, 구조 요약, 지켜야 할 규칙 |
| `SKILL.md` | AI 에이전트 (해당 작업할 때만) | 반복 작업의 절차 |
| `docs/*.md` | 사람 + AI (필요할 때) | 설계, 도메인 지식, 결정 배경 |
| `rules/*.md` | AI 에이전트 | 언어별·분야별 세부 규칙 (코드 컨벤션, 보안 등) |

`CLAUDE.md`는 Claude Code가, `AGENTS.md`는 Codex 같은 여러 에이전트가 읽는 파일이에요.
둘 다 쓴다면 내용을 `AGENTS.md`에 두고, `CLAUDE.md`에는 **`@AGENTS.md` 한 줄**만 두는 방법을 추천해요. 같은 내용을 두 군데서 관리하지 않아도 되거든요. 👍

```markdown
@AGENTS.md
```
{: file="CLAUDE.md" .nolineno }

`AGENTS.md`는 특정 회사 것이 아니라 여러 코딩 에이전트가 함께 읽는 열린 형식이에요. 공식 저장소 소개 그림을 보면 어떤 도구들이 이 파일을 읽는지 한눈에 보여요.

![AGENTS.md 공식 소개 이미지](/assets/img/posts/md-files-for-ai-agents/01-agents-md-og.png){: width="720" .shadow }
_AGENTS.md를 읽는 코딩 에이전트들. 목록은 계속 바뀌어요. (출처: [agentsmd/agents.md](https://github.com/agentsmd/agents.md), MIT)_

## CLAUDE.md / AGENTS.md: 짧고 단호하게

에이전트가 **매번** 읽는 파일이라, 길어질수록 비용이 들고 중요한 말이 묻혀요.
코드만 봐도 알 수 있는 건 빼고, **AI가 실수하기 쉬운 것**만 적으세요.

```markdown
# 프로젝트 규칙

## 명령
- 빌드: ./gradlew build
- 테스트: ./gradlew test --tests '*Service*'

## 구조
- Controller는 요청/응답 변환만, 로직은 Service에
- DB 접근은 Repository에서만

## 하지 말 것
- generated/ 폴더 직접 수정 금지
- 요청 범위 밖 리팩토링 금지
```
{: file="AGENTS.md" }

<span class="emo emo-side peace"></span>좋은 규칙은 **명령형 한 줄**이에요.
"가급적 ~하는 것이 좋습니다" 같은 말투보다 "~한다", "~금지"가 훨씬 잘 지켜져요.
그리고 규칙이 왜 필요한지 **이유를 짧게** 붙이면, AI가 비슷한 상황에서도 알아서 판단해요.

## SKILL.md: 반복 작업은 절차로 빼기

"PR 만들 때는 이렇게, 장애 분석할 때는 이렇게"처럼 **가끔 하지만 매번 같은 순서**인 일은 스킬로 빼요.

```markdown
---
name: api-analysis
description: 특정 API의 호출 흐름을 컨트롤러부터 DB까지 추적할 때 사용한다.
---

1. 엔드포인트 매핑을 찾는다
2. 서비스 → 저장소 순으로 따라간다
3. 파라미터와 응답 구조를 표로 정리한다
```
{: file="SKILL.md" }

여기서 제일 중요한 건 **`description`** 이에요.
에이전트는 평소에 스킬 본문을 다 읽지 않고, 이 설명만 보고 "지금 이 스킬을 쓸까?"를 판단하거든요.
그러니 **언제 쓰는지**가 분명하게 드러나야 해요.

## 이렇게 하면 망해요 <span class="emo inspector"></span>

- **README에 AI용 규칙까지 다 넣기** → 사람은 읽기 힘들고, AI는 불필요한 걸 매번 읽어요
- **같은 규칙을 여러 파일에 복사** → 하나만 고치고 나머지는 옛날 규칙으로 남아요
- **한 번 쓰고 방치** → 폴더 구조가 바뀌었는데 md는 그대로면, AI가 틀린 길로 가요

md 파일도 코드처럼 **같이 리뷰하고 같이 고치는 대상**이라고 생각하면 편해요.

## 한 줄 정리

> md 파일은 **누가, 언제 읽는지**로 나눠요. 매번 읽는 건 짧게, 가끔 읽는 건 따로.

머지않아 이 md 파일들을 **계층으로 쌓으면 왜 효율적인지**도 이어서 풀어볼게요. <span class="emo sleepy"></span>

## 함께 읽으면 좋은 글

- [md 파일을 계층으로 쌓으면 AI가 덜 헤매는 이유](/posts/hierarchical-md-files/)
- [스킬, 플러그인, 서브에이전트: 뭐가 다르고 언제 뭘 쓰나](/posts/skills-plugins-subagents/)
