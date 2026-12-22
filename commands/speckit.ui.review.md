---
description: "구현된 화면을 확정 시안과 비교하고 규칙 검사를 돌려 어긋난 곳을 고친다"
---

# UI 검수

시안이 연결된 작업을 구현한 뒤 실행한다. `tasks.md`의 검수 작업으로 실행되거나, 직접 부를 수 있다.

## 사용자 입력

```text
$ARGUMENTS
```

비어 있지 않으면 먼저 반영한다. 예: `T009만`, `고치지 말고 보고만`.

## 지킬 것

- 기준은 `<시안 폴더>/approved.html`, `<시안 폴더>/notes.md`, 프로젝트 루트의 `DESIGN.md`다. 새 디자인을 제안하는 단계가 아니다. `superpowers:brainstorming`을 부르지 않는다.
- `tasks.md`를 차례로 구현하던 중에 실행됐으면 멈춰서 묻지 않는다. 사람이 정해야 할 것은 보고서에 남긴다.
- 확인하지 못한 것을 확인했다고 적지 않는다.

## 1. 대상 찾기

기능 폴더는 검수 작업에 적힌 경로를 쓴다. 없으면 `.specify/feature.json`의 `feature_directory`를 읽는다.

시안 폴더는 `docs/design/<기능 폴더의 마지막 이름>`이다. 예: 기능 폴더가 `specs/001-alarm`이면 `docs/design/001-alarm`이다. 이 문서에서 `<시안 폴더>`는 이 경로를 뜻한다. 작업 줄의 `시안:`에 적힌 경로가 이와 다르면 작업 줄의 경로를 쓴다.

`tasks.md`에서 `시안:`이 적힌 작업을 모은다. 하나도 없으면 `검수할 UI 작업 없음` 한 줄만 출력하고 끝낸다.

구현됐는지는 작업에 적힌 파일이 실제로 있는지로 판단한다. 체크 표시로 판단하지 않는다. superpowers는 진행 상황을 다른 곳에 기록하기 때문이다. 아직 없는 화면은 대상에서 빼고 보고서에 적는다.

## 2. 화면 띄우기

`quickstart.md`와 `package.json`에서 실행 방법을 찾는다. 이미 떠 있으면 그 주소를 쓴다. 직접 띄웠다면 검수가 끝난 뒤 그것만 종료한다. 화면을 띄울 수 없으면 코드로만 확인하고, 보고서에 `화면 미확인`이라고 적는다.

## 3. 시안과 비교

```bash
sh .specify/extensions/ui/tools/impeccable/scripts/impeccable shot <화면 주소> --viewport 1280x900,375x812 --out <저장소 밖 임시 폴더>/app
sh .specify/extensions/ui/tools/impeccable/scripts/impeccable shot "file:///<시안 폴더의 절대 경로>/approved.html#<화면-id>:<상태-id>" --viewport 1280x900,375x812 --out <저장소 밖 임시 폴더>/mockup
```

시안의 화면과 상태는 `file:///`로 시작하는 주소 뒤에 `#`로 붙인다. Windows에서 `sh`를 쓸 수 없으면 `.specify\extensions\ui\tools\impeccable\scripts\impeccable.cmd`로 실행한다. 시안 맨 위의 `시안 확인용` 막대는 비교에서 뺀다.

두 캡처를 나란히 보고 화면마다 확인한다.

- 배치, 순서, 강조가 같은가
- 문구와 항목 이름이 같은가
- `notes.md`에 적힌 상태가 모두 구현됐는가. 화면으로 만들기 어려운 상태는 테스트나 코드로 확인한다
- 좁은 화면에서 잘리거나 가로로 넘치지 않는가
- 한글이 어색하게 끊기지 않는가. 한글 서체가 실제로 적용됐는가
- 키보드로 모든 기능을 쓸 수 있고, 초점이 보이는가

## 4. 규칙 검사

```bash
sh .specify/extensions/ui/tools/impeccable/scripts/impeccable detect <UI 소스 폴더>
sh .specify/extensions/ui/tools/impeccable/scripts/impeccable detect <화면 주소>
node .specify/extensions/ui/tools/hallmark/scripts/sloplint.mjs <UI 소스 폴더> --scope app
```

소스 검사는 코드 형태만 본다. 명암비나 작은 글자는 화면 주소로 검사해야 나온다. `design-system-`으로 시작하는 지적은 `DESIGN.md`에 없는 색, 서체, 모서리, 글자 크기를 쓴 곳이다. 권고(advisory)로 나와도 하나씩 확인한다.

`sloplint`는 AI 티가 나는 습관을 찾는다. `FAIL`은 고치고, `REFLEX`와 `WARN`은 하나씩 보고 고치거나 이유를 적는다. 홍보 페이지는 `--scope app`을 뺀다. 20번(스탬프)과, 열 타입이나 코드처럼 원래 대문자인 데이터에 붙은 67번은 고치지 않는다. `node`가 없으면 건너뛰고 보고서에 적는다. Hallmark의 다른 절차는 실행하지 않는다.

검사 결과가 `DESIGN.md`나 확정 시안과 부딪히면 시안이 우선이다. 고치지 않고 `의도한 것`으로 적는다. Astryx 부품 안쪽의 여백 지적처럼 라이브러리에서 나온 것도 따로 묶어 적는다.

## 5. 고치기

입력에 `보고만`이 있으면 이 단계를 건너뛴다.

시안과 다른 곳과 명백한 규칙 위반을 고친다. 관련 테스트를 다시 실행하고, 고친 화면을 다시 캡처해 확인한다. 이 과정은 두 번까지만 반복한다. 남은 것은 보고서에 적는다. 시안 파일과 `DESIGN.md`를 구현에 맞춰 고치지 않는다.

## 6. 보고서

`<시안 폴더>/review.md`에 쓴다.

- 화면마다 한 줄: 작업 번호, 화면, 결과(`일치`, `고쳐서 일치`, `차이 남음`, `화면 미확인`)
- 고친 것: 무엇이 달랐고 어떻게 고쳤는지, 파일 이름과 함께
- 남은 것: 무엇이 왜 남았는지, 사람이 정해야 하는 것은 무엇인지
- 실행한 검사와 결과. 실행하지 못한 검사와 이유

캡처 이미지는 저장소에 넣지 않는다.

마지막에 결과를 세 줄 안으로 요약해 출력한다. 검수 작업으로 실행됐고 `차이 남음`이 없으면 `tasks.md`의 검수 작업을 완료로 표시한다.
