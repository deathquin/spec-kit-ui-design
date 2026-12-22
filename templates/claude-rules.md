<!-- speckit-ui:start -->
# 개발 규칙

## 순서

설계는 spec kit, 구현은 superpowers로 한다. 두 도구의 기획 단계를 겹쳐 쓰지 않는다.

1. `/speckit-specify`, `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`를 차례로 실행한다.
2. `/speckit-plan`은 계획을 세우기 전에 `/speckit-ui-mockup`을 먼저 실행한다. 새 화면이 없으면 바로 계획으로 넘어간다. 새 화면이 있으면 사용자가 시안을 확정한 뒤 `docs/design/<기능>/`의 `approved.html`과 `notes.md`를 읽고, 시안에 필요한 데이터와 부품을 계획에 넣는다. `/speckit-tasks`가 끝나면 `/speckit-ui-link`가 시안을 UI 작업에 연결한다.
3. `specs/`, `docs/design/`, `DESIGN.md`의 변경을 커밋한다. 시안은 `docs/design/<기능>/`에 기능별로 모은다.
4. superpowers로 `tasks.md`의 작업을 구현한다. `/speckit-implement`는 쓰지 않는다.
5. 모든 작업과 검수가 끝나면 멈추고 결과를 보고한다. 사용자가 확인한 뒤에만 병합하거나 PR을 만든다.

## superpowers

- 구현에 필요한 스킬만 쓴다. `subagent-driven-development` 또는 `executing-plans`, `using-git-worktrees`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`, `finishing-a-development-branch`가 여기에 해당한다.
- `brainstorming`과 `writing-plans`는 쓰지 않는다. 요구사항은 `spec.md`, 계획은 `plan.md`와 `tasks.md`가 기준이다. 스킬 설명에 반드시 쓰라고 적혀 있어도 이 규칙이 우선한다.
- superpowers의 스크립트는 `### Task 7` 같은 제목으로 작업을 찾으므로 `- [ ] T007` 형식인 `tasks.md`를 그대로 읽지 못한다. 저장소 밖에 기능 폴더 이름으로 사본을 만들어 계획 파일로 쓴다. 사본에는 `tasks.md`의 머리말을 옮기고, 작업마다 `### Task 7: T007` 제목을 붙인 뒤 작업 줄을 그대로 옮긴다. 원본은 끝난 작업을 `[X]`로 표시할 때만 고친다.
- 마지막 작업이 끝나도 병합, 푸시, PR 생성, 브랜치 삭제를 스스로 하지 않는다. 테스트 결과, 시안과 다르게 남은 곳, 확인하지 못한 것을 보고하고 기다린다. UI 작업이 없는 기능도 같다. 사용자가 확인하면 `finishing-a-development-branch`로 마무리한다.

## UI 작업

- 작업 줄에 `시안:`이 있으면 그 파일이 승인된 디자인이다. 배치, 문구, 상태를 그대로 구현하고 다시 디자인하지 않는다. `상태와 부품:`에 적힌 메모도 함께 읽는다.
- 시안대로 할 수 없으면 가장 가까운 방법으로 구현하고, 무엇이 왜 다른지 보고한다.
- 색, 서체, 글자 크기, 간격, 모서리는 `DESIGN.md`의 값만 쓴다.
- 메뉴 구성과 위치, 화면 제목의 자리는 `DESIGN.md`의 `공통 틀`을 따른다. 틀은 한 번만 만들어 모든 화면이 함께 쓴다. 바꿔야 하면 먼저 사용자에게 묻는다.
- 화면의 동작은 테스트를 먼저 쓴다. 겉모습을 클래스 이름 같은 단위 테스트로 확인하지 않는다.
- 작업 줄에 `시안:`이나 `기준:`이 있으면 그 작업을 완료로 표시하기 전에 아래를 확인한다. 구현한 쪽이 먼저 확인하고, 작업별 리뷰가 있으면 리뷰어도 같은 항목을 본다. 어긋난 것은 다음 작업으로 넘어가기 전에 고친다. `시안:`도 `기준:`도 없는 작업에는 적용하지 않는다.
  - 색, 서체, 글자 크기, 간격, 모서리에 `DESIGN.md`에 없는 값이 없다. `DESIGN.md`가 없으면 기존 화면과 같은 값을 썼다.
  - `시안:`이 있으면 배치와 문구가 시안과 같고, 메모에 적힌 상태(불러오는 중, 비어 있음, 오류 등)가 모두 구현됐다.
  - 키보드로 쓸 수 있고, 초점 표시를 없애지 않았다.
- 화면을 띄워 시안과 비교하는 일은 `tasks.md`의 마지막 검수 작업(`/speckit-ui-review`)에서 한 번에 한다.
- `impeccable`, `hallmark`, `ui-ux-pro-max`, `frontend-design` 같은 디자인 스킬은 설치돼 있어도 구현 중에 부르지 않는다. `/speckit-ui-mockup`과 `/speckit-ui-review`가 확장 안의 도구를 필요한 만큼만 쓴다.
- 화면은 [화면 기술]로 만든다. [부품 규칙]
- 서체 목록에는 한글 서체를 먼저 둔다. `DESIGN.md`에 정해진 것이 없으면 Pretendard를 쓴다.
<!-- speckit-ui:end -->
