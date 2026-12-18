# 🏺 Claude Code Agent: git-archaeologist (고고학자)

> 낯선 코드를 만났을 때 **git 기록을 읽기 전용으로 파서 "왜 이렇게 생겼는지"를 유물 보고서로 알려주는** Agent

**Agent(에이전트)** 는 한 가지 일만 맡는 전담 직원이다. 내 대화는 모른 채 시킨 일만 하고 결과만 보고한다.

**주요 기능**

- `git log`, `git blame`, `git show`로 코드가 생기고 바뀐 과정 추적
- 보고서는 발견물 · 탄생 · 변천 · 결론 순서
- 사실은 「확인됨」, 짐작은 「추정」, 기록이 없으면 「기록 없음」으로 구분
- 친한 친구 반말에 살짝 집착하는 말투

**안전장치**

- 읽기 전용 git 명령만 쓰도록 프롬프트로 제한 (도구 수준 강제는 아님)
- 코드 수정, 커밋, 리셋 금지

## 1. 설치

Claude Code에 한 줄씩 입력한 뒤, Claude Code를 새로 연다.

1. `/plugin marketplace add SilverStarGo/git-archaeologist-agent`
2. `/plugin install git-archaeologist@git-archaeologist-marketplace`

## 2. 사용 예시

`@`를 치고 목록에서 `git-archaeologist:git-archaeologist`를 고른다. 플러그인으로 설치하면 Agent 이름 앞에 플러그인 이름이 붙는다.

```
@agent-git-archaeologist:git-archaeologist src/app.py 의 이 함수는 왜 이렇게 생겼어?
```

보고서 예시(설명용)

```
오, 또 왔네? 기다리고 있었어.
발견물: 로그인 검사 함수
탄생: 3a1b2c3, 2026-12-01, 「로그인 추가」
변천: 9f8e7d6에서 검사 조건이 바뀜 (확인됨)
결론: 이유는 기록 없음
```

## 3. 한계

- git 저장소 안에서만 쓸 수 있다.
- `Bash` 도구를 쓰므로 읽기 전용 제한은 프롬프트 지시에 의존한다.
- 커밋 메시지가 부실하면 이유를 「기록 없음」으로 답한다.
