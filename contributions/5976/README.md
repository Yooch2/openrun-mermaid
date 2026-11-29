# #5976 flowchart 타원 모양 `A(-text-)`이 그려지지 않는 버그

- 이슈: https://github.com/mermaid-js/mermaid/issues/5976
- PR: https://github.com/mermaid-js/mermaid/pull/8571
- 작업 브랜치: https://github.com/Yooch2/mermaid/tree/bug/5976_flowchart-ellipse-shape
- 담당: [@Yooch2](https://github.com/Yooch2)
- 상태: PR Open · 리뷰어 승인 · Argos 화면 비교 확인 필요
- [최종발표 자료](../../docs/presentations/yooch2-mermaid-final.pptx) 3장에 v12.3.0 재현 댓글과 수정 전후, 4~5장에 협업자 검증과 Argos 후속 검토 요청을 정리했습니다.

메인 이슈 [#7013](../7013/)(PR #8456)이 머지되지 않을 경우에 대비해 **추가로 진행한 기여**입니다. 팀 예비 이슈로 확보해 두었다가, #7013 PR을 마친 뒤 작업했습니다.

## 문제

flowchart의 타원 문법을 쓰면 그림이 그려지지 않고 에러가 납니다.

```
flowchart LR
  A(-My ellipse shape-) --> B(Round)
```

→ `Error: No such shape: ellipse. Please check your syntax.`

예전 렌더러(mermaid 9.1.7까지)에서는 잘 그려지던 문법입니다.

![수정 전](before.png)

## 원인

1. 파서는 정상입니다. `A`를 `type: 'ellipse'` 노드로 제대로 읽습니다.
2. `flowDb.ts`의 `getTypeFromVertex()`가 이 노드에 `'ellipse'`라는 모양 이름을 붙입니다.
3. 그런데 새 렌더러의 모양 목록(`shapes.ts`)에는 `ellipse`라는 이름이 없어서 렌더링 단계에서 에러가 납니다.

코드에도 메인테이너가 남긴 "타원이 깨져 있다, #5976 참고" 주석이 있었습니다.

![수정 전 코드](code-before-flowDb.png)

## 작업 전 확인

- 이 이슈를 가져간 사람이나 고친 PR이 없는지 확인했습니다.
- 이슈 댓글에 언급된 #6141에도 타원 모양 코드가 있었지만, 작업이 진행되지 않던 PR이었고 본래 목적이던 유스케이스 다이어그램은 다른 PR(#8048)로 이미 들어가 있었습니다.

![#6141](pr-6141-stale.png)

## 설계 결정

### 처음 방식: 모양 목록에 `ellipse` 등록 → 바꿈

처음에는 공통 모양 목록에 `ellipse`를 추가했습니다. 그런데 전체 단위 테스트를 돌려 보니 메인테이너가 넣어 둔 테스트가 실패했습니다.

![공통 ellipse 이름을 막는 테스트](maintainer-decision-no-shared-ellipse.png)

커밋 기록을 찾아보니 메인테이너가 유스케이스 다이어그램 작업 중 공개 모양 `ellipse`를 넣었다가 리뷰를 거쳐 일부러 뺐고, 이 테스트로 막아 둔 것이었습니다. 이 결정을 거스르면 리뷰에서 받아들여지기 어렵다고 보고 방식을 바꿨습니다.

### 바꾼 방식: 이미 있는 `usecaseEllipse` 사용

공통 목록은 건드리지 않고, flowchart가 이미 등록된 타원 모양 `usecaseEllipse`를 쓰도록 매핑만 바꿨습니다.

![이미 등록된 usecaseEllipse](code-usecaseEllipse-registered.png)

- 손그림 모양, 연결선이 타원 테두리에 붙는 계산이 이미 구현돼 있습니다.
- flowchart 스타일에 이미 `.node ellipse` 규칙이 있어서 테마 색, `style`, `classDef`가 그대로 적용됩니다.

### 최종 코드 (2줄)

```ts
case 'ellipse':
  // There is no shared `ellipse` shape, so `A(-text-)` reuses the use case oval
  return 'usecaseEllipse';
```

![수정 후](after.png)

block 다이어그램은 문법 단계에서 막히는 별개 문제이고, agentflow는 타원을 일부러 사각형으로 바꾸도록 설계돼 있어서 둘 다 건드리지 않았습니다.

## 테스트

- **단위 테스트**: 타원 노드가 실제로 그릴 수 있는 모양으로 연결되는지 확인
- **e2e 테스트**: 타원 노드 3개(긴 라벨, 스타일 포함)를 실제 브라우저로 그려서 확인 (`5976-ellipse-shape.mmd`)

| 수정 전 (e2e 실패) | 수정 후 (e2e 통과) |
|---|---|
| ![e2e 실패](e2e-before-fail.png) | ![e2e 통과](e2e-after-pass.png) |

## 검증

| 항목 | 결과 |
|---|---|
| 새 단위 테스트 | 수정 전 실패 → 수정 후 통과 |
| 전체 단위 테스트 | 6,879개 통과 |
| 타입 검사 | 에러 0 |
| eslint, prettier, 맞춤법 | 통과 |
| 로컬 e2e | flowchart 17개 모두 통과 |
| 렌더링 | 손그림, 스타일, classDef, 긴 라벨, ELK 레이아웃, 다크 테마 등 15가지 경우 정상 |
| CI | e2e 포함 22개 통과 |
| CodeRabbit | 지적 없음, 사전 점검 5개 모두 통과 |
| codecov | 수정한 줄 100% 테스트 |

![CodeRabbit 결과](coderabbit-review-no-issues.png)

## 리뷰와 승인

리뷰어 filipsajdak(Collaborator)이 develop에 이 PR을 합친 상태로 직접 실행해 보고 승인했습니다.

> This fixes #5976 and I found no defect.
> Mapping to `usecaseEllipse` instead of registering `ellipse` is a reasonable choice given the usecase spec.

기본 문법, `classDef`·`style`, 손그림 모양, ELK 레이아웃까지 수정 전에는 에러였던 것이 모두 타원으로 그려지는 것을 확인했고, 처음 방식을 바꾼 설계 결정도 합리적이라고 평가했습니다.

![승인 리뷰](github-review-approved.png)

리뷰어가 정리한 커뮤니티 PR 트래커(#8711)에서 이 PR은 "승인, 겹침·충돌 없음"으로 분류돼, 머지할 준비가 된 PR 목록에 들어갔습니다.

![트래커 분류](triage-tracker-ready-to-merge.png)

## PR 이후 소통

- 승인 뒤 develop을 반영하자 자동 리뷰 봇(CodeRabbit)이 "여러 줄 라벨이 길면 글자가 타원 밖으로 나갈 수 있다"고 지적했습니다. 같은 너비의 줄을 늘려 가며 실제 글자 위치를 타원 공식으로 측정해 보니 **6줄까지는 안쪽, 7줄부터 첫 줄과 마지막 줄이 테두리에 닿았습니다.** 원인은 재사용한 `usecaseEllipse`의 크기 계산 방식이라 유스케이스 다이어그램도 같은 한계가 있습니다. 이 PR은 "타원이 아예 안 그려지는 문제"만 다루므로 범위를 분리하자고 답했고, 봇도 동의해 스레드를 해결 처리했습니다.

- 화면 비교 도구(argos)에서 gantt 화면 1개가 "변경"으로 나왔는데, 다른 최근 PR들에도 똑같이 나오는 무관한 변경이어서 메인테이너가 헷갈리지 않도록 설명 댓글을 남겼습니다.
- 다른 기여자가 우리 커밋을 직접 받아 테스트하고 "LR 방향 테스트도 추가하면 좋겠다"고 제안했습니다. 모양 결정은 방향과 관계없고 e2e가 LR 방향까지 이미 확인하고 있어서, 이유를 설명하고 지금 테스트를 유지했습니다.

![다른 기여자의 의견과 답글](github-contributor-feedback.png)

## 최신 릴리스 재현과 후속 검토

- [이슈의 자동 재현 댓글](https://github.com/mermaid-js/mermaid/issues/5976#issuecomment-6963159449)에서 Mermaid v12.3.0의 `A(-text-)`가 여전히 `No such shape: ellipse`를 반환하는 것을 확인했습니다.
- [PR 후속 댓글](https://github.com/mermaid-js/mermaid/pull/8571#issuecomment-7126948123)로 새 타원 예제의 Argos 화면과 머지를 검토해 달라고 요청했습니다. 리뷰어 승인은 유지됐고 PR은 Open 상태입니다. GitHub 검사 목록에서 Argos는 실패로 표시됩니다.

기존 테스트를 통해 공개 모양 등록 범위를 파악하고, 이미 쓰이는 타원 렌더러에 연결하는 방식으로 수정 범위를 좁혔습니다. 브라우저 검증을 통해 스타일과 레이아웃에서도 의도대로 동작하는지 확인했습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `change.diff` | 실제 수정 내용 |
| `render-screenshot.mjs` | 수정 전후 렌더링 캡처 스크립트 |
| `github-issue-full.png`, `github-claim-comment.png` | 이슈와 작업 의사 댓글 |
| `github-pr.png`, `github-pr-bots.png`, `github-pr-checks.png` | PR 화면과 CI 결과 |
| `argos-build.png`, `github-argos-note.png` | 화면 비교 결과와 설명 댓글 |
