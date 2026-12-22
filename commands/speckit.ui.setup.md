---
description: "프로젝트에 맞는 CLAUDE.md 규칙과 WORKFLOW.md를 만든다. 설치한 뒤 한 번 실행한다"
---

# UI 단계 준비

확장을 설치한 뒤 프로젝트마다 한 번 실행한다. 확장을 새 버전으로 바꾼 뒤 다시 실행하면 규칙만 새로 고친다.

## 사용자 입력

```text
$ARGUMENTS
```

비어 있지 않으면 먼저 반영한다. 예: `Vue 3와 Vuetify`, `React와 shadcn/ui`.

## 지킬 것

- 이 명령이 쓰는 파일은 `CLAUDE.md`, `WORKFLOW.md`, `docs/design/references/.gitkeep`뿐이다.
- 이미 있는 내용을 지우거나 덮어쓰지 않는다. 아래에서 정한 표시 사이만 바꾼다.
- 프로그램을 설치하지 않는다. `git init`이나 커밋도 하지 않는다.
- `superpowers:brainstorming`을 부르지 않는다.

## 1. 화면 기술 정하기

입력, `package.json`, 기존 `CLAUDE.md`, `docs/`의 개발 명세서 순서로 화면 기술과 부품 라이브러리를 찾는다. 분명하면 묻지 않고 무엇을 근거로 정했는지 알린다. 서로 다르거나 찾을 수 없을 때만 한 번에 묻는다.

1. 화면 기술: React, Vue, 그 밖
2. 부품 라이브러리: 정해진 것이 있는지

화면이 없는 프로젝트라고 하면 부품 규칙 줄을 빼고 나머지만 만든다.

## 2. CLAUDE.md

`.specify/extensions/ui/templates/claude-rules.md`를 양식으로 쓴다. `[화면 기술]`과 `[부품 규칙]`을 채운다.

| 정해진 것 | 부품 규칙 |
|---|---|
| 라이브러리 이름 | `부품은 <이름>을 먼저 쓰고, 맞는 것이 없을 때만 새로 만든다.` |
| React 19 이상이고 라이브러리가 없음 | `부품은 Astryx(\`@astryxdesign/core\`)를 먼저 쓰고, 맞는 것이 없을 때만 새로 만든다.` |
| 그 밖에 라이브러리가 없음 | `부품은 프로젝트의 공통 폴더에 만들어 함께 쓴다.` |

- **`CLAUDE.md`가 없음:** 양식 전체로 만든다.
- **`<!-- speckit-ui:start -->`와 `<!-- speckit-ui:end -->`가 있음:** 두 표시를 포함해 그 사이만 새 내용으로 바꾼다. 사용자가 그 안을 고친 것이 보이면 바꾸기 전에 다른 점을 보여 주고 묻는다.
- **표시 없이 이미 있음:** 맨 끝에 빈 줄을 두고 덧붙인다. 기존 내용과 부딪히거나 겹치는 규칙이 있으면 고치지 말고 목록으로 알린다.

## 3. WORKFLOW.md

없으면 `.specify/extensions/ui/templates/workflow.md`로 만들고 `[부품 라이브러리]`를 채운다. 정해진 것이 없으면 그 줄을 뺀다. 이미 있으면 건드리지 않고 알린다.

`docs/design/references/`가 없으면 만들고 빈 `.gitkeep`을 넣는다.

## 4. 준비 상태 확인

실제로 실행해 확인한 것만 적는다.

- `git rev-parse --verify HEAD`: 첫 커밋이 있는지. superpowers로 구현하기 전에 필요하다
- `node --version`: 검사기에 필요하다
- `python --version`, 안 되면 `py -3 --version`: 자료 검색에 필요하다
- `superpowers` 스킬이 지금 목록에 보이는지. 구현에 필요하다

## 5. 보고

만들거나 고친 파일, 정한 화면 기술, 빠진 준비물을 짧게 알린다. 마지막에 다음을 안내한다.

> `CLAUDE.md`는 새 세션부터 확실히 적용됩니다. Claude Code를 새로 열고 `__SPECKIT_COMMAND_SPECIFY__`로 시작하세요.
