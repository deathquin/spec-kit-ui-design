# speckit-ui

디자이너가 없는 팀을 위해 [spec kit](https://github.com/github/spec-kit)에 UI 시안과 검수 단계를 더하는 확장이다. 화면이 있는 기능에서만 동작한다. Claude Code에서 쓰도록 만들었고, 구현은 superpowers로 한다고 본다.

```text
/speckit-specify → /speckit-clarify
 → /speckit-plan    화면이 있으면 시안을 먼저 정하고 계획을 세운다
 → /speckit-tasks   끝나면 시안을 UI 작업에 연결한다
 → 구현 → 검수
```

## 설치

`<계정>`을 저장소 주인의 이름으로 바꾼다. 주소 끝은 쓸 버전이다.

**새 프로젝트**

```bash
specify init 새프로젝트 --integration claude --extension https://github.com/deathquin/spec-kit-ui-design/archive/refs/tags/v1.1.0.zip --trust-extension-urls
```

Windows에서 PowerShell 스크립트를 쓰려면 `--script ps`를 더한다.

**이미 spec kit을 쓰는 프로젝트**

```bash
specify extension add --from https://github.com/deathquin/spec-kit-ui-design/archive/refs/tags/v1.1.0.zip
```

**설치한 뒤 한 번**

Claude Code를 열고 실행한다. 화면 기술을 확인하고 `CLAUDE.md`의 규칙과 `WORKFLOW.md`를 만든다. 이미 있는 내용은 지우지 않는다.

```text
/speckit-ui-setup
```

## 명령

| 명령 | 언제 | 하는 일 |
|---|---|---|
| `/speckit-ui-setup` | 설치한 뒤 한 번 직접 실행 | 프로젝트 규칙과 안내 문서를 만든다 |
| `/speckit-ui-mockup` | `/speckit-plan` 앞에 자동 실행 | 새 화면이 없으면 바로 끝난다. 있으면 시안을 만들고 확정받는다. 첫 시안에서 메뉴 구성(공통 틀)도 정한다 |
| `/speckit-ui-link` | `/speckit-tasks` 뒤에 자동 실행 | 확정한 시안을 UI 작업에 연결하고 검수 작업을 넣는다 |
| `/speckit-ui-review` | `tasks.md`의 검수 작업으로 실행 | 구현된 화면을 시안과 비교하고 고친다 |

## 시안 방식

| 준 자료 | 시안 |
|---|---|
| 다른 서비스의 예시 화면 | 예시를 바탕으로 1안 |
| 직접 그린 우리 화면 | 그대로 옮긴 1안. 빠진 상태만 채운다 |
| 없음 | 서로 다른 3안 |

자료는 `docs/design/references/`에 넣는다. `3안으로`, `1안으로`라고 요청하면 그대로 따른다.

## 만들어지는 파일

```text
DESIGN.md                          프로젝트 공통 디자인 기준과 메뉴 구성 (첫 시안을 고를 때 한 번)
docs/design/<기능>/
  options/index.html               세 안 비교 화면 (3안일 때)
  options/a.html, b.html, c.html   1안이면 a.html만
  approved.html                    확정 시안. 구현할 때는 이것만 본다
  notes.md                         상태, 부품, 필요한 데이터
  review.md                        검수 결과
```

## 필요한 것

- spec kit 1.4.0 이상, Claude Code
- superpowers: 구현 단계에서 쓴다
- Node.js: AI 티 검사기에 필요하다. 없으면 그 검사만 건너뛴다
- Python 3.9 이상: UX 자료 검색에 필요하다. 없으면 그 검색만 건너뛴다

`tools/`에 impeccable, Hallmark, ui-ux-pro-max의 필요한 부분이 들어 있어 따로 설치하지 않는다. 출처와 라이선스는 [THIRD_PARTY.md](THIRD_PARTY.md)에 있다.

## 새 버전 내기

1. 파일을 고치고 `extension.yml`의 `version`과 `CHANGELOG.md`를 바꾼다.
2. 빈 폴더에서 `specify init 시험 --integration claude --extension <이 폴더 경로>`로 설치되는지 확인한다.
3. 커밋하고 `v1.1.0`처럼 태그를 붙여 올린다.
4. 이미 만든 프로젝트에는 새 주소로 다시 설치하고 `/speckit-ui-setup`을 실행한다. 이전 버전이 있으면 `--force`를 더한다.

## 자동 실행 끄기

프로젝트의 `.specify/extensions.yml`에서 `before_plan`과 `after_tasks` 아래 `enabled: true`를 `false`로 바꾼다. 필요할 때 명령을 직접 부르면 된다.
