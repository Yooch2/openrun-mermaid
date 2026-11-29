# #7041 `style A,B`로 여러 노드에 스타일을 지정할 수 없는 문제

- 이슈: https://github.com/mermaid-js/mermaid/issues/7041
- PR: https://github.com/mermaid-js/mermaid/pull/8506
- 작업 브랜치: https://github.com/hoseongdev/mermaid/tree/feature/7041_flowchart-multiple-node-styles
- 담당: [@hoseongdev](https://github.com/hoseongdev)
- 상태: PR Open · 자동 리뷰 반영 · e2e 라벨 대기

## 문제

`class`는 `class A,B red`처럼 쉼표로 여러 노드를 한 번에 지정할 수 있는데, `style`은 안 됐습니다.

```
flowchart LR
  A --> B
  style A,B fill:#f00
```

A와 B에 스타일이 적용되지 않고, 이름이 `A,B`인 노드가 새로 생겼습니다.

## 원인

`flow.jison`의 `styleStatement` 규칙이 노드 이름을 쉼표로 나누지 않고 통째로 `addVertex()`에 넘겼습니다.

## 수정

- 처음에는 `class`처럼 대상 이름을 쉼표로 분리했습니다. CodeRabbit이 `style A, B ...`에서 파서가 B를 스타일 값 쪽으로 넘기는 문제를 지적해, [`styleTargetList` 전용 문법](https://github.com/mermaid-js/mermaid/pull/8506/commits/ce3d0ab4dcfc910f4f594ef970f732be4f9a0eb0)으로 대상 목록을 직접 읽도록 수정했습니다.
- 처음 추가한 회귀 사례 5개에 [쉼표 뒤 공백 사례 2개](https://github.com/mermaid-js/mermaid/pull/8506/commits/e39fe67a5758d890ce368e91d6ab11a566d3d853)를 보강했습니다. 1차 검증에서는 플로차트 테스트 1,004개가 통과했고 3개를 건너뛰었습니다.
- 문서(`flowchart.md`)에 예시를 추가하고, 새 기능이라 minor changeset을 넣었습니다.

## 수정 전후 렌더링

`style A,B fill:#f00`를 같은 입력으로 렌더링했습니다. 기준 코드에서는 기존 A와 B가 유지되고 빨간 `A,B` 노드가 새로 생겼습니다. #8506의 파서 변경을 반영한 빌드에서는 A와 B 각각의 배경이 빨간색으로 바뀌었습니다.

| 수정 전 | 수정 후 |
|---|---|
| ![A,B라는 별도 노드 생성](before.png) | ![A와 B에 각각 스타일 적용](after.png) |

## 범위

노드 이름 안에 쉼표를 쓰기 위한 이스케이프(`\,`)는 따로 작업이 필요해서, PR에 "이슈 일부 해결(Partially addresses)"로 명시했습니다.

## 자동 리뷰와 CI

| CodeRabbit의 지적 | 파서 수정 |
|---|---|
| ![쉼표 뒤 공백이 있는 케이스에 대한 지적](coderabbit-comma-space.png) | ![styleTargetList 전용 문법으로 수정](parser-style-target-list.png) |

`run pr tests` 라벨이 없어 e2e와 Argos 실행이 건너뛰어졌고, `e2e-required`는 실패로 표시됩니다. PR에서 라벨을 요청했고, GitHub Discussions에서 커뮤니티 기여자로부터 **라벨을 붙인 뒤 브랜치에 push**하는 순서를 안내받았습니다.

[PR 라벨 요청 댓글](https://github.com/mermaid-js/mermaid/pull/8506#issuecomment-6968499234) · [GitHub Discussions #8736](https://github.com/mermaid-js/mermaid/discussions/8736) · [현재 체크](https://github.com/mermaid-js/mermaid/pull/8506/checks)

| 필수 e2e 검사 | 커뮤니티 안내 |
|---|---|
| ![e2e-required 실패와 실행이 건너뛰어진 과정](github-e2e-check.png) | ![Discussions 답변과 후속 소통](github-discussion-reply.png) |

![PR](github-pr.png)
