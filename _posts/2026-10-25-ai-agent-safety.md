---
title: "AI 작업 환경에 안전장치 거는 법: 권한, 훅, 검증 에이전트"
description: "Claude Code 같은 AI 에이전트에 권한 모드, 허용·차단 목록, 훅, 읽기 전용 검증 에이전트로 안전장치를 거는 방법을 정리했어요."
date: 2026-10-25 21:20:00 +0900
categories: [개발 탐구]
tags: [ai, claude-code, 보안, hooks, permissions]
mermaid: true
---

AI 에이전트한테 일을 많이 맡길수록 이런 걱정이 커져요.

<span class="emo emo-side doubt"></span>"얘가 실수로 `rm -rf` 치면 어떡하지?"
"설정 파일에 있는 토큰을 어디 올려버리면?"

[하네스 엔지니어링](/posts/harness-engineering/)에서 "꼭 지켜야 하는 건 강제하라"고 했죠.
오늘은 그 **안전장치**를 실제로 어떻게 거는지 정리해 볼게요. 예시는 Claude Code 기준이에요.

## 강제력은 단계가 있어요 <span class="emo professor"></span>

아래로 갈수록 세요.

| 단계 | 방법 | 강제력 |
|---|---|---|
| 1 | 프롬프트로 부탁 ("조심해줘") | 약함 |
| 2 | 권한 설정 (허용·차단 목록) | 중간 |
| 3 | 훅 (실행 직전 자동 검사) | 강함 |
| 4 | 역할 분리 (읽기 전용 에이전트) | 강함 |
| 5 | 격리 (worktree, 컨테이너) | 가장 강함 |

중요한 건 **부탁만으로는 막을 수 없다**는 거예요. 위험한 것일수록 아래 단계로 내려서 막아요.

에이전트가 명령 하나를 실행하려고 할 때, 실제로는 이런 문들을 차례로 지나가요.

```mermaid
flowchart LR
  A["에이전트: 명령 실행"] --> C{"훅 검사"}
  C -->|막음| X["실행 안 함"]
  C -->|통과| B{"차단 목록?"}
  B -->|걸림| X
  B -->|통과| D{"허용 목록?"}
  D -->|없음| E["나에게 물어봄"]
  D -->|있음| F["실행"]
```
_명령 하나가 실행되기까지 지나는 문. 정확한 순서는 도구와 버전마다 조금씩 달라요._

## 1. 권한 모드 고르기

Claude Code에는 권한 모드가 있어요. `Shift+Tab`이나 `--permission-mode`로 바꾸고, 기본값은 설정 파일의 `permissions.defaultMode`로 정해요.

- **default**: 위험할 수 있는 작업마다 물어봐요
- **acceptEdits**: 파일 수정은 알아서, 명령 실행은 물어봐요
- **plan**: 읽기만 하고 계획만 세워요
- 그 외에 승인을 거의 안 묻는 모드들도 있는데, **처음엔 쓰지 않는 걸** 추천해요

익숙하지 않은 저장소에서는 **plan으로 먼저 훑어보고**, 계획이 마음에 들면 그때 바꾸는 게 안전해요.

## 2. 허용·차단 목록 만들기 ✅🚫

`settings.json`에 자주 쓰는 안전한 명령은 허용하고, 위험한 건 막아요.

```json
{
  "permissions": {
    "allow": ["Bash(git status)", "Bash(git diff *)", "Bash(rg *)", "Bash(npm test *)"],
    "deny": ["Bash(rm -rf *)", "Bash(git push --force *)", "Bash(git reset --hard *)", "Read(**/.env)"]
  }
}
```

읽기·검증 명령은 허용해서 덜 귀찮게, 되돌릴 수 없는 명령은 차단해서 확실하게요.

## 3. 훅으로 마지막 문 지키기 🚪

훅은 **도구를 쓰기 직전이나 직후에 자동으로 실행되는 스크립트**예요. 모델이 뭐라고 생각하든 실행돼요.

<span class="emo emo-side-left peace"></span>제가 거는 훅들이에요.

- **파일 수정 직전**: `.env`, 인증서, 키 파일이면 막기
- **셸 실행 직전**: 위험한 명령 패턴이면 막기
- **파일 수정 직후**: 포매터 자동 실행
- **작업 종료 시**: 무엇을 했는지 기록 남기기

예를 들어 "셸 실행 직전 검사"는 `settings.json`에 이렇게 걸어요. `PreToolUse`는 도구를 쓰기 직전, `matcher`는 어떤 도구에 걸지를 뜻해요.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-danger.sh" }
        ]
      }
    ]
  }
}
```
{: file=".claude/settings.json" }

훅 스크립트는 실행하려는 명령을 입력(JSON)으로 받아요. 위험하면 **종료 코드 2**로 끝내서 막고, 이유를 적어 주면 에이전트도 왜 막혔는지 알 수 있어요.

```bash
#!/bin/bash
# 예시: 위험한 명령 패턴이면 막기 (jq 필요)
cmd=$(jq -r '.tool_input.command // ""')

if echo "$cmd" | grep -qE 'rm -rf|git push --force|git reset --hard'; then
  echo "위험한 명령이라 막았어요: $cmd" >&2
  exit 2
fi
exit 0
```
{: file=".claude/hooks/block-danger.sh" }

스크립트에 실행 권한(`chmod +x`)을 주는 것도 잊지 마세요. 훅 설정 형식은 종종 바뀌니까, 최신 형식은 [Claude Code 공식 문서](https://docs.claude.com/en/docs/claude-code/hooks)에서 확인하세요.

## 4. 읽기 전용 검증 에이전트 🕵️

수정이 끝나면, **구현 과정을 모르는 다른 에이전트**에게 diff만 보여주고 검증을 맡겨요.
이 에이전트는 도구를 `Read, Grep, Glob` 정도로만 줘서 **고칠 수 없게** 해요.

Claude Code에서는 `.claude/agents/` 폴더에 md 파일 하나로 이런 에이전트를 만들 수 있어요.

```markdown
---
name: change-verifier
description: 수정이 끝난 뒤 diff를 보고 회귀 위험과 빠진 부분을 검증한다. 파일은 고치지 않는다.
tools: Read, Grep, Glob
---

너는 검증 담당이야. 구현 과정은 모르고 diff만 본다고 생각해.
- 실제로 틀리게 동작할 수 있는 부분만 지적해
- 확인한 것과 확인하지 못한 것을 나눠서 보고해
```
{: file=".claude/agents/change-verifier.md (예시)" }

`tools`에 쓰기 도구가 없으니, 이 에이전트는 마음이 바뀌어도 파일을 고칠 수 없어요.

[서브에이전트 글](/posts/subagents-and-agent-teams/)에서 말한 "조사와 검증은 따로"가 바로 이 이야기예요.

## 5. 위험한 세 가지를 한 번에 주지 마세요 <span class="emo inspector"></span>

무인으로 도는 에이전트라면 특히 이 셋을 조심해요.

1. **민감한 데이터**에 접근할 수 있음
2. **믿을 수 없는 외부 내용**(웹페이지, 메일)을 읽음
3. **밖으로 보낼 수 있음**(메시지 전송, 업로드)

셋이 한꺼번에 있으면, 외부 내용에 숨은 지시 한 줄에 내 데이터가 밖으로 나갈 수 있어요.
**셋 중 둘까지만** 주고, 셋 다 필요하면 **보내기 전에 사람이 확인**하게 해요.

## 흔한 실수 하나

설정 파일의 허용 명령이나 MCP 설정에 **토큰을 그대로 적어 두는** 실수가 생각보다 흔해요.
토큰은 `.env`에 두고 `${VAR}`처럼 참조만 하고, 한 번이라도 노출됐다면 **바로 재발급**하세요.

## 한 줄 정리

> 부탁은 프롬프트로, 규칙은 권한으로, 절대 안 되는 건 **훅으로** 막고, 검증은 **고칠 수 없는 에이전트**에게 맡겨요.

안전장치는 AI를 못 믿어서가 아니라, **더 많이 맡기기 위해** 거는 거예요. 😄

## 함께 읽으면 좋은 글

- [하네스 엔지니어링: 모델보다 '모델을 감싸는 틀'이 중요한 이유](/posts/harness-engineering/)
- [MCP가 뭐예요? AI에게 손발 달아주기](/posts/what-is-mcp/)
